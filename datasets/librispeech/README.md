# LibriSpeech

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | LibriSpeech: An ASR Corpus Based on Public Domain Audio Books |
| **Publisher** | Vassil Panayotov, Guoguo Chen, Daniel Povey, Sanjeev Khudanpur (Johns Hopkins University / University of Edinburgh) |
| **Year** | 2015 |
| **Total Duration** | ~1,000 hours |
| **Number of Speakers** | 2,484 (1,128 female, 1,310 male, 46 unknown) |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | 16-bit PCM FLAC (mono) |
| **Language** | English (primarily North American and British) |
| **License** | CC BY 4.0 |
| **OpenSLR ID** | SLR12 |
| **Paper** | [LibriSpeech: an ASR corpus based on public domain audio books](https://www.danielpovey.com/files/2015_icassp_librispeech.pdf) |
| **Download** | https://www.openslr.org/12/ |

---

## Description

LibriSpeech is one of the most widely used **English speech recognition (ASR) datasets** in academic research and industry. It consists of approximately 1,000 hours of 16 kHz read English speech derived from public domain LibriVox audiobooks. The dataset was created by researchers at Johns Hopkins University and the University of Edinburgh as a freely available, large-scale alternative to proprietary ASR corpora.

While primarily designed for **Automatic Speech Recognition (ASR)**, LibriSpeech has also been widely adopted in **Text-to-Speech (TTS) pretraining** due to its large scale, speaker diversity, clean transcription quality, and permissive license. Many TTS datasets (LibriTTS, LibriTTS-R) and large-scale TTS pretraining pipelines are derived from or use LibriSpeech.

The dataset is organized into subsets based on recording quality, as measured by the Word Error Rate (WER) of a baseline ASR system on the audio. "Clean" subsets have low WER (easier speech), while "other" subsets have higher WER (more challenging, diverse speech).

---

## Subsets

| Subset | Duration (hours) | Description |
|--------|-------------------|-------------|
| `train-clean-100` | 100.6 | High-quality recordings, low WER |
| `train-clean-360` | 363.6 | High-quality recordings, low WER |
| `train-other-500` | 496.7 | Moderate-quality recordings, higher WER |
| `dev-clean` | 5.4 | Development set (clean) |
| `dev-other` | 5.3 | Development set (other) |
| `test-clean` | 5.4 | Test set (clean) |
| `test-other` | 5.1 | Test set (other) |

---

## Dataset Structure

```
LibriSpeech/
├── train-clean-100/
│   ├── 19/                          # Speaker ID
│   │   ├── 198/                     # Book/Chapter ID
│   │   │   ├── 19-198-0000.flac
│   │   │   ├── 19-198-0000.trans.txt
│   │   │   ├── 19-198-0001.flac
│   │   │   ├── 19-198-0001.trans.txt
│   │   │   └── ...
│   │   └── ...
│   └── ...
├── train-clean-360/
│   ├── BOOKS.TXT                    # List of books in this subset
│   ├── CHAPTERS.TXT                 # Chapter-to-speaker mapping
│   ├── SPEAKERS.TXT                 # Speaker metadata (ID, gender, subset)
│   └── {speaker_id}/
│       ├── {chapter_id}/
│       │   ├── {speaker_id}-{chapter_id}-{utterance_id}.flac
│       │   ├── {speaker_id}-{chapter_id}.trans.txt     # All transcriptions for this chapter
│       │   └── ...
│       └── ...
├── train-other-500/
├── dev-clean/
├── dev-other/
├── test-clean/
└── test-other/
```

Each audio file is a single-channel 16-bit FLAC file at 16,000 Hz. Transcriptions are provided as text files (`.trans.txt`) containing utterance-level text in the format: `{utterance_id} {transcription_text}`.

Speaker metadata files (`SPEAKERS.TXT`) provide gender labels and subset assignments for each speaker.

---

## Download Links

### OpenSLR (SLR12)

```
https://www.openslr.org/12/
```

Direct download:

```bash
# Training data
wget https://www.openslr.org/resources/12/train-clean-100.tar.gz     # ~6.3 GB
wget https://www.openslr.org/resources/12/train-clean-360.tar.gz     # ~23 GB
wget https://www.openslr.org/resources/12/train-other-500.tar.gz     # ~30 GB

# Dev sets
wget https://www.openslr.org/resources/12/dev-clean.tar.gz           # ~337 MB
wget https://www.openslr.org/resources/12/dev-other.tar.gz           # ~314 MB

# Test sets
wget https://www.openslr.org/resources/12/test-clean.tar.gz          # ~346 MB
wget https://www.openslr.org/resources/12/test-other.tar.gz          # ~328 MB
```

Extraction:

```bash
for f in *.tar.gz; do tar -xzf "$f"; done
```

---

## Language & Speaker Details

### Language
- **Language**: English
- **Variant**: Primarily North American and British English
- **Style**: Read speech (audiobook narration)
- **Domain**: Public domain literary fiction and non-fiction from LibriVox

### Speaker Demographics

| Subset | Total Speakers | Female | Male | Unknown |
|--------|---------------|--------|------|---------|
| train-clean-100 | 251 | 100 | 151 | 0 |
| train-clean-360 | 921 | 381 | 540 | 0 |
| train-other-500 | 1,166 | 566 | 600 | 0 |
| dev-clean | 40 | 20 | 20 | 0 |
| dev-other | 33 | 16 | 17 | 0 |
| test-clean | 40 | 20 | 20 | 0 |
| test-other | 33 | 17 | 16 | 0 |
| **Total** | **2,484** | **1,128** | **1,310** | **46** |

Speakers are LibriVox volunteers who read public domain audiobooks. The speaker pool includes a diverse range of ages, accents, and recording environments (ranging from professional to home studios), which accounts for the audio quality variation between "clean" and "other" subsets.

---

## Voice Cloning Suitability

LibriSpeech is **suitable for TTS pretraining** but **not ideal as primary TTS training data** due to the 16 kHz sample rate and variable audio quality:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Audio Quality** | Moderate | 16 kHz sample rate is below TTS standards (typically 24 kHz+); variable recording quality |
| **Speaker Diversity** | High | 2,484 speakers across genders and ages |
| **Recording Consistency** | Variable | Ranges from professional to amateur home recordings |
| **Prosody Variety** | Good | Audiobook narration provides natural prosody |
| **Sample Rate** | Acceptable (16 kHz) | Usable for ASR pretraining; suboptimal for high-quality TTS |
| **Transcription Quality** | Very Good | Professionally transcribed text |
| **Scale** | Large | 1,000 hours for large-scale pretraining |

### TTS Use Cases

1. **ASR-TTS joint pretraining**: Train an ASR encoder and TTS decoder jointly (e.g., for models that perform both tasks)
2. **Text-to-speech pretraining**: Use as auxiliary pretraining data before fine-tuning on higher-quality TTS datasets
3. **Downsampling target**: When your TTS pipeline operates at 16 kHz (e.g., some lightweight or real-time models)
4. **Phonetic coverage analysis**: Large vocabulary and diverse text for linguistic analysis

### When to Use LibriTTS-R Instead

For any **TTS-focused training**, **[LibriTTS-R](../libritts-r/README.md)** is strongly recommended over LibriSpeech because:
- 24 kHz sample rate (vs. 16 kHz)
- Restored audio quality (denoised, dereverberated)
- Text normalization optimized for TTS
- Same speaker pool and volume but with significantly better audio
- TTS-optimized utterance segmentation

Use LibriSpeech if you:
- Need ASR-TTS joint training
- Need the original, unrestored audio for research purposes
- Cannot use 24 kHz data due to model constraints
- Need compatibility with legacy 16 kHz pipelines

---

## Relationship to Other Datasets

```
LibriSpeech (SLR12, 1,000h, 16kHz, CC BY 4.0)         <-- THIS DATASET
    │
    ├── LibriTTS (SLR72, 585h, 24kHz, CC BY 4.0)
    │       TTS-optimized derivative: 24 kHz,
    │       text normalization, utterance segmentation
    │
    │       └── LibriTTS-R (SLR141, 585h, 24kHz, CC BY 4.0)
    │               Miipher restoration: denoising,
    │               dereverberation, bandwidth extension
    │
    └── LibriLight (60,000h, unlabeled, CC BY 4.0)
            Unlabeled audio only (no transcriptions)
            for self-supervised learning
```

---

## Commonly Used Frameworks

LibriSpeech is natively supported by many speech processing frameworks:

- **Kaldi**: Built-in recipe (`egs/librispeech/`)
- **ESPnet**: Recipe in `egs/librispeech/`
- **SpeechBrain**: Template in `recipes/LibriSpeech/`
- **NeMo**: Dataset class: `nemo.collections.asr.data.LibriSpeechDataset`
- **fairseq**: Preprocessing scripts for wav2vec 2.0 pretraining
- **HuggingFace Datasets**: `datasets.load_dataset("librispeech_asr")`
- **WeNet**: Recipe in `examples/librispeech/`

---

## Citation

If you use LibriSpeech in your research, please cite:

```bibtex
@inproceedings{panayotov2015librispeech,
  title={LibriSpeech: an ASR corpus based on public domain audio books},
  author={Panayotov, Vassil and Chen, Guoguo and Povey, Daniel and Khudanpur, Sanjeev},
  booktitle={2015 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  pages={5206--5210},
  year={2015},
  organization={IEEE}
}
```

---

## License

LibriSpeech is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. The underlying LibriVox audiobook recordings are in the public domain.

- **Commercial use**: Allowed (with attribution)
- **Modification**: Allowed
- **Redistribution**: Allowed (with attribution)
- **Attribution required**: Yes

Full license text: https://creativecommons.org/licenses/by/4.0/

---

## Related Resources

- [OpenSLR SLR12](https://www.openslr.org/12/) -- Official download page
- [LibriLight](https://github.com/facebookresearch/libri-light) -- 60,000 hours of unlabeled LibriVox audio for self-supervised learning
- [LibriTTS (SLR72)](https://www.openslr.org/72/) -- TTS-optimized derivative
- [LibriTTS-R (SLR141)](https://www.openslr.org/141/) -- Restored TTS dataset (recommended for TTS)
- [LibriVox](https://librivox.org/) -- Source of public domain audiobooks
- [LibriSpeech GitHub (tools & utilities)](https://github.com/kaldi-asr/kaldi/tree/master/egs/librispeech)

---

*Last updated: 2025*
