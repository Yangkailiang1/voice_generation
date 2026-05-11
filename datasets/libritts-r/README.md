# LibriTTS-R

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | LibriTTS-R: A Restored Multi-Speaker Text-to-Speech Corpus |
| **Publisher** | Google Research |
| **Year** | 2023 |
| **Total Duration** | 585 hours |
| **Number of Speakers** | 2,456 (1,105 female, 1,305 male, 46 unknown) |
| **Sample Rate** | 24,000 Hz |
| **Audio Format** | 16-bit PCM WAV (mono) |
| **Language** | English |
| **License** | CC BY 4.0 |
| **OpenSLR ID** | SLR141 |
| **Paper** | [LibriTTS-R: A Restored Multi-Speaker Text-to-Speech Corpus](https://arxiv.org/abs/2305.18802) |
| **Download** | https://www.openslr.org/141/ |

---

## Description

LibriTTS-R is a **restored version** of the LibriTTS corpus, produced by Google Research. It is widely regarded as the **best open-source English TTS dataset** available. The original LibriTTS recordings, derived from LibriSpeech audiobooks, underwent processing through a speech restoration pipeline called **Miipher**, which denoises, dereverberates, and enhances the audio quality while preserving speaker identity and linguistic content.

Key improvements over the original LibriTTS:
- **Denoising**: Background noise from the original LibriVox audiobook recordings is reduced.
- **Dereverberation**: Room reverberation artifacts are mitigated.
- **Bandwidth extension**: Improved high-frequency content.
- **Preserved speaker identity**: The restoration process maintains the unique characteristics of each speaker.

LibriTTS-R is the primary TTS training dataset for many state-of-the-art English voice cloning models, including F5-TTS, MegaTTS3, Chatterbox, and VoiceCraft.

---

## Subsets & File Sizes

LibriTTS-R follows the same split structure as the original LibriTTS and LibriSpeech:

| Subset | Duration | File Size | Description |
|--------|----------|-----------|-------------|
| `train-clean-100` | ~100 hours | ~8.1 GB | High-quality recordings with low WER (clean speech) |
| `train-clean-360` | ~360 hours | ~28 GB | High-quality recordings with low WER (clean speech) |
| `train-other-500` | ~500 hours | ~46 GB | More challenging recordings with higher WER (diverse speech) |
| `dev-clean` | ~5.4 hours | - | Development set (clean) |
| `dev-other` | ~5.3 hours | - | Development set (other) |
| `test-clean` | ~5.4 hours | - | Test set (clean) |
| `test-other` | ~5.1 hours | - | Test set (other) |

> The data is organized in the same speaker-book-chapter hierarchy as LibriTTS. Each subdirectory corresponds to a public domain audiobook from the LibriVox project.

---

## Download Links

### Recommended: OpenSLR

```
https://www.openslr.org/141/
```

Direct download links from OpenSLR:

```bash
# train-clean-100 (~8.1 GB)
wget https://www.openslr.org/resources/141/train_clean_100.tar.gz

# train-clean-360 (~28 GB)
wget https://www.openslr.org/resources/141/train_clean_360.tar.gz

# train-other-500 (~46 GB)
wget https://www.openslr.org/resources/141/train_other_500.tar.gz

# dev sets
wget https://www.openslr.org/resources/141/dev_clean.tar.gz
wget https://www.openslr.org/resources/141/dev_other.tar.gz

# test sets
wget https://www.openslr.org/resources/141/test_clean.tar.gz
wget https://www.openslr.org/resources/141/test_other.tar.gz
```

---

## Dataset Structure

```
LibriTTS-R/
├── train-clean-100/
│   ├── 19/                          # Speaker ID
│   │   ├── 198/                     # Book/Chapter ID
│   │   │   ├── 19_198_000001_000001.wav
│   │   │   ├── 19_198_000001_000001.normalized.txt
│   │   │   ├── 19_198_000001_000002.wav
│   │   │   ├── 19_198_000001_000002.normalized.txt
│   │   │   └── ...
│   │   └── ...
│   └── ...
├── train-clean-360/
├── train-other-500/
├── dev-clean/
├── dev-other/
├── test-clean/
└── test-other/
```

Each audio file follows the naming convention: `{speaker_id}_{book_id}_{utterance_id}_{subsegment_id}.wav`

Text transcriptions are provided in normalized form (`.normalized.txt` files) and original form (`.original.txt` files).

---

## Speaker Demographics

LibriTTS-R inherits the speaker distribution from the original LibriTTS derived from LibriSpeech:

| Subset | Total Speakers | Female | Male |
|--------|---------------|--------|------|
| train-clean-100 | 247 | 96 | 151 |
| train-clean-360 | 904 | 374 | 530 |
| train-other-500 | 1,160 | 564 | 596 |
| **All train** | **2,311** | **1,034** | **1,277** |

Speakers are derived from public domain LibriVox audiobook narrators. Each speaker typically corresponds to a single narrator with consistent voice characteristics across their recordings of a particular book.

---

## Voice Cloning Suitability

LibriTTS-R is **excellent for English voice cloning and TTS training**:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Audio Quality** | Excellent | Professionally restored with Miipher; minimal noise and reverberation |
| **Speaker Diversity** | High | 2,456 speakers across genders and ages |
| **Recording Consistency** | Good | Single-speaker audiobook recordings, consistent per speaker |
| **Prosody Variety** | Very Good | Read speech with natural prosody patterns |
| **Sample Rate** | Good (24 kHz) | Higher than standard 16 kHz ASR datasets, suitable for TTS |
| **Transcription Quality** | Very Good | Professionally transcribed audiobooks with normalized text |
| **Phonetic Coverage** | Very Good | Diverse English vocabulary across audiobook genres |
| **Cross-Speaker Generation** | Good | Multiple speakers reading similar text enables voice conversion research |

### Recommended Use Cases

1. **Primary TTS training data** for English voice cloning models (e.g., F5-TTS, MegaTTS3, Chatterbox)
2. **Multi-speaker TTS** -- train a single model that can synthesize any of 2,456 voices
3. **Voice conversion** -- use paired utterances from different speakers reading the same books
4. **Speaker encoder training** -- diverse speakers for learning speaker embeddings
5. **Fine-tuning base models** -- use train-clean-360 for high-quality fine-tuning

### Limitations

- **Read speech only**: All recordings are audiobook narration, which differs from conversational or emotional speech
- **Limited accent diversity**: Speakers are primarily North American and British English from LibriVox
- **No emotional labeling**: No explicit emotion, style, or speaking-rate annotations
- **Audiobook domain bias**: Vocabulary and prosody are biased toward literary fiction and non-fiction

---

## Relationship to Other Datasets

```
LibriSpeech (ASR, 1,000h, 16kHz, CC BY 4.0)
    │
    └── LibriTTS (TTS, 585h, 24kHz, CC BY 4.0)
            │   Text normalization, utterance segmentation for TTS
            │
            └── LibriTTS-R (TTS, 585h, 24kHz, CC BY 4.0)  <-- THIS DATASET
                    Miipher speech restoration pipeline
                    Denoising + dereverberation + bandwidth extension
```

- **LibriSpeech** (SLR12): The original 1,000-hour ASR corpus at 16 kHz that all variants are derived from.
- **LibriTTS** (SLR72): A TTS-oriented derivative with 24 kHz audio and text normalization. Still available if you want the unrestored original.
- **LibriTTS-R** (SLR141): The restored version. **This is the recommended dataset for TTS.**

---

## Quick Start

```bash
# Download the training data
wget https://www.openslr.org/resources/141/train_clean_360.tar.gz
wget https://www.openslr.org/resources/141/train_other_500.tar.gz

# Extract
tar -xzf train_clean_360.tar.gz
tar -xzf train_other_500.tar.gz

# Total: ~860 hours of restored, high-quality TTS training data
```

### For Minimal English Voice Cloning Training

If storage or compute is limited, start with `train-clean-360` (360 hours, 28 GB):

```bash
wget https://www.openslr.org/resources/141/train_clean_360.tar.gz
tar -xzf train_clean_360.tar.gz
```

This subset alone provides sufficient data for training a high-quality multi-speaker English TTS model.

---

## Citation

If you use LibriTTS-R in your research, please cite:

```bibtex
@inproceedings{koizumi2023librittsr,
  title={LibriTTS-R: A Restored Multi-Speaker Text-to-Speech Corpus},
  author={Koizumi, Yuma and Zen, Heiga and Karita, Shigeki and Ding, Yifan and Yatabe, Kohei and Morioka, Nobuyuki and Bacchiani, Michiel and Zhang, Yu and Hanai, Takuya},
  booktitle={Proc. INTERSPEECH},
  year={2023}
}
```

Also cite the original LibriTTS and LibriSpeech:

```bibtex
@inproceedings{zen2019libritts,
  title={LibriTTS: A Corpus Derived from LibriSpeech for Text-to-Speech},
  author={Zen, Heiga and Dang, Viet and Clark, Rob and Zhang, Yu and Weiss, Ron J. and Jia, Ye and Chen, Zhifeng and Wu, Yonghui},
  booktitle={Proc. INTERSPEECH},
  year={2019}
}

@inproceedings{panayotov2015librispeech,
  title={LibriSpeech: an ASR corpus based on public domain audio books},
  author={Panayotov, Vassil and Chen, Guoguo and Povey, Daniel and Khudanpur, Sanjeev},
  booktitle={Proc. ICASSP},
  year={2015}
}
```

---

## License

LibriTTS-R is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. This allows commercial use, modification, and redistribution with proper attribution. The underlying LibriVox audiobook recordings are in the public domain.

- **Commercial use**: Allowed
- **Modification**: Allowed
- **Redistribution**: Allowed (with attribution)
- **Attribution required**: Yes

Full license text: https://creativecommons.org/licenses/by/4.0/

---

## Related Resources

- [OpenSLR SLR141](https://www.openslr.org/141/) -- Official download page
- [Original LibriTTS (SLR72)](https://www.openslr.org/72/) -- Unrestored version for comparison
- [LibriSpeech (SLR12)](https://www.openslr.org/12/) -- Original ASR corpus
- [LibriVox](https://librivox.org/) -- Source of public domain audiobooks
- [Miipher](https://github.com/tencent-ailab/miipher) -- Speech restoration model by Tencent AI Lab (note: different from the Google pipeline used here; Google's Miipher implementation is internal)

---

*Last updated: 2025*
