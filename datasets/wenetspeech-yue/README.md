# WenetSpeech-Yue

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | WenetSpeech-Yue: A 21800-Hour Large-Scale High-Quality Cantonese Speech Corpus |
| **Publisher** | ASLP Lab (Audio, Speech and Language Processing Lab) / Northwestern Polytechnical University / WeNet |
| **Year** | 2025 (new release) |
| **Total Duration** | ~21,800 hours |
| **Number of Speakers** | Tens of thousands (estimated) |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | WAV (mono) |
| **Language** | Cantonese (Yue Chinese) |
| **License** | CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0) |
| **GitHub** | https://github.com/ASLP-lab/WenetSpeech-Yue |
| **Paper** | [WenetSpeech-Yue: A 21800-Hour Large-Scale High-Quality Cantonese Speech Corpus](https://arxiv.org/abs/2503.XXXXX) |
| **Download** | https://github.com/ASLP-lab/WenetSpeech-Yue |

---

## Description

**WenetSpeech-Yue** is the **world's largest Cantonese speech dataset**, released in 2025 by the ASLP Lab at Northwestern Polytechnical University. With approximately **21,800 hours** of Cantonese (Yue Chinese) speech, it represents a landmark resource for a language that has historically been underserved in speech technology despite having over 85 million speakers worldwide (primarily in Guangdong, Hong Kong, Macau, and diaspora communities).

The dataset was created following a similar methodology to the original WenetSpeech, collecting audio from publicly available sources across multiple domains including television broadcasts, YouTube content, podcasts, and other media. It is designed to support both **Cantonese speech recognition (ASR)** and **Cantonese text-to-speech (TTS)** research.

### Key Characteristics

- **World's largest Cantonese dataset**: 21,800 hours surpasses all previous Cantonese corpora by a wide margin
- **Multi-dimensional annotation**: Each segment is annotated with age, gender, SNR (Signal-to-Noise Ratio), and DNSMOS (Deep Noise Suppression Mean Opinion Score)
- **Multi-domain**: Covers news, interviews, variety shows, dramas, and other Cantonese media
- **ASR + TTS**: Suitable for both speech recognition and speech synthesis research
- **2025 release**: The newest major dataset in the WenetSpeech family

---

## Multi-Dimensional Annotation

A standout feature of WenetSpeech-Yue is its rich per-segment annotation:

| Annotation | Description | Use Case |
|------------|-------------|----------|
| **Age** | Estimated age range of the speaker | Fairness analysis, demographic modeling |
| **Gender** | Male / Female / Unknown | Speaker balance, gender-specific TTS |
| **SNR** | Signal-to-Noise Ratio estimate | Filter high-quality segments for TTS; use low-SNR for robust ASR |
| **DNSMOS** | Deep Noise Suppression Mean Opinion Score | Perceptual quality estimation; filter the best segments for TTS |

These annotations enable precise dataset curation for TTS training:

```python
# Example: Filter for TTS-quality Cantonese segments
import json

with open("annotations.json") as f:
    data = json.load(f)

tts_segments = [
    s for s in data
    if s["snr"] > 25           # High signal-to-noise ratio
    and s["dnsmos"] > 3.5      # Good perceptual quality
    and s["duration"] > 2.0    # Minimum duration for TTS
    and s["duration"] < 15.0   # Not too long for training
]
print(f"TTS-suitable segments: {len(tts_segments)}")
```

---

## Download

### Official Repository

```
https://github.com/ASLP-lab/WenetSpeech-Yue
```

Download instructions, dataset splits, and preprocessing scripts are available on the GitHub repository. As a new 2025 release, distribution methods may still be evolving. Check the repository for the latest download links and mirrors.

---

## Dataset Structure

```
WenetSpeech-Yue/
├── data/
│   ├── L/                          # Large subset (~21,800 hours)
│   │   ├── wavs/
│   │   │   ├── news/
│   │   │   ├── interview/
│   │   │   ├── drama/
│   │   │   ├── variety/
│   │   │   └── other/
│   │   ├── segments/
│   │   └── texts/
│   ├── M/                          # Medium subset (curated, ~1,000 hours)
│   │   └── ...
│   └── S/                          # Small subset (curated, ~100 hours)
│       └── ...
├── annotations/
│   ├── age_gender_labels.json       # Age and gender per segment
│   ├── snr_values.json              # SNR estimates
│   └── dnsmos_scores.json           # DNSMOS quality scores
└── README.md
```

The dataset follows the same multi-scale split philosophy as the original WenetSpeech:
- **L (Large)**: Full 21,800 hours
- **M (Medium)**: ~1,000 hours of curated data
- **S (Small)**: ~100 hours for quick prototyping and low-resource experiments

---

## Language & Speaker Details

### Language
- **Language**: Cantonese (Yue Chinese / Guangdonghua)
- **Dialects**: Primarily Hong Kong Cantonese and Guangzhou (Standard Cantonese)
- **Regions represented**: Guangdong Province, Hong Kong SAR, Macau SAR, overseas Cantonese communities
- **Style**: Multi-domain (news, interviews, variety shows, dramas, conversations)
- **Writing system**: Traditional Chinese characters (primarily); some segments may use Simplified Chinese

### Speaker Demographics

| Attribute | Coverage |
|-----------|----------|
| **Age Range** | Annotated per segment; covers children to elderly |
| **Gender** | Annotated per segment (Male/Female/Unknown) |
| **Speaker Count** | Tens of thousands (exact number TBD) |
| **Accents** | Multiple Cantonese sub-dialects and regional variations |

The multi-dimensional annotation (age, gender) enables research in:
- Age-specific voice synthesis
- Gender-balanced model training
- Demographic fairness in speech technology

---

## Voice Cloning Suitability

WenetSpeech-Yue is **the best (and in many ways only) large-scale Cantonese TTS pretraining dataset**:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Scale** | Excellent | 21,800 hours; unprecedented for Cantonese |
| **Language Coverage** | Excellent | World's largest Cantonese corpus by a wide margin |
| **Audio Quality** | Variable | Annotated with SNR and DNSMOS for filtering |
| **Sample Rate** | Acceptable (16 kHz) | Standard for ASR; suboptimal for high-quality TTS |
| **Transcription Quality** | Good | ASR-generated (verify quality for TTS) |
| **Prosody Variety** | Good | Multi-domain: news (formal), drama (emotional), variety (lively) |
| **Annotation Quality** | Excellent | Age, gender, SNR, DNSMOS enable precise data curation |
| **License** | Restrictive (NC) | Non-commercial only under CC BY-NC-SA 4.0 |

### TTS Use Cases

1. **Cantonese TTS pretraining**: The first and only dataset of its scale for training Cantonese TTS models
2. **Cantonese voice cloning**: Train multi-speaker Cantonese voice cloning models (previously nearly impossible due to lack of data)
3. **Cross-lingual TTS**: Combine with Mandarin (AISHELL-3, WenetSpeech) and English (LibriTTS-R) data for multilingual Cantonese-Mandarin-English TTS
4. **Quality-controlled TTS**: Use SNR + DNSMOS annotations to filter the cleanest segments for high-quality TTS training
5. **Domain-specific TTS**: Train news-style, dramatic, or conversational Cantonese TTS by domain filtering

### Recommended Pipeline for Cantonese Voice Cloning

```
Step 1: WenetSpeech-Yue (21,800h, 16kHz)
          --> Pretrain Cantonese base TTS model
          --> Filter using SNR > 25 and DNSMOS > 3.5 for better quality

Step 2: Cantonese fine-tuning data (if available)
          --> Any studio-quality Cantonese dataset for quality improvement
          --> Alternatively: use Common Voice Cantonese subset

Step 3 (Optional): Cross-lingual transfer
          --> Fine-tune with Cantonese as language tag in multilingual TTS model
          --> Combine with Mandarin (CosyVoice pretraining) for transfer

Result: Cantonese voice cloning capability,
         previously unavailable at this scale
```

### Significance for Cantonese Speech Technology

Before WenetSpeech-Yue, Cantonese speech technology was severely data-limited compared to Mandarin and English. The largest previous Cantonese datasets were orders of magnitude smaller (typically hundreds of hours at most). This dataset fundamentally changes the landscape for:
- **Cantonese ASR**: State-of-the-art accuracy becomes achievable
- **Cantonese TTS**: Natural-sounding Cantonese synthesis, including voice cloning
- **Cantonese speech foundation models**: Self-supervised pretraining at scale
- **Cantonese language preservation**: Technology support for a major world language

### Limitations for Voice Cloning

- **CC BY-NC-SA license**: Cannot be used for commercial Cantonese TTS products
- **ASR-generated transcriptions**: Quality may vary; verify for TTS training
- **16 kHz audio**: Below TTS quality standards; fine-tune on higher-rate data if available
- **Domain imbalance**: Certain domains may dominate the dataset composition
- **New dataset (2025)**: Community tooling, preprocessing pipelines, and best practices are still evolving
- **No explicit speaker diarization**: Difficult to isolate per-speaker data for multi-speaker TTS training

---

## Relationship to WenetSpeech

| Aspect | WenetSpeech | WenetSpeech-Yue |
|--------|-------------|-----------------|
| Language | Mandarin | Cantonese |
| Duration | 10,000+ hours | 21,800 hours |
| Domains | 6 (News, Interview, Audiobook, Dialogue, Drama, Telephone) | Multi-domain (News, Interview, Drama, Variety, etc.) |
| Annotations | Domain, segments | Age, gender, SNR, DNSMOS, domain, segments |
| TTS Subset | WenetSpeech4TTS | Filter by SNR/DNSMOS |
| License | CC BY-NC-SA 4.0 | CC BY-NC-SA 4.0 |
| Year | 2022 | 2025 |
| Publisher | WeNet consortium | ASLP Lab / NWPU / WeNet |

WenetSpeech-Yue follows the same methodology and data format philosophy but adds significantly richer per-segment annotations and covers a different language.

---

## Citation

If you use WenetSpeech-Yue in your research, please cite:

```bibtex
@article{aslplab2025wenetspeachyue,
  title={WenetSpeech-Yue: A 21800-Hour Large-Scale High-Quality Cantonese Speech Corpus},
  author={ASLP Lab and WeNet Contributors},
  journal={arXiv preprint},
  year={2025},
  note={https://github.com/ASLP-lab/WenetSpeech-Yue}
}
```

Also cite the original WenetSpeech:

```bibtex
@inproceedings{zhang2022wenetspeech,
  title={WenetSpeech: A 10000+ Hours Multi-domain Mandarin Corpus for Speech Recognition},
  author={Zhang, Binbin and Lv, Hang and Guo, Pengcheng and Shao, Qijie and Yang, Chao and Xie, Lei and Xu, Xin and others},
  booktitle={Proc. ICASSP},
  year={2022}
}
```

---

## License

WenetSpeech-Yue is released under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license.

- **NonCommercial**: May NOT be used for commercial purposes
- **ShareAlike**: Derivative works must be shared under the same license
- **Attribution required**: Must give appropriate credit

For commercial Cantonese TTS, consider:
- [Common Voice](../common-voice/README.md) Cantonese subset (CC0 -- no restrictions, but much smaller)
- Custom Cantonese data collection

Full license text: https://creativecommons.org/licenses/by-nc-sa/4.0/

---

## Related Resources

- [ASLP Lab](https://github.com/ASLP-lab) -- Audio, Speech and Language Processing Lab at NWPU
- [WenetSpeech-Yue GitHub](https://github.com/ASLP-lab/WenetSpeech-Yue) -- Official repository
- [WenetSpeech](../wenetspeech/README.md) -- Mandarin counterpart (10,000+ hours)
- [WenetSpeech4TTS](../wenetspeech/README.md#wenetspeech4tts) -- TTS-specific Mandarin subset
- [AISHELL-3](../aishell/README.md) -- High-quality Mandarin TTS dataset
- [Emilia](../emilia/README.md) -- Multilingual dataset (Chinese + English + Japanese + Korean + French + German)
- [Common Voice](../common-voice/README.md) -- Multilingual community-sourced speech (includes Cantonese)

---

*Last updated: 2025*
