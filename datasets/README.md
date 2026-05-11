# Datasets for Voice Cloning / TTS Training

This directory contains references, descriptions, and download links for open-source speech datasets suitable for Text-to-Speech (TTS) and voice cloning research and development. The datasets are organized by language and use case, with guidance on which combinations work best for training modern zero-shot / few-shot voice cloning models.

---

## Quick Reference by Language

### English Datasets

| Dataset | Hours | Speakers | Sample Rate | License | Best For |
|---------|-------|----------|-------------|---------|----------|
| [LibriTTS-R](./libritts-r/README.md) | 585 | 2,456 | 24 kHz | CC BY 4.0 | **TTS (best English TTS dataset)** |
| [LibriSpeech](./librispeech/README.md) | 1,000 | 2,484 | 16 kHz | CC BY 4.0 | ASR, TTS pretraining |
| [MLS English](./mls/README.md) | ~44,500 | 5,490 | 16 kHz | CC BY 4.0 | Large-scale ASR, TTS pretraining |
| [GigaSpeech 2](./gigaspeech/README.md) | 30,000 | - | 16 kHz | CC BY-NC 4.0 (v1) | Multi-domain ASR, TTS pretraining |
| [Emilia English](./emilia/README.md) | 46,828 | 30,000+ | Variable | Custom | Large-scale speech generation |
| [VCTK](./vctk/README.md) | 44 | 110 | 48 kHz | CC BY 4.0 | Multi-accent TTS, speaker encoder training |
| [VoxCeleb](./voxceleb/README.md) | 2,000+ | 7,363 | 16 kHz | CC BY 4.0 | Speaker verification, voice cloning encoder |

### Chinese (Mandarin) Datasets

| Dataset | Hours | Speakers | Sample Rate | License | Best For |
|---------|-------|----------|-------------|---------|----------|
| [AISHELL-3](./aishell/README.md) | 85 | 218 | 44.1 kHz | Apache 2.0 | **Chinese TTS / voice cloning** |
| [WenetSpeech](./wenetspeech/README.md) | 10,000+ | - | 16 kHz | CC BY-NC-SA 4.0 | Large-scale Chinese ASR/TTS pretraining |
| [AISHELL-1](./aishell/README.md) | 178 | 400 | 16 kHz | Apache 2.0 | Chinese ASR baseline |
| [AISHELL-2](./aishell/README.md) | 1,000 | 1,991 | 16 kHz | Apache 2.0 | Chinese ASR |
| [Emilia Chinese](./emilia/README.md) | 49,922 | 25,000+ | Variable | Custom | Large-scale Chinese speech generation |
| [SMIIP-NV](./smiip-nv/README.md) | 33 | - | - | - | Chinese emotional speech with NV |

### Cantonese Datasets

| Dataset | Hours | Speakers | Sample Rate | License | Best For |
|---------|-------|----------|-------------|---------|----------|
| [WenetSpeech-Yue](./wenetspeech-yue/README.md) | 21,800 | - | 16 kHz | CC BY-NC-SA 4.0 | Cantonese ASR/TTS (largest in world) |

### Multilingual Datasets

| Dataset | Hours | Languages | Sample Rate | License | Best For |
|---------|-------|-----------|-------------|---------|----------|
| [Common Voice](./common-voice/README.md) | ~38,932 | 289 | Variable | CC0 | Multilingual TTS, community-sourced |
| [Emilia](./emilia/README.md) | 101,000 | 6 languages | Variable | Custom | Large-scale multilingual speech generation |
| [MLS](./mls/README.md) | 50,500 | 8 languages | 16 kHz | CC BY 4.0 | Multilingual ASR/TTS |

### Specialized Datasets

| Dataset | Hours | Speakers | Focus | License |
|---------|-------|----------|-------|---------|
| [SMIIP-NV](./smiip-nv/README.md) | 33 | - | Emotional speech + non-verbal vocalizations | - |
| [VoxCeleb](./voxceleb/README.md) | 2,000+ | 7,363 | Speaker verification / speaker encoder | CC BY 4.0 |

---

## Recommended Dataset Combinations for Voice Cloning Training

### English Voice Cloning (Production Quality)

```
Primary TTS Data:
  - LibriTTS-R train-clean-360 (360 hours, clean speech, restored quality)
  - LibriTTS-R train-other-500 (500 hours, more diverse)

Speaker Diversity / Encoder:
  - VCTK (110 speakers, multiple accents, 48 kHz)
  - VoxCeleb2 (6,112 speakers for speaker encoder training)

Pretraining (Optional):
  - MLS English (~44,500 hours for base model pretraining)
  - LibriSpeech train-clean-360 (if compatible sample rate needed)
  - GigaSpeech 2 (30,000 hours, multi-domain English)

Total: ~900+ hours TTS data + speaker encoder data
```

