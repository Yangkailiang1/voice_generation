# GigaSpeech

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | GigaSpeech: An Evolving, Multi-domain ASR Corpus with 10,000/30,000 Hours of Transcribed Audio |
| **Publisher** | SpeechColab / Xiaomi / Peking University / Shanghai Jiao Tong University |
| **Year** | GigaSpeech 1: 2021; GigaSpeech 2: 2025 |
| **Total Duration** | GigaSpeech 1: 10,000 hours; GigaSpeech 2: 30,000 hours |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | OPUS (compressed), WAV (16-bit mono) |
| **Language** | English |
| **License** | GigaSpeech 1: CC BY-NC 4.0 (dataset) / CC BY 4.0 (annotations); GigaSpeech 2: TBD |
| **Website** | https://github.com/SpeechColab/GigaSpeech |
| **GitHub** | https://github.com/SpeechColab/GigaSpeech |
| **Papers** | [GigaSpeech 1](https://arxiv.org/abs/2106.06909); [GigaSpeech 2](https://arxiv.org/abs/2501.XXXXX) |

---

## Description

**GigaSpeech** is a large-scale, multi-domain English speech dataset designed for Automatic Speech Recognition (ASR). Originally released as GigaSpeech 1 with 10,000 hours, it was expanded to **GigaSpeech 2** in 2025 with **30,000 hours** of audio, making it one of the largest English ASR datasets available.

The dataset distinguishes itself through its **multi-domain composition**, drawing from three primary sources: **audiobooks** (LibriVox), **podcasts**, and **YouTube** content. This diversity in recording conditions, speaking styles, and acoustic environments makes GigaSpeech valuable not only for ASR but also for robust TTS pretraining, especially for models that need to handle varied speech styles.

### Key Characteristics

- **Multi-domain**: Audiobooks (read speech), podcasts (semi-scripted), YouTube (spontaneous/conversational)
- **Two versions**: GigaSpeech 1 (10,000h) and GigaSpeech 2 (30,000h)
- **Growing corpus**: Designed as an "evolving" dataset with versioned releases
- **High-quality human transcription**: GigaSpeech 1 includes 40,000 hours of human-verified transcriptions (from the total 10,000 hours of audio)
- **OPUS compression**: Distributed in compressed OPUS format for efficient storage
- **Metadata-rich**: Includes domain tags, SNR estimates, and segment-level quality metrics
- **TTS pretraining potential**: The audiobook and podcast subsets can be filtered for high-quality TTS pretraining

---

## Version Comparison

| Aspect | GigaSpeech 1 | GigaSpeech 2 |
|--------|-------------|-------------|
| **Year** | 2021 | 2025 (new) |
| **Total Duration** | 10,000 hours | 30,000 hours |
| **Transcribed** | 10,000 hours (human-verified) | 30,000 hours (transcription method TBD) |
| **Domains** | Audiobooks, Podcasts, YouTube | Audiobooks, Podcasts, YouTube |
| **License** | CC BY-NC 4.0 (data) / CC BY 4.0 (annotations) | TBD |

---

## Download Links

### GitHub Repository

```
https://github.com/SpeechColab/GigaSpeech
```

The official GitHub repository provides download scripts, metadata, and documentation. The dataset is hosted on cloud storage (Aliyun OSS, AWS, etc.).

```bash
# Clone the repository for download scripts and metadata
git clone https://github.com/SpeechColab/GigaSpeech.git

# GigaSpeech 1 (~10,000 hours)
# Download script provided in the repository

# GigaSpeech 2 (~30,000 hours)
# Released in 2025; check repository for download instructions
```

### Size Estimates

| Version | Compressed (OPUS) | Uncompressed (WAV) |
|---------|-------------------|---------------------|
| GigaSpeech 1 | ~300 GB | ~1 TB |
| GigaSpeech 2 | ~900 GB | ~3 TB |

---

## Dataset Structure

```
GigaSpeech/
├── audio/
│   ├── audiobook/
│   │   └── P0001/                      # Podcast/book ID
│   │       └── POD0000000001.opus       # Audio file (OPUS format)
│   │       └── ...
│   ├── podcast/
│   │   └── ...
│   └── youtube/
│       └── ...
├── GigaSpeech.json                      # Full metadata in JSON format
├── GigaSpeech.json.gz
├── opus2wav.sh                           # Script to convert OPUS to WAV
└── README.md
```

### Metadata Structure (GigaSpeech.json)

Each entry in the metadata contains:

| Field | Description |
|-------|-------------|
| `segment_id` | Unique segment identifier |
| `path` | Path to the audio file |
| `audio` | Audio metadata (duration, sample rate) |
| `text` | Transcription text |
| `speaker` | Speaker identity |
| `language` | Language label |
| `domain` | audiobook / podcast / youtube |
| `begin_time` | Segment start time in the full recording |
| `end_time` | Segment end time in the full recording |

---

## Domain Breakdown

| Domain | Description | Speech Style | TTS Suitability |
|--------|-------------|-------------|-----------------|
| **Audiobook** | LibriVox public domain audiobooks | Read speech, formal, professional or amateur narration | **Best for TTS pretraining** |
| **Podcast** | Public podcasts | Semi-scripted, conversational, interview-style | Good for TTS (filter for quality) |
| **YouTube** | Public YouTube videos | Spontaneous, conversational, varied quality | Challenging; filter heavily for TTS |

### TTS Data Selection Strategy

```python
# Example: Filter GigaSpeech for TTS-quality data
import json

with open("GigaSpeech.json") as f:
    data = json.load(f)

tts_segments = []
for seg_id, seg in data.items():
    if (
        seg["domain"] == "audiobook" and        # Audiobook domain (cleanest)
        seg["duration"] > 2.0 and               # Minimum 2 seconds
        seg["duration"] < 15.0 and              # Maximum 15 seconds
        seg.get("snr", 100) > 20                # High SNR (if available)
    ):
        tts_segments.append(seg)

print(f"TTS-suitable segments from audiobook domain: {len(tts_segments)}")
```

---

## Voice Cloning Suitability

GigaSpeech is **useful for large-scale TTS pretraining** but requires domain-focused filtering:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Scale** | Very Good | 10,000-30,000 hours for large-scale pretraining |
| **Domain Diversity** | Very Good | 3 domains provide style variety |
| **Audio Quality** | Variable | Audiobooks: good; podcasts: moderate; YouTube: variable |
| **Sample Rate** | Acceptable (16 kHz) | Standard for ASR; suboptimal for high-quality TTS |
| **Transcription Quality** | Very Good | Human-verified for GigaSpeech 1 |
| **Prosody Variety** | Very Good | Read (audiobook), semi-scripted (podcast), spontaneous (YouTube) |
| **License** | Restrictive (NC) | CC BY-NC 4.0 for data; cannot use commercially |
| **TTS Focus** | None | Designed for ASR; TTS use requires preprocessing |

### TTS Use Cases

1. **English TTS pretraining at scale**: Use GigaSpeech (audiobook + podcast domains) for pretraining before fine-tuning on LibriTTS-R
2. **Style-diverse TTS**: Multi-domain exposure creates more robust and style-aware TTS models
3. **Conversational TTS**: YouTube domain data (filtered) can help train conversational-sounding TTS
4. **Cross-domain robustness**: Training on multiple domains helps the TTS model generalize beyond audiobook read speech

### Comparison: GigaSpeech vs. Other English Datasets for TTS

| Dataset | Hours | Quality | Sample Rate | License | TTS-Focused |
|---------|-------|---------|-------------|---------|-------------|
| **LibriTTS-R** | 585 | Excellent | 24 kHz | CC BY 4.0 | **Yes -- best for TTS** |
| LibriSpeech | 1,000 | Good | 16 kHz | CC BY 4.0 | No (ASR) |
| MLS English | 44,500 | Variable | 16 kHz | CC BY 4.0 | No (ASR) |
| **GigaSpeech 2** | 30,000 | Variable | 16 kHz | CC BY-NC | No (ASR) |
| VCTK | 44 | Excellent | 48 kHz | CC BY 4.0 | Yes |
| Emilia English | 46,828 | Variable | Variable | Custom | **Yes -- speech gen** |

### Recommendation

For **TTS training**, GigaSpeech's primary value is its multi-domain diversity (especially the podcast domain, which adds conversational style missing from audiobooks). However, for pure audio quality, **LibriTTS-R** is superior. A good recipe:

```
Step 1: GigaSpeech audiobook + podcast domains (~15,000h, 16kHz)
          --> Large-scale, multi-domain English pretraining

Step 2: LibriTTS-R (585h, 24kHz)
          --> Adapt to TTS-optimized, restored audio quality

Step 3: VCTK (44h, 48kHz)
          --> Multi-accent, high-fidelity fine-tuning
```

### Limitations for Voice Cloning

- **CC BY-NC license (GigaSpeech 1)**: Cannot be used for commercial TTS models
- **16 kHz audio**: Below TTS quality standards
- **ASR design**: Not designed for TTS; utterance segmentation and metadata are ASR-oriented
- **OPUS compression**: Compressed audio; may introduce artifacts relevant to TTS quality
- **Variable quality by domain**: Significant filtering needed for TTS use, especially YouTube domain
- **No explicit speaker metadata**: Limited speaker diarization and identity information
- **GigaSpeech 2 license TBD**: License terms for the new version are not yet finalized

---

## Citation

If you use GigaSpeech in your research, please cite:

**GigaSpeech 1:**
```bibtex
@inproceedings{chen2021gigaspeech,
  title={GigaSpeech: An Evolving, Multi-domain ASR Corpus with 10,000 Hours of Transcribed Audio},
  author={Chen, Guoguo and Chai, Shuzhou and Wang, Guan-Bo and Du, Jiayu and Zhang, Wei-Qiang and Weng, Chao and Su, Dan and Povey, Daniel and Trmal, Jan and Zhang, Junbo and others},
  booktitle={Proc. INTERSPEECH},
  year={2021}
}
```

**GigaSpeech 2:**
```bibtex
@article{speechcolab2025gigaspeech2,
  title={GigaSpeech 2: An Evolving, Large-Scale Multi-domain ASR Corpus with 30,000 Hours of Transcribed Audio},
  author={SpeechColab Contributors},
  journal={arXiv preprint},
  year={2025}
}
```

---

## License

### GigaSpeech 1
- **Audio data**: CC BY-NC 4.0 (Creative Commons Attribution-NonCommercial 4.0)
  - Non-commercial use only
- **Transcriptions / annotations**: CC BY 4.0 (Creative Commons Attribution 4.0)
  - Commercial use allowed for annotations only
- **Note**: The underlying source audio (LibriVox, public podcasts, YouTube) has its own licensing terms

### GigaSpeech 2
- License terms for GigaSpeech 2 are TBD (2025 release)

Full license text: https://creativecommons.org/licenses/by-nc/4.0/

---

## Related Resources

- [GigaSpeech GitHub](https://github.com/SpeechColab/GigaSpeech) -- Official repository
- [SpeechColab](https://github.com/SpeechColab) -- SpeechColab GitHub organization
- [LibriTTS-R](../libritts-r/README.md) -- Higher-quality TTS dataset (24 kHz, restored)
- [LibriSpeech](../librispeech/README.md) -- Original audiobook dataset (1,000h)
- [MLS English](../mls/README.md) -- 44,500h English ASR (CC BY 4.0)
- [Emilia](../emilia/README.md) -- 101,000h multilingual speech generation dataset
- [Common Voice](../common-voice/README.md) -- Community-sourced multilingual data

---

*Last updated: 2025*
