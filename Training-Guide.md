# Training Guide

Train LoRA adapters on the Qwen3-TTS Base model to create custom voice identities. Trained voices respond to instruct directions for emotion and delivery while maintaining a consistent voice character.

## Overview

The training pipeline:
1. **Create a dataset** — Voice samples (WAV) with transcripts
2. **Configure training** — Set hyperparameters
3. **Train** — Runs as a subprocess (GPU exclusive, main app unloads models)
4. **Test** — Preview the trained voice
5. **Assign** — Use the adapter in the Voices tab

## Creating Datasets

### Method 1: Voice Designer (Synthetic Data)

Generate training samples directly from a text description. Best for creating voices that don't exist in real recordings.

1. Go to the **Training** tab
2. Fill in the **Generate Dataset** form:
   - **Dataset Name** — Identifier (e.g., `gruff_soldier`)
   - **Root Voice Description** — Base voice identity (e.g., "A gruff middle-aged male soldier with a commanding baritone")
   - **Samples** — Emotion + text pairs

3. Add rows with varied emotions for expressive training:

| Emotion | Example Text |
|---------|-------------|
| *(empty — neutral)* | The patrol route has been secured and all positions are accounted for. |
| Barking orders sharply | Move out! I want that perimeter locked down in sixty seconds! |
| Quiet, tense warning | Keep your voice down. There's movement in the treeline, fifty meters out. |
| Exhausted, catching breath | We've been marching for twelve hours. The men need rest or we'll lose them. |
| Bitter, restrained anger | They sent us in without support. Command knew exactly what they were doing. |
| Gentle, reassuring | Easy now, son. You did good out there. We're going to get you home. |

The first sample is saved as `ref.wav` and used as the reference audio for speaker embedding during training. Choose a clear, representative line for it.

**Tips for synthetic datasets:**
- 6-25 samples is a good range
- Emotional variety is critical — neutral-only data produces flat voices that resist instruct prompting
- The root description defines the voice identity; emotions in each row control delivery style
- The combined prompt (root + emotion) is sent to the VoiceDesign model to generate each sample

### Method 2: Upload Real Audio (ZIP)

Upload a ZIP file containing:
```
dataset.zip
├── sample_001.wav
├── sample_002.wav
├── ...
├── ref.wav            # Reference audio for speaker embedding
└── metadata.jsonl     # One JSON object per line
```

**metadata.jsonl format:**
```json
{"audio_filepath": "sample_001.wav", "text": "The transcript of this sample.", "ref_audio": "ref.wav"}
{"audio_filepath": "sample_002.wav", "text": "Another transcript.", "ref_audio": "ref.wav"}
```

**Audio requirements:**
- WAV format, 24kHz mono recommended (other sample rates are resampled automatically)
- Clean audio without background noise
- One speaker per dataset (single-speaker fine-tuning only)

**Reference audio:**
- Use the same `ref_audio` for all samples (strongly recommended by Qwen3-TTS docs)
- This provides the speaker embedding — a consistent reference improves voice stability
- If no `ref_audio` field is provided, the system falls back to `ref.wav` in the dataset directory, then to the first training sample

### Dataset Form Persistence

The dataset generator form (name, description, sample rows) is saved to localStorage automatically. You can close the browser and return later without losing your work.

## Training Configuration

| Parameter | Default | Recommended | Effect |
|-----------|---------|-------------|--------|
| **Epochs** | 50 | 15-30 (for 20+ samples) | Full passes over the dataset. More epochs = stronger voice lock but risk of overfitting |
| **Learning Rate** | 5e-6 | 5e-6 | Higher trains faster but risks instability. Lower is safer for longer training |
| **LoRA Rank** | 32 | 8-64 | Adapter capacity. High (64+) locks voice identity strongly but can flatten delivery. Low (8-16) preserves expressiveness |
| **LoRA Alpha** | 64 | 2x rank | Scaling factor. Effective strength = alpha / rank |
| **Batch Size** | 1 | 1 | Samples per step. 1 is typical for 24GB cards |
| **Gradient Accumulation** | 8 | 4-8 | Simulates larger batches without more VRAM |
| **Max Audio Length** | 30s | 30s | Clips longer than this are skipped |

### What the Parameters Do

- **Rank vs expressiveness tradeoff:** High rank (64+) gives the adapter more capacity to encode the voice, but it can override the model's ability to follow instruct directions. Low rank (8-16) preserves the base model's expressiveness at the cost of weaker voice identity.

- **Epochs and overfitting:** With small datasets (6-10 samples), fewer epochs (10-15) prevent memorization. With larger datasets (20+), you can train longer (25-30) for stronger voice identity.

- **Learning rate:** The default 5e-6 is conservative. You can try 1e-5 for faster convergence, but watch for loss spikes.

## Training Process

1. Click **Start Training** in the Training tab
2. The main app unloads all TTS models to free VRAM
3. Training runs as a subprocess with live log output
4. Progress shows: epoch, loss, learning rate, and estimated time
5. The best checkpoint (lowest loss) is saved automatically
6. After training, TTS models reload on next generation

**Training time:** Depends on dataset size and epochs. A 10-sample dataset with 25 epochs typically takes 5-15 minutes on a 24GB GPU.

## Training Alignment

The training script follows the official Qwen3-TTS fine-tuning approach:

- **Sub-loss weighting:** 0.3x weight on the sub-talker (code predictor) loss, matching the official `sft_12hz.py`
- **Speaker embedding:** Extracted from a single consistent reference audio via mel spectrogram, not per-sample
- **No instruct conditioning during training:** The model learns voice identity from audio + text only. Instruct is used at inference time, not training time.
- **LoRA targets:** Talker attention layers (q_proj, k_proj, v_proj, o_proj) via PEFT

## Testing a Trained Voice

After training completes:
1. The adapter appears in the **Trained Models** section of the Training tab
2. Click **Test** to generate a sample with custom text and instruct
3. If satisfied, go to the **Voices** tab and assign the adapter to a character

## Tips for Better Voices

### Emotional Range
The single most important factor for expressive LoRA voices is **emotional variety in training data**. Include samples across a range of emotions:
- Neutral narration
- Happy/excited
- Angry/frustrated
- Sad/somber
- Whispering/tense
- Shouting/commanding

Training with only neutral samples produces voices that sound flat and resist emotional instruct directions.

### Dataset Size
- **Minimum:** 6 samples with varied emotions
- **Good:** 15-20 samples covering a range of emotions and speaking styles
- **Diminishing returns:** Beyond 25-30 samples, additional data helps less

### Real Audio vs Synthetic
- **Synthetic (Voice Designer):** More control over emotion labels, consistent quality, faster to create. Good for designed characters.
- **Real recordings:** More natural, captures subtle vocal characteristics. Better if you have clean single-speaker recordings.
- Both approaches produce usable LoRA voices. Synthetic data with emotional variety tends to produce more expressive results than neutral real recordings.

### Troubleshooting Training

**Loss stays high (>10):**
- Check that audio files are valid WAV and not corrupted
- Verify metadata.jsonl has correct transcripts matching the audio
- Try increasing learning rate slightly (e.g., 1e-5)

**Voice sounds robotic or monotone:**
- Training data likely lacks emotional variety
- Regenerate dataset with more emotion+text pairs
- Try lower LoRA rank (8-16) to preserve base model expressiveness

**Voice doesn't match training samples:**
- Try more epochs
- Increase LoRA rank for stronger voice identity
- Ensure ref_audio is consistent across all samples