### Chinese Voice Cloning

```
Primary TTS Data:
  - AISHELL-3 (85 hours, 218 speakers, 44.1 kHz, high-quality studio recording)

Large-Scale Pretraining:
  - WenetSpeech or WenetSpeech4TTS (10,000+ hours)
  - Emilia Chinese (49,922 hours)

Emotional Expressiveness:
  - SMIIP-NV (33 hours, emotional speech with non-verbal vocalizations)

Total: 85+ hours fine-tuning data + large-scale pretraining corpus
```

### Multilingual Voice Cloning

```
Primary Multilingual Data:
  - Emilia (101,000 hours, CN+EN+JA+KO+FR+DE)
  - Common Voice (289 languages, community-sourced)

Per-Language Fine-Tuning:
  - English: LibriTTS-R + VCTK
  - Chinese: AISHELL-3 + WenetSpeech
  - Cantonese: WenetSpeech-Yue

Speaker Encoder:
  - VoxCeleb2 (multilingual YouTube speakers)

Total: Emilia for pretraining + per-language datasets for fine-tuning
```

---

## Model-to-Dataset Mapping

Many popular open-source voice cloning/TTS models were trained on specific combinations of these datasets:

| Model | Training Data | Key Datasets Used |
|-------|--------------|-------------------|
| **CosyVoice / CosyVoice 2** | Chinese | WenetSpeech4TTS, AISHELL-3, SMIIP-NV |
| **F5-TTS** | English + Multilingual | Emilia, VCTK, LibriTTS-R |
| **GPT-SoVITS** | Chinese + Multilingual | WenetSpeech, AISHELL-3, Common Voice |
| **Chatterbox** | English | LibriTTS-R, VCTK |
| **OpenVoice** | Multilingual | VoxCeleb, Common Voice, AISHELL-3 |
| **XTTS** | Multilingual | Common Voice, LibriTTS, custom multilingual |
| **Fish Speech** | Chinese + Multilingual | WenetSpeech, AISHELL, Emilia |
| **Spark-TTS** | Chinese + English | Proprietary + open datasets |
| **IndexTTS** | Chinese | WenetSpeech, AISHELL-3 |
| **MegaTTS3** | Chinese + English | WenetSpeech, LibriTTS-R |
| **RVC (Retrieval-based Voice Conversion)** | Domain-specific | VCTK, VoxCeleb, AISHELL-3 |
| **VoiceCraft** | English | LibriTTS-R, LibriSpeech, VCTK |
| **Bark** | Multilingual | Proprietary, multi-language web data |
| **Orpheus-TTS** | English + Multilingual | LibriTTS-R, Common Voice |
| **Higgs-Audio** | Chinese + English | WenetSpeech, AISHELL, Emilia |

---

## Dataset Details

Each dataset has its own README with comprehensive information:

- **[LibriTTS-R](./libritts-r/README.md)** -- Google's restored TTS dataset (585 hours, 2,456 speakers, 24 kHz, CC BY 4.0). The best open English TTS dataset, restored using the Miipher denoising pipeline (OpenSLR SLR141).
- **[LibriSpeech](./librispeech/README.md)** -- 1,000 hours of English read speech for ASR (16 kHz, CC BY 4.0, OpenSLR SLR12). Also widely used in TTS pretraining.
- **[VCTK](./vctk/README.md)** -- CSTR VCTK Corpus (44 hours, 110 speakers, 48 kHz, CC BY 4.0). Multi-accent English speech recorded in a semi-anechoic chamber at the University of Edinburgh.
- **[MLS](./mls/README.md)** -- Multilingual LibriSpeech by Meta (50,500 hours total, 8 languages, CC BY 4.0, OpenSLR SLR94). English subset is ~44,500 hours. Note: no Chinese.
- **[Common Voice](./common-voice/README.md)** -- Mozilla Common Voice CV 24.0 (~38,932 hours, 289 languages, CC0 public domain). Now exclusively on Mozilla Data Collective after 2025 migration from HuggingFace.
- **[AISHELL Series](./aishell/README.md)** -- Chinese speech datasets. AISHELL-1 (178h, ASR), AISHELL-2 (1,000h), AISHELL-3 (85h, 44.1 kHz, TTS-focused -- best for Chinese voice cloning), AISHELL-4 (120h, multi-channel).
- **[WenetSpeech](./wenetspeech/README.md)** -- 10,000+ hours of Chinese Mandarin across 6 domains (CC BY-NC-SA 4.0). Includes WenetSpeech4TTS subset used by CosyVoice.
- **[WenetSpeech-Yue](./wenetspeech-yue/README.md)** -- 21,800 hours of Cantonese (2025 release, CC BY-NC-SA 4.0). World's largest Cantonese dataset with multi-dimensional annotation.
- **[Emilia](./emilia/README.md)** -- Amphion team's 101,000-hour multilingual dataset (CN 49,922h + EN 46,828h + JA + KO + FR + DE). Largest open-source speech generation dataset with Emilia-Pipe preprocessing pipeline.
- **[VoxCeleb](./voxceleb/README.md)** -- VoxCeleb1 (1,251 spk) + VoxCeleb2 (6,112 spk) from YouTube interviews (CC BY 4.0). Mainly for speaker verification but also used for voice cloning speaker encoder training.
- **[GigaSpeech 2](./gigaspeech/README.md)** -- 30,000 hours English multi-domain (2025 release). GigaSpeech 1: 10,000 hours. Audiobooks, podcasts, YouTube.
- **[SMIIP-NV](./smiip-nv/README.md)** -- 33 hours Chinese emotional speech with non-verbal vocalizations (laughs, cries, coughs). 2025 ACM MM publication. Used for emotional expressiveness in CosyVoice2.

