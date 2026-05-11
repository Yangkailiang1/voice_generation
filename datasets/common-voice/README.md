# Mozilla Common Voice

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | Mozilla Common Voice |
| **Publisher** | Mozilla Foundation |
| **Current Version** | Common Voice Corpus 24.0 (2025) |
| **Year** | 2017-present (ongoing) |
| **Total Duration** | ~38,932 hours (CV 24.0) |
| **Number of Languages** | 289 languages |
| **Sample Rate** | Variable (typically 16-48 kHz, MP3 + WAV) |
| **Audio Format** | MP3 (original), WAV (preprocessed); 16-bit mono |
| **License** | CC0 (Creative Commons Zero -- Public Domain Dedication) |
| **Download Platform** | Mozilla Data Collective (since 2025; previously on HuggingFace) |
| **Download** | https://commonvoice.mozilla.org/en/datasets |
| **GitHub** | https://github.com/common-voice/common-voice |
| **Paper** | [Common Voice: A Massively-Multilingual Speech Corpus](https://arxiv.org/abs/1912.06670) |

---

## Description

**Mozilla Common Voice** is the world's largest **community-sourced, publicly available speech dataset**. It is a crowd-sourcing initiative where volunteers from around the world contribute their voice by reading sentences aloud and validate recordings submitted by others. The project, started by Mozilla in 2017, aims to democratize voice technology by providing a freely available, multi-language speech corpus that anyone can use to train speech recognition and speech synthesis systems.

### Key Characteristics

- **Massively multilingual**: 289 languages, ranging from major languages with thousands of hours to endangered languages with just a few hours
- **CC0 (public domain)**: The most permissive license possible; no attribution required
- **Community-driven**: All recordings are contributed and validated by volunteers
- **Ongoing growth**: New versions released regularly (approximately every 6 months), continuously growing in size and language coverage
- **Diverse recording environments**: Recordings come from volunteers' personal devices, resulting in highly variable audio quality

### Version History

| Version | Release Date | Hours | Languages |
|---------|-------------|-------|------------|
| CV 1.0 | Nov 2017 | ~12 | 1 (EN) |
| CV 5.1 | Jun 2020 | ~7,226 | 54 |
| CV 10.0 | Jun 2022 | ~18,000+ | 90+ |
| CV 16.1 | Dec 2023 | ~28,000+ | 110+ |
| **CV 24.0** | **2025** | **~38,932** | **289** |

### Top Languages by Hours

| Language | Approx. Hours (CV 24.0) |
|----------|--------------------------|
| English | ~5,200 |
| Kinyarwanda | ~2,900 |
| Catalan | ~2,300 |
| German | ~1,900 |
| French | ~1,600 |
| Chinese (China) | ~1,400 |
| Spanish | ~1,300 |
| Dutch | ~1,000 |
| Italian | ~900 |
| Bengali | ~800 |

> Note: Actual numbers vary between releases. Chinese is available in multiple variants (China, Taiwan, Hong Kong).

---

## Download Links

### IMPORTANT: 2025 Migration Notice

**In 2025, Mozilla migrated Common Voice downloads from HuggingFace to the Mozilla Data Collective platform.** The old HuggingFace organization (`mozilla-foundation/common_voice_*`) may still have older versions, but new releases (CV 24.0+) are exclusively hosted on:

```
https://commonvoice.mozilla.org/en/datasets
```

The download requires **agreement to the Data Collective terms** (free, but registration required).

### Old HuggingFace Access (Pre-2025 Versions)

Older versions (up to approximately CV 19.0) may still be available on HuggingFace:

```python
from datasets import load_dataset

# Old access pattern (may no longer work for recent versions)
dataset = load_dataset("mozilla-foundation/common_voice_17_0", "en")
```

> **Warning**: HuggingFace datasets for Common Voice may be deprecated for CV 20.0 and later. Always check the official Mozilla Data Collective for the latest version.

---

## Dataset Structure

```
cv-corpus-24.0-2025/
├── en/                             # Language code
│   ├── clips/                      # Audio files (.mp3)
│   │   ├── common_voice_en_12345678.mp3
│   │   ├── common_voice_en_12345679.mp3
│   │   └── ...
│   ├── dev.tsv                     # Development set
│   ├── test.tsv                    # Test set
│   ├── train.tsv                   # Training set
│   ├── validated.tsv               # All validated clips
│   ├── invalidated.tsv             # Clips that failed validation
│   ├── other.tsv                   # Unvalidated clips
│   ├── reported.tsv                # Reported (flagged) clips
│   └── delta.tar                   # Incremental update from previous version
├── de/
├── fr/
├── zh-CN/
└── ...
```

Each TSV file contains metadata:

| Column | Description |
|--------|-------------|
| `client_id` | Anonymous contributor ID |
| `path` | Relative path to the audio clip |
| `sentence` | Transcription text |
| `up_votes` | Number of validation "yes" votes |
| `down_votes` | Number of validation "no" votes |
| `age` | Self-reported age of speaker |
| `gender` | Self-reported gender of speaker |
| `accents` | Self-reported accent (if applicable) |
| `locale` | Language locale |
| `segment` | Segment identifier (if sentence was split) |

### Audio Quality Considerations

Since Common Voice is community-sourced:

- **Recording quality varies significantly**: From professional microphones to low-quality laptop/phone mics
- **Background noise common**: Volunteers record in home and office environments
- **Validation provides quality signal**: Clips with high up_votes/down_votes ratios are more reliable
- **No post-processing**: Unlike LibriTTS-R, Common Voice audio is not denoised or restored

**Recommendation for TTS**: Filter clips with high validation scores, check for consistent SNR, and consider denoising the audio before use in high-quality TTS training.

---

## Voice Cloning Suitability

Common Voice has **mixed suitability for voice cloning/TTS**, depending on the language and preprocessing effort:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Language Coverage** | Excellent | 289 languages, including low-resource languages with no other TTS data |
| **Speaker Diversity** | Very High | Thousands of speakers per major language; diverse ages, genders, accents |
| **Audio Quality** | Variable | Ranges from excellent to poor; requires filtering |
| **License** | Excellent (CC0) | Public domain; no restrictions on commercial use or attribution |
| **Scale** | Very Good | ~39,000 hours total; good volume for major languages |
| **Recording Consistency** | Low | Different devices, environments, recording levels |
| **Transcription Quality** | Good | Community-validated text; some errors exist |
| **Prosody Variety** | Variable | Mostly read speech; some languages have more spontaneous content |
| **Emotional Range** | Low | Neutral read speech; no explicit emotional labeling |

### TTS Use Cases

1. **Low-resource language TTS**: For languages with no other training data, Common Voice is often the only option
2. **Multilingual TTS pretraining**: 289 languages for massively multilingual models (e.g., XTTS, YourTTS, Bark)
3. **Data augmentation**: Supplement primary TTS datasets with additional speaker diversity
4. **Speaker diversity**: Thousands of unique speakers per language for training robust speaker encoders
5. **Domain adaptation**: The community-sourced nature provides a different domain than professional recordings

### Best Practices for TTS with Common Voice

```python
# Example filtering strategy for TTS
import pandas as pd

# Load validated clips
df = pd.read_csv("en/validated.tsv", sep="\t")

# Filter for TTS quality
df_tts = df[
    (df["up_votes"] >= 2) &              # At least 2 positive validations
    (df["down_votes"] == 0) &             # Zero negative validations
    (df["gender"].notna()) &              # Has gender label (for balanced training)
    (df["sentence"].str.len() > 10) &     # Minimum sentence length
    (df["sentence"].str.len() < 200)      # Maximum sentence length
]

# Total filtered clips
print(f"Filtered clips for TTS: {len(df_tts)}")
```

### Limitations for Voice Cloning

- **Noise and quality variability**: Requires significant preprocessing (denoising, VAD filtering, SNR thresholding) before use in high-quality TTS
- **No per-speaker large corpora**: Each volunteer contributes relatively few clips; not suitable for single-speaker TTS training
- **No phonetic alignment**: Utterances are short (typically one sentence); limited prosodic context
- **Amateur recording equipment**: Not comparable to studio or semi-anechoic chamber recordings (VCTK) or professionally restored audio (LibriTTS-R)
- **Sentence fragmentation**: Text is often single sentences from books or Wikipedia, lacking long-form discourse structure

---

## Recommended Approach per Language Tier

### Tier 1: Major Languages (English, German, French, Spanish, etc.)

```
Not recommended as primary TTS data.
Use dedicated TTS datasets instead:
  English --> LibriTTS-R, VCTK, GigaSpeech
  German  --> Thorsten-Voice, CSS10
  French  --> CSS10, SIWIS
  Spanish --> CSS10, SIWIS

Common Voice can supplement speaker diversity.
```

### Tier 2: Medium Languages (Catalan, Welsh, Swahili, etc.)

```
Recommended as primary (often only) TTS data source.
Combine with:
  - CSS10 (if language included)
  - Language-specific datasets if available
  - Emilia (if language included: JA, KO, FR, DE)
```

### Tier 3: Low-Resource Languages (endangered languages, minority languages)

```
Often the ONLY available dataset.
Use CV data directly with standard TTS recipes.
Consider cross-lingual transfer from related high-resource languages.
```

---

## Citation

If you use Common Voice in your research, please cite:

```bibtex
@article{ardila2020common,
  title={Common Voice: A Massively-Multilingual Speech Corpus},
  author={Ardila, Rosana and Branson, Megan and Davis, Kelly and Kohler, Michael and Meyer, Josh and Henretty, Michael and Morais, Reuben and Saunders, Lindsay and Tyers, Francis and Weber, Gregor},
  journal={Proceedings of the 12th Language Resources and Evaluation Conference (LREC)},
  year={2020}
}
```

---

## License

Common Voice is released under **CC0 (Creative Commons Zero -- Public Domain Dedication)**. This is the most permissive license possible:

- **Commercial use**: Allowed (no restrictions)
- **Modification**: Allowed (no restrictions)
- **Redistribution**: Allowed (no restrictions)
- **Attribution**: NOT required (though appreciated)

Full license text: https://creativecommons.org/publicdomain/zero/1.0/

However, note that:
- Mozilla asks users to acknowledge Common Voice if possible (not legally required under CC0)
- The text sentences come from various sources with their own licenses; check sentence source metadata
- Some derived datasets (preprocessed versions on HuggingFace) may have additional terms

---

## Related Resources

- [Mozilla Common Voice](https://commonvoice.mozilla.org/) -- Contribute your voice
- [Mozilla Data Collective](https://commonvoice.mozilla.org/en/datasets) -- Download datasets
- [Common Voice GitHub](https://github.com/common-voice/common-voice) -- Source code and documentation
- [Mozilla Discourse (Common Voice)](https://discourse.mozilla.org/c/voice/) -- Community forum
- [HuggingFace (older versions)](https://huggingface.co/mozilla-foundation) -- Pre-2025 dataset versions
- [CSS10](https://github.com/Kyubyong/css10) -- 10-language TTS dataset (complementary to CV for TTS)
- [OpenSLR](https://www.openslr.org/) -- Other speech datasets with more consistent recording quality

---

*Last updated: 2025*
