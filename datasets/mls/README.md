# Multilingual LibriSpeech (MLS)

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | Multilingual LibriSpeech (MLS) |
| **Publisher** | Meta AI (formerly Facebook AI Research) |
| **Year** | 2020 |
| **Total Duration** | ~50,500 hours |
| **Number of Speakers** | ~6,000+ |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | FLAC (mono), OPUS (mono) |
| **Languages** | 8: English (EN), German (DE), Dutch (NL), Spanish (ES), French (FR), Italian (IT), Portuguese (PT), Polish (PL) |
| **License** | CC BY 4.0 |
| **OpenSLR ID** | SLR94 |
| **Paper** | [MLS: A Large-Scale Multilingual Dataset for Speech Research](https://arxiv.org/abs/2012.03411) |
| **Download** | https://www.openslr.org/94/ |

---

## Description

**Multilingual LibriSpeech (MLS)** is a large-scale multilingual speech dataset created by Meta AI, inspired by the methodology of the original LibriSpeech dataset. It is designed to provide freely available, high-quality speech recognition data across multiple languages, enabling research in multilingual and cross-lingual ASR, TTS, and self-supervised speech representation learning.

The dataset is derived from **public domain audiobooks** sourced from **LibriVox**, following the same pipeline as the original English LibriSpeech. Audio is segmented, aligned with text transcriptions, and organized by speaker and book/chapter.

### Key Characteristics

- **8 European languages**: English, German, Dutch, Spanish, French, Italian, Portuguese, Polish
- **English is the dominant language**: ~44,500 hours of the 50,500 total hours (88% of the data)
- **Each language split**: train / dev / test partitions, with optional 1-hour and 10-hour subsets for low-resource experiments
- **Audio format**: FLAC for lossless audio; OPUS for compressed storage
- **Note: Chinese is not included** in MLS. For Chinese data, see [AISHELL](../aishell/README.md), [WenetSpeech](../wenetspeech/README.md), or [Emilia](../emilia/README.md)

---

## Language Breakdown

| Language | ISO Code | Duration (hours) | Speakers |
|----------|----------|-------------------|----------|
| **English** | EN | ~44,500 | ~5,490 |
| German | DE | ~1,966 | ~194 |
| Dutch | NL | ~1,554 | ~62 |
| Spanish | ES | ~918 | ~95 |
| French | FR | ~1,076 | ~125 |
| Italian | IT | ~247 | ~30 |
| Portuguese | PT | ~161 | ~22 |
| Polish | PL | ~104 | ~20 |
| **Total** | | **~50,500** | **~6,000+** |

> Note: Speaker counts and durations are approximate and may vary based on the exact release version. The dataset is occasionally updated with additional recordings.

---

## Download Links

### OpenSLR (SLR94)

```
https://www.openslr.org/94/
```

The dataset is organized by language. Each language has its own OpenSLR page. Download links for the largest subsets:

```bash
# English (~44,500 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_english.tar.gz       # FLAC version
# or
wget https://dl.fbaipublicfiles.com/mls/mls_english_opus.tar.gz   # OPUS version (compressed)

# German (~1,966 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_german.tar.gz

# Dutch (~1,554 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_dutch.tar.gz

# French (~1,076 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_french.tar.gz

# Spanish (~918 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_spanish.tar.gz

# Italian (~247 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_italian.tar.gz

# Portuguese (~161 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_portuguese.tar.gz

# Polish (~104 hours)
wget https://dl.fbaipublicfiles.com/mls/mls_polish.tar.gz
```

### File Size Estimates

| Language | FLAC (approx.) | OPUS (approx.) |
|----------|---------------|----------------|
| English | ~260 GB | ~72 GB |
| German | ~12 GB | ~3.3 GB |
| Dutch | ~10 GB | ~2.8 GB |
| French | ~7 GB | ~1.9 GB |
| Spanish | ~6 GB | ~1.7 GB |
| Italian | ~1.5 GB | ~0.4 GB |
| Portuguese | ~1 GB | ~0.3 GB |
| Polish | ~0.6 GB | ~0.2 GB |

---

## Dataset Structure

```
mls_english/
├── train/
│   ├── limited_supervision/        # 1h, 10h subsets for low-resource experiments
│   │   ├── 1hr/
│   │   └── 10hr/
│   ├── 7188/                       # Speaker ID
│   │   ├── 700/                    # Book/Chapter ID
│   │   │   ├── 7188-700-0000.flac
│   │   │   ├── 7188-700-0000.trans.txt
│   │   │   ├── 7188-700-0001.flac
│   │   │   ├── 7188-700-0001.trans.txt
│   │   │   └── ...
│   │   └── ...
│   └── ...
├── dev/
│   ├── limited_supervision/
│   └── {speaker_id}/
│       └── {chapter_id}/
│           └── ...
├── test/
│   ├── limited_supervision/
│   └── {speaker_id}/
│       └── {chapter_id}/
│           └── ...
├── metadata_train.csv              # Speaker and duration metadata
├── metadata_dev.csv
├── metadata_test.csv
└── transcripts.txt                 # Full text corpus
```

The structure follows the same pattern as LibriSpeech: `{speaker_id}/{chapter_id}/{speaker_id}-{chapter_id}-{utterance_id}.flac` with corresponding `.trans.txt` files.

Metadata files (CSV) provide information about each audio segment including duration, speaker ID, gender, and text transcription.

The `limited_supervision` directories provide pre-selected 1-hour and 10-hour subsets of each partition (train/dev/test) for **low-resource research**, where training models with limited labeled data is the focus.

---

## Voice Cloning Suitability

MLS provides **unparalleled scale for TTS pretraining** but has notable limitations:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Scale** | Excellent | ~44,500 hours of English; massive scale for pretraining |
| **Audio Quality** | Variable | 16 kHz FLAC from audiobooks; variable recording quality |
| **Speaker Diversity** | High | Thousands of speakers, but no accent/speaker metadata beyond gender |
| **Sample Rate** | Acceptable (16 kHz) | Suboptimal for high-quality TTS (24 kHz+ recommended) |
| **Recording Consistency** | Variable | Audiobook volunteer recordings, similar to LibriSpeech |
| **Transcription Quality** | Very Good | Aligned with audiobook text (public domain books) |
| **Multilingual Capacity** | Very Good | 8 languages for multilingual TTS research |
| **Emotional/Style Diversity** | Low | Read speech only; no explicit emotion or style labels |

### TTS Use Cases

1. **Large-scale TTS pretraining**: Use MLS English (44,500 hours) for pretraining a base TTS model before fine-tuning on higher-quality datasets
2. **Multilingual TTS**: Train multilingual TTS models across 8 European languages
3. **Self-supervised learning**: Pretrain speech representation models (wav2vec 2.0, HuBERT, WavLM) using MLS
4. **Low-resource TTS research**: The 1-hour and 10-hour subsets enable research on TTS with limited data
5. **Data augmentation**: Combine with LibriTTS-R to increase training data volume

### Recommended Pipeline

```
Step 1: Pretrain on MLS English (~44,500h, 16kHz)
          --> Learn general speech/text relationships

Step 2: Continue training on LibriTTS-R (585h, 24kHz)
          --> Adapt to higher quality, 24kHz audio

Step 3: Fine-tune on VCTK (44h, 48kHz)
          --> Multi-accent speaker adaptation
```

### Limitations for Voice Cloning

- **16 kHz ceiling**: If your target TTS operates at 24 kHz or 48 kHz, MLS-pretrained models need upsampling adaptation. You can use MLS for the text/speech alignment backbone but need higher-quality data for waveform generation.
- **No speaker metadata beyond gender**: Cannot easily select speakers by accent or age for controlled experiments.
- **Audiobook domain**: Read speech prosody differs from conversational or emotional speech.
- **No Chinese**: MLS is European-language-only. For Chinese, combine with [Emilia](../emilia/README.md), [WenetSpeech](../wenetspeech/README.md), or [AISHELL](../aishell/README.md).

---

## Comparison: MLS English vs. LibriSpeech

| Aspect | MLS English | LibriSpeech |
|--------|-------------|-------------|
| Duration | ~44,500 hours | ~1,000 hours |
| Speakers | ~5,490 | 2,484 |
| Sample Rate | 16 kHz | 16 kHz |
| Source | LibriVox audiobooks | LibriVox audiobooks |
| Quality Split | No clean/other split | clean-100, clean-360, other-500 |
| Low-resource subsets | 1h, 10h subsets included | No |
| Metadata | CSV metadata files | SPEAKERS.TXT, BOOKS.TXT |
| License | CC BY 4.0 | CC BY 4.0 |

MLS English is essentially a much larger version of LibriSpeech. It contains 44x more audio and 2.2x more speakers. If scale is your primary need, MLS is the better choice. If you need the well-established clean/other quality split and broad community adoption, LibriSpeech is better.

---

## Citation

If you use MLS in your research, please cite:

```bibtex
@inproceedings{pratap2020mls,
  title={MLS: A Large-Scale Multilingual Dataset for Speech Research},
  author={Pratap, Vineel and Xu, Qiantong and Sriram, Anuroop and Synnaeve, Gabriel and Collobert, Ronan},
  booktitle={Proc. INTERSPEECH},
  year={2020}
}
```

---

## License

MLS is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. The underlying LibriVox audiobook recordings are in the public domain.

- **Commercial use**: Allowed (with attribution)
- **Modification**: Allowed
- **Redistribution**: Allowed (with attribution)
- **Attribution required**: Yes

Full license text: https://creativecommons.org/licenses/by/4.0/

---

## Related Resources

- [OpenSLR SLR94](https://www.openslr.org/94/) -- Official download page
- [Meta AI Research - MLS](https://github.com/facebookresearch/mls) -- GitHub repository with scripts and documentation
- [LibriVox](https://librivox.org/) -- Source of public domain audiobooks
- [LibriSpeech (SLR12)](https://www.openslr.org/12/) -- Original English-only LibriSpeech
- [LibriTTS-R (SLR141)](https://www.openslr.org/141/) -- Restored TTS dataset for fine-tuning
- [Common Voice](../common-voice/README.md) -- Community-sourced multilingual speech (289 languages)

---

*Last updated: 2025*