---

## Sample Rate Quick Reference

| Sample Rate | Datasets |
|-------------|----------|
| **48 kHz** | VCTK |
| **44.1 kHz** | AISHELL-3 |
| **24 kHz** | LibriTTS-R |
| **16 kHz** | LibriSpeech, MLS, WenetSpeech, WenetSpeech-Yue, GigaSpeech, VoxCeleb |
| **Variable / Mixed** | Common Voice, Emilia |

> Note: When combining datasets for training, consider resampling all data to a common sample rate (commonly 16 kHz for ASR pretraining, 24 kHz or 48 kHz for high-quality TTS).

---

## License Summary

| License | Datasets |
|---------|----------|
| **CC BY 4.0** | LibriTTS-R, LibriSpeech, VCTK, MLS, VoxCeleb |
| **CC BY-NC-SA 4.0** | WenetSpeech, WenetSpeech-Yue, GigaSpeech (v1, v2 TBD) |
| **CC0 (Public Domain)** | Common Voice |
| **Apache 2.0** | AISHELL-1, AISHELL-2, AISHELL-3, AISHELL-4 |
| **Custom** | Emilia, SMIIP-NV |

> Always verify the current license terms before use in commercial applications. CC BY-NC licenses restrict commercial usage.

---

## Quick Start: Minimal Setup for Voice Cloning

### English Voice Cloning (Minimal)

```bash
# Core TTS data
LibriTTS-R train-clean-360 (28 GB)   # OpenSLR SLR141

# Speaker diversity
VCTK (44 hours, 110 speakers)        # https://datashare.ed.ac.uk/handle/10283/3443
```

### Chinese Voice Cloning (Minimal)

```bash
# Core TTS data
AISHELL-3 (85 hours, 218 speakers)   # OpenSLR SLR93

# Optional pretraining
WenetSpeech4TTS                       # https://wenet-e2e.github.io/WenetSpeech/
```

### Multilingual Voice Cloning (Minimal)

```bash
# Multilingual base
Emilia (101,000 hours)                # HuggingFace: Amphion/Emilia
# or
Common Voice (~38,932 hours)          # https://data.mozilla.org/
```

---

## OpenSLR Reference

Many of these datasets are hosted on [OpenSLR](https://www.openslr.org/):

| SLR ID | Dataset | Description |
|--------|---------|-------------|
| SLR12 | LibriSpeech | 1,000h English read speech (ASR) |
| SLR33 | AISHELL-1 | 178h Mandarin (ASR) |
| SLR38 | VCTK | 44h English multi-accent (TTS) |
| SLR93 | AISHELL-3 | 85h Mandarin (TTS-focused) |
| SLR94 | MLS | 50,500h multilingual |
| SLR141 | LibriTTS-R | 585h English restored (TTS) |

---

## Contributing

When adding new dataset references to this directory:
1. Follow the consistent README format used in existing files
2. Include: Basic Info Table, Description, Download Links, Size/Speakers/Language Details, Voice Cloning Suitability, License
3. Update this overview file with the new entry in the appropriate language section
4. Add the dataset to the comparison table and model-to-dataset mapping if relevant

---

*Last updated: 2025*
