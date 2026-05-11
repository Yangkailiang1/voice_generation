# VoxCeleb

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | VoxCeleb: A Large-Scale Speaker Identification Dataset |
| **Publisher** | Visual Geometry Group (VGG), University of Oxford |
| **Year** | VoxCeleb1: 2017; VoxCeleb2: 2018 |
| **Total Duration** | ~2,000+ hours (VoxCeleb1: ~352h, VoxCeleb2: ~2,442h combined) |
| **Number of Speakers** | VoxCeleb1: 1,251; VoxCeleb2: 6,112; Combined: 7,363 |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | WAV (mono, 16-bit) |
| **Language** | Multilingual (primarily English, with other languages present in YouTube interviews) |
| **License** | CC BY 4.0 |
| **Website** | https://www.robots.ox.ac.uk/~vgg/data/voxceleb/ |
| **Papers** | [VoxCeleb1](https://www.robots.ox.ac.uk/~vgg/publications/2017/Nagrani17/nagrani17.pdf); [VoxCeleb2](https://www.robots.ox.ac.uk/~vgg/publications/2018/Chung18a/chung18a.pdf) |
| **Download** | https://www.robots.ox.ac.uk/~vgg/data/voxceleb/ |

---

## Description

**VoxCeleb** is a large-scale audio-visual speaker identification dataset created by the Visual Geometry Group (VGG) at the University of Oxford. The data is collected from **YouTube celebrity interview videos**, providing a massive, diverse, and challenging dataset for speaker recognition research.

While VoxCeleb was primarily designed for **speaker verification** and **speaker identification**, it has become a critical component in the **voice cloning pipeline** as well. Many state-of-the-art voice cloning models (e.g., OpenVoice, SV2TTS, YourTTS) use VoxCeleb to train the **speaker encoder** -- the component that extracts speaker identity embeddings from reference audio, enabling zero-shot voice cloning.

### Key Characteristics

- **Real-world conditions**: YouTube interview videos with natural background noise, music, reverberation, and variable recording quality
- **Fully automated pipeline**: Audio is extracted from videos using an automated pipeline; no manual curation
- **Celebrity speakers**: Speakers are public figures (actors, politicians, athletes, musicians, etc.) with available YouTube interviews
- **Audio-visual**: VoxCeleb2 includes both audio and video (facial data) for multimodal research
- **Balanced gender**: Near 50/50 gender balance across speakers
- **Multilingual**: While primarily English, speakers from many countries and languages appear in the data

---

## Dataset Versions

### VoxCeleb1 (2017)

| Property | Value |
|----------|-------|
| **Speakers** | 1,251 |
| **Utterances** | 153,516 |
| **Duration** | ~352 hours |
| **Source** | YouTube interview videos |
| **Unique characteristic** | Original release; widely cited benchmark |

### VoxCeleb2 (2018)

| Property | Value |
|----------|-------|
| **Speakers** | 6,112 |
| **Utterances** | 1,128,246 |
| **Duration** | ~2,442 hours (per-speaker; videos may overlap) |
| **Source** | YouTube interview videos |
| **Unique characteristic** | 6x more speakers than VoxCeleb1; includes visual modality |

### Combined

| Property | Value |
|----------|-------|
| **Speakers** | 7,363 (disjoint sets; no overlap between VoxCeleb1 and VoxCeleb2) |
| **Total utterances** | ~1.28 million |
| **Approximate total duration** | ~2,000+ hours of audio |

Note: There is **no speaker overlap** between VoxCeleb1 and VoxCeleb2. The 6,112 speakers in VoxCeleb2 are entirely distinct from the 1,251 speakers in VoxCeleb1.

---

## Download Links

### Official VGG Website

```
https://www.robots.ox.ac.uk/~vgg/data/voxceleb/
```

Registration with an academic email address is typically required for download. The dataset is provided as a set of video URLs and download scripts (the videos must be downloaded from YouTube by the user):

```bash
# VoxCeleb1
# Download from: https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox1.html

# VoxCeleb2
# Download from: https://www.robots.ox.ac.uk/~vgg/data/voxceleb/vox2.html
```

Due to the nature of YouTube content, some videos may become unavailable over time. The VGG website tracks availability statistics.

### Pre-Extracted Audio Versions

Some community-maintained mirrors provide pre-extracted audio:
- Various cloud storage links (check community forums)
- Processed versions on HuggingFace (speaker embeddings, not raw audio)

---

## Dataset Structure

```
VoxCeleb1/
├── vox1_dev_wav/
│   └── wav/
│       ├── id10001/                   # Speaker ID
│       │   ├── 1zcIwhmdeo4/           # YouTube video ID
│       │   │   ├── 00001.wav          # Segment from this video
│       │   │   ├── 00002.wav
│       │   │   └── ...
│       │   └── ...                    # Multiple videos per speaker
│       └── ...
└── vox1_test_wav/
    └── wav/
        └── ...                        # Held-out speakers for evaluation

VoxCeleb2/
├── dev/
│   └── aac/                           # M4A audio files
│       ├── id00012/                   # Speaker ID
│       │   ├── 21Uxsk56VDQ/           # YouTube video ID
│       │   │   ├── 00001.m4a
│       │   │   ├── 00002.m4a
│       │   │   └── ...
│       │   └── ...
│       └── ...
└── test/
    └── aac/
        └── ...                        # Held-out speakers for evaluation
```

Each speaker has multiple YouTube videos, and each video is segmented into short utterances (typically 3-10 seconds). This structure reflects the "in the wild" nature of the data: multiple recording sessions (videos), multiple utterances per session.

### Key Structural Notes
- **Multi-session**: Each YouTube video acts as a "session" -- different videos of the same celebrity may have different recording conditions (studio interview, outdoor press conference, etc.)
- **No transcriptions**: VoxCeleb does not include text transcriptions. It is audio (and video) only.
- **VoxCeleb1 format**: WAV files
- **VoxCeleb2 format**: M4A (AAC) audio; commonly converted to WAV during preprocessing

---

## Language & Speaker Details

### Language
- **Primary language**: English (majority of interviews are in English)
- **Other languages**: Hindi, Spanish, French, Arabic, and many other languages appear when international celebrities are interviewed in their native languages
- **Code-switching**: Some interviews contain code-switching between English and other languages
- **Accents**: Very wide range of English accents (American, British, Indian, Australian, European, African, etc.)

### Speaker Demographics

| Gender | VoxCeleb1 | VoxCeleb2 | Combined |
|--------|-----------|-----------|----------|
| Male | 690 (55%) | ~3,200 (52%) | ~3,890 |
| Female | 561 (45%) | ~2,912 (48%) | ~3,473 |
| **Total** | **1,251** | **~6,112** | **~7,363** |

### Speaker Characteristics
- **Public figures**: Actors, politicians, athletes, musicians, journalists, comedians, talk show hosts
- **Native + non-native English**: Wide range of English proficiency and accent variation
- **Age diversity**: From young celebrities to elderly public figures
- **No speaker metadata**: Age, nationality, and language information are not explicitly labeled (can be inferred from celebrity identity)

---

## Voice Cloning Suitability

VoxCeleb is **excellent for training speaker encoders** but **not suitable as primary TTS training data**:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Speaker Diversity** | Excellent | 7,363 speakers; unmatched for learning speaker representations |
| **Real-World Conditions** | Excellent | Diverse acoustic environments improve robustness |
| **Audio Quality** | Variable | YouTube audio: compressed, noisy, reverberant, music overlays |
| **Sample Rate** | Low (16 kHz) | Compressed YouTube audio; insufficient for high-quality TTS |
| **Transcriptions** | None | No text; cannot be used for TTS training |
| **Prosody Variety** | Very Good | Natural conversational speech (interviews) |
| **Language Coverage** | Good | Multilingual in practice, though English-dominant |
| **Per-Speaker Data** | Variable | Varies by celebrity; more famous = more video data |

### Primary Use Case: Speaker Encoder Training

VoxCeleb's role in voice cloning is training the **speaker encoder** -- the neural network that converts a reference audio clip into a speaker embedding vector. This embedding captures voice identity (timbre, pitch, accent) independently of linguistic content.

```
VoxCeleb Speaker Encoder Training Pipeline:

VoxCeleb Audio (7,363 speakers)
    │
    ├── Train speaker verification model
    │   (e.g., ECAPA-TDNN, ResNet-SE, RawNet3)
    │   Task: Given two audio clips, determine if same speaker
    │
    └── Use trained model as speaker encoder
        Input: Reference audio clip
        Output: Fixed-dimensional speaker embedding vector
        Used in: Zero-shot voice cloning TTS models
```

### Models That Use VoxCeleb for Speaker Encoders

| Model | How VoxCeleb Is Used |
|-------|-----------------------|
| **SV2TTS** (Google) | Speaker encoder trained on VoxCeleb1 + VoxCeleb2 |
| **OpenVoice** | Speaker encoder trained on VoxCeleb2 |
| **YourTTS** | Speaker encoder trained on VoxCeleb1 + VoxCeleb2 |
| **XTTS** | Speaker encoder trained on VoxCeleb2 |
| **Tortoise-TTS** | Custom speaker encoder trained on VoxCeleb |
| **RVC** | Feature extraction / speaker embedding training |
| **GPT-SoVITS** | Speaker embedding pretraining |

### Training Recipe for Speaker Encoder

```bash
# Typical speaker encoder training on VoxCeleb2

# Step 1: Download VoxCeleb2 dev set (5,994 speakers)
# Step 2: Convert M4A to WAV at 16 kHz
# Step 3: Train speaker verification model with angle-prototypical loss
#         or standard softmax + cross-entropy
# Step 4: Extract speaker embeddings from penultimate layer
# Step 5: Use embeddings as conditioning in TTS model

# Model architecture examples:
# - ECAPA-TDNN (state-of-the-art)
# - ResNet-34/50 + SE blocks
# - RawNet3 (raw waveform input)
```

### Why VoxCeleb Is Not Used for Direct TTS Training

| Limitation | Explanation |
|------------|-------------|
| **No text transcriptions** | TTS requires paired audio-text data; VoxCeleb is audio-only |
| **16 kHz compressed audio** | YouTube M4A/AAC compression reduces quality; TTS needs higher quality |
| **Background noise & music** | Interview videos have music, applause, ambient noise |
| **Variable utterance quality** | Uncontrolled recording conditions produce inconsistent audio |
| **No phonetic alignment** | Utterances are not aligned with text at a phonetic level |

---

## Comparison: VoxCeleb vs. VCTK for Voice Cloning

| Aspect | VoxCeleb | VCTK |
|--------|----------|------|
| Speakers | 7,363 | 110 |
| Duration | ~2,000+ hours | ~44 hours |
| Audio quality | Variable (YouTube) | Excellent (semi-anechoic chamber) |
| Sample rate | 16 kHz | 48 kHz |
| Transcriptions | None | Provided |
| Recording control | Uncontrolled | Controlled |
| Speaker encoder training | Excellent | Good |
| Direct TTS training | Not possible | Very Good |

**Both are typically used together**: VoxCeleb for speaker encoder training, VCTK (and LibriTTS-R) for TTS model training.

---

## Citation

If you use VoxCeleb in your research, please cite both papers:

**VoxCeleb1:**
```bibtex
@inproceedings{nagrani2017voxceleb,
  title={VoxCeleb: A Large-Scale Speaker Identification Dataset},
  author={Nagrani, Arsha and Chung, Joon Son and Zisserman, Andrew},
  booktitle={Proc. INTERSPEECH},
  year={2017}
}
```

**VoxCeleb2:**
```bibtex
@inproceedings{chung2018voxceleb2,
  title={VoxCeleb2: Deep Speaker Recognition},
  author={Chung, Joon Son and Nagrani, Arsha and Zisserman, Andrew},
  booktitle={Proc. INTERSPEECH},
  year={2018}
}
```

---

## License

VoxCeleb is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license for the dataset compilation and annotations. However, the underlying YouTube videos have their own copyright terms. The dataset is distributed as a list of video URLs with instructions for downloading.

- **Research use**: Allowed (academic)
- **Commercial use**: Check YouTube terms of service for the underlying videos
- **Attribution required**: Yes (CC BY 4.0 for the dataset)

Full license text: https://creativecommons.org/licenses/by/4.0/

---

## Related Resources

- [VoxCeleb Official](https://www.robots.ox.ac.uk/~vgg/data/voxceleb/) -- Download and documentation
- [VoxCeleb Trainer (SpeechBrain)](https://github.com/speechbrain/speechbrain/tree/develop/recipes/VoxCeleb) -- Speaker recognition training recipes
- [VoxCeleb Trainer (WeSpeaker)](https://github.com/wenet-e2e/wespeaker) -- Speaker embedding toolkit
- [SV2TTS](https://github.com/CorentinJ/Real-Time-Voice-Cloning) -- Voice cloning with VoxCeleb-trained speaker encoder
- [ECAPA-TDNN](https://github.com/TaoRuijie/ECAPA-TDNN) -- State-of-the-art speaker embedding model
- [VCTK](../vctk/README.md) -- TTS training data (often paired with VoxCeleb encoder)
- [LibriTTS-R](../libritts-r/README.md) -- Primary English TTS training data

---

*Last updated: 2025*
