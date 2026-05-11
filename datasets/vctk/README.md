# CSTR VCTK Corpus

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | CSTR VCTK Corpus (Centre for Speech Technology Research Voice Cloning Toolkit) |
| **Publisher** | CSTR, University of Edinburgh |
| **Year** | 2012 (VCTK); 2019 (VCTK 0.92, current release) |
| **Total Duration** | ~44 hours |
| **Number of Speakers** | 110 |
| **Sample Rate** | 48,000 Hz (downsampled versions at 16 kHz and 24 kHz also available) |
| **Audio Format** | 16-bit PCM WAV (mono) |
| **Language** | English (multiple accents) |
| **License** | CC BY 4.0 (originally Open Data Commons Attribution License for VCTK 0.1-0.91) |
| **OpenSLR ID** | SLR38 |
| **Download** | https://datashare.ed.ac.uk/handle/10283/3443 (primary) or https://www.openslr.org/38/ (mirror) |
| **Paper** | [CSTR VCTK Corpus: English Multi-speaker Corpus for CSTR Voice Cloning Toolkit](https://datashare.ed.ac.uk/handle/10283/3443) |

---

## Description

The **CSTR VCTK Corpus** (Voice Cloning Toolkit) is a **multi-speaker English speech dataset** recorded at the University of Edinburgh's Centre for Speech Technology Research. It was originally created to support the development of voice cloning technology and has since become one of the most widely used datasets for **multi-speaker TTS**, **speaker adaptation**, and **voice conversion** research.

The dataset features **110 speakers** with **diverse English accents** (including British, American, Scottish, Irish, Indian, South African, Australian, and others), each reading approximately 400 sentences selected from a range of sources including newspaper articles (Herald Glasgow), the Rainbow Passage (a phonetically balanced text), and elicitation paragraphs designed to cover all phonemes of English.

A key advantage of VCTK is that it was **recorded in a semi-anechoic chamber** at the University of Edinburgh, resulting in exceptionally clean audio with minimal room acoustics and background noise. This makes it ideal for high-fidelity TTS and voice cloning research.

### VCTK Versions

- **VCTK 0.92** (current, 2019): 110 speakers, CC BY 4.0 license, 48 kHz. This is the standard version used in research.
- **VCTK 0.1-0.91** (older): Fewer speakers, originally under Open Data Commons Attribution License. Superseded by 0.92.

---

## Download Links

### Primary: Edinburgh DataShare

```
https://datashare.ed.ac.uk/handle/10283/3443
```

Registration with Edinburgh DataShare is required for download.

### Mirror: OpenSLR (SLR38)

```
https://www.openslr.org/38/
```

```bash
# Download from OpenSLR (no registration required)
wget https://datashare.ed.ac.uk/bitstream/handle/10283/3443/VCTK-Corpus-0.92.zip
# Or from OpenSLR:
wget https://www.openslr.org/resources/38/VCTK-Corpus-0.92.zip
```

### Pre-processed Versions

Various pre-processed versions exist on HuggingFace:
- `facebook/vctk` -- 16 kHz version used in wav2vec research
- Various community uploads with normalized text, forced alignments, or resampled audio

---

## Dataset Structure

```
VCTK-Corpus-0.92/
├── wav48_silence_trimmed/          # Silence-trimmed audio at 48 kHz (recommended)
│   ├── p225/                       # Speaker ID
│   │   ├── p225_001.wav            # Utterance file
│   │   ├── p225_001.txt            # Transcription
│   │   ├── p225_001.mic1.wav       # (Older versions: second microphone)
│   │   ├── p225_002.wav
│   │   ├── p225_002.txt
│   │   └── ...
│   ├── p226/
│   └── ...
├── wav48/                          # Non-trimmed audio at 48 kHz
├── txt/                            # Text transcriptions
├── speaker-info.txt                # Speaker accent metadata
├── README
├── COPYING
└── note.txt
```

Each speaker directory contains approximately 400 WAV files and their corresponding `.txt` transcriptions. The `speaker-info.txt` file provides metadata including speaker ID, age, gender, accent/region, and comments.

---

## Language & Speaker Details

### Language
- **Language**: English
- **Accents represented**: British (English, Scottish, Welsh, Irish), American (US), Canadian, South African, Australian, New Zealand, Indian, and various other international English accents
- **Style**: Read speech (news headlines, phonetically balanced passages)
- **Content**: Newspaper sentences (Herald Glasgow), Rainbow Passage, elicitation paragraphs

### Speaker Demographics

VCTK includes speakers with diverse English accents. Key accent groups include:

| Accent Group | Approx. Number of Speakers |
|-------------|---------------------------|
| English (England) | ~40-50 |
| Scottish | ~10-15 |
| Irish | ~5-10 |
| American (US) | ~10-15 |
| Canadian | ~3-5 |
| Indian | ~3-5 |
| South African | ~2-3 |
| Australian / NZ | ~3-5 |
| Welsh | ~2-3 |
| Other / Mixed | ~5-10 |

Exact counts vary by version. See `speaker-info.txt` in the dataset for the full per-speaker breakdown.

### Recording Conditions

- **Environment**: Semi-anechoic chamber at the University of Edinburgh
- **Equipment**: Professional recording setup with DPA 4035 microphones
- **Audio quality**: Very high, minimal background noise and room reverberation
- **Silence trimming**: The `wav48_silence_trimmed` directory contains audio with leading/trailing silence removed

---

## Voice Cloning Suitability

VCTK is **excellent for multi-speaker TTS and voice cloning research**:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Audio Quality** | Excellent | Recorded in semi-anechoic chamber; very clean audio |
| **Speaker Diversity** | Very Good | 110 speakers with diverse English accents |
| **Sample Rate** | Excellent (48 kHz) | Professional quality; supports high-fidelity TTS |
| **Recording Consistency** | Excellent | Controlled recording environment, same equipment for all speakers |
| **Prosody Variety** | Moderate | Read speech with limited emotional/prosodic variation |
| **Transcription Quality** | Good | Published text (newspapers), no transcription errors |
| **Accent Diversity** | Excellent | One of the best multi-accent English datasets |
| **Per-Speaker Data** | Limited (~24 min/spk) | ~400 utterances per speaker; sufficient for adaptation, not for training from scratch |

### Recommended Use Cases

1. **Multi-speaker TTS training** -- Combine VCTK speakers to train a model that can synthesize diverse voices and accents
2. **Zero-shot voice cloning evaluation** -- Test cloning quality on held-out speakers
3. **Speaker adaptation / fine-tuning** -- Fine-tune a pretrained TTS model to a specific speaker's voice
4. **Speaker encoder training** -- Use the 110 speakers to train or evaluate speaker embedding models
5. **Voice conversion** -- Paired utterances across speakers enable voice conversion research
6. **Accent modeling** -- Study and model accent-dependent phonetic variations
7. **High-fidelity vocoder training** -- Clean 48 kHz audio is ideal for training neural vocoders (HiFi-GAN, BigVGAN, etc.)

### Best Practices for Voice Cloning

- **Combine with larger datasets**: Use VCTK for speaker diversity alongside LibriTTS-R or MLS for volume. A common recipe: LibriTTS-R (585h, 2,456 spk) + VCTK (44h, 110 spk) = ~630h, 2,500+ speakers.
- **Resample as needed**: While 48 kHz is available, many models train at 24 kHz or 16 kHz. Downsampling is straightforward and commonly done.
- **Use silence-trimmed audio**: The `wav48_silence_trimmed` directory is recommended for TTS training.
- **Reserve speakers for evaluation**: Hold out a subset of VCTK speakers for zero-shot voice cloning evaluation.

### Limitations

- **Small per-speaker data**: Only ~24 minutes per speaker on average. Insufficient for single-speaker TTS training from scratch.
- **Read speech only**: News headlines and elicitation paragraphs. Limited prosodic and emotional variation.
- **Scripted content**: Not spontaneous or conversational speech.
- **No explicit speaker trait labels**: Age, gender, and accent are provided but no additional voice quality traits.
- **License history**: Early versions (0.1-0.91) used a different license. Ensure you use version 0.92 for CC BY 4.0.

---

## Common Usage in Research

VCTK is widely used in voice cloning research:

- **Tacotron 2 / WaveGlow**: Multi-speaker TTS evaluation
- **VITS**: Multi-speaker end-to-end TTS
- **SV2TTS (Speaker Verification to TTS)**: Google's zero-shot voice cloning paper used VCTK for speaker encoder training
- **YourTTS / XTTS**: Multilingual voice cloning evaluation
- **OpenVoice**: Instant voice cloning evaluation
- **F5-TTS**: Zero-shot voice cloning benchmark
- **StyleTTS 2**: Multi-speaker evaluation
- **HiFi-GAN / BigVGAN**: Vocoder training at 48 kHz

---

## Related Datasets

Given VCTK's small size, it is typically combined with other datasets:

| Companion Dataset | Purpose |
|-------------------|---------|
| [LibriTTS-R](../libritts-r/README.md) | Primary TTS training data (volume + quality) |
| [LibriSpeech](../librispeech/README.md) | ASR pretraining |
| [VoxCeleb](../voxceleb/README.md) | Speaker encoder training (6,112+ speakers) |
| [MLS English](../mls/README.md) | Large-scale pretraining |

---

## Citation

If you use VCTK in your research, please cite:

```bibtex
@misc{vctk2019,
  author={Yamagishi, Junichi and Veaux, Christophe and MacDonald, Kirsten},
  title={CSTR VCTK Corpus: English Multi-speaker Corpus for CSTR Voice Cloning Toolkit},
  year={2019},
  note={(version 0.92)},
  publisher={University of Edinburgh. The Centre for Speech Technology Research (CSTR)},
  howpublished={\url{https://datashare.ed.ac.uk/handle/10283/3443}}
}
```

---

## License

VCTK Corpus version 0.92 is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.

**Important**: Earlier versions (0.1 through 0.91) were released under the **Open Data Commons Attribution License (ODC-By)**. These older versions should not be used. Always use version 0.92 for CC BY 4.0.

- **Commercial use**: Allowed (with attribution)
- **Modification**: Allowed
- **Redistribution**: Allowed (with attribution)
- **Attribution required**: Yes

Full license text: https://creativecommons.org/licenses/by/4.0/

---

## Related Resources

- [Edinburgh DataShare](https://datashare.ed.ac.uk/handle/10283/3443) -- Primary download (registration required)
- [OpenSLR SLR38](https://www.openslr.org/38/) -- Mirror download (no registration)
- [CSTR VCTK Toolkit](https://github.com/CSTR-Edinburgh/VCTK) -- Original voice cloning toolkit repository

---

*Last updated: 2025*
