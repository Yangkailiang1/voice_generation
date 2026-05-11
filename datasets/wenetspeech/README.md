# WenetSpeech

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | WenetSpeech: A 10000+ Hours Multi-domain Mandarin Corpus for Speech Recognition |
| **Publisher** | WeNet / Northwestern Polytechnical University / Mobvoi / AISPEECH / Tsinghua University / Xiaomi / Peking University / Hillhouse AISHELL |
| **Year** | 2022 |
| **Total Duration** | 10,000+ hours |
| **Number of Speakers** | Tens of thousands (estimated) |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | WAV (mono) |
| **Language** | Chinese Mandarin |
| **License** | CC BY-NC-SA 4.0 (Creative Commons Attribution-NonCommercial-ShareAlike 4.0) |
| **Website** | https://wenet-e2e.github.io/WenetSpeech/ |
| **GitHub** | https://github.com/wenet-e2e/WenetSpeech |
| **Paper** | [WenetSpeech: A 10000+ Hours Multi-domain Mandarin Corpus for Speech Recognition](https://arxiv.org/abs/2110.03370) (ICASSP 2022) |
| **Download** | https://wenet-e2e.github.io/WenetSpeech/ |

---

## Description

**WenetSpeech** is one of the largest openly available Chinese Mandarin speech datasets, containing over **10,000 hours** of speech data. It was created by the WeNet team in collaboration with multiple academic and industrial partners to address the need for a large-scale, diverse, freely available Mandarin speech corpus.

The dataset spans **6 distinct domains**, providing unprecedented diversity in recording conditions, speaking styles, and acoustic environments for a Mandarin dataset. It was the training backbone for the original **CosyVoice** Chinese voice cloning model and is widely used in both ASR and TTS research for Chinese.

### Key Characteristics

- **10,000+ hours** of audio, making it the largest open-source Mandarin speech corpus at its release
- **6 domains**: News, Interview, Audiobook, Dialogue, Drama, and Telephone
- **Multi-domain**: Covers formal, informal, scripted, spontaneous, and conversational speech
- **Real-world conditions**: Varying recording quality, background noise, and acoustic environments
- **Pre-segmented**: Utterances are segmented with automatic VAD and aligned with ASR-generated transcriptions
- **WenetSpeech4TTS subset**: A curated subset specifically for TTS pretraining (used by CosyVoice)

---

## Domain Breakdown

| Domain | Description | Characteristics |
|--------|-------------|-----------------|
| **News** | TV and radio news broadcasts | Formal, clear pronunciation, professional recording |
| **Interview** | TV and radio interviews | Semi-formal, dialogic, variable background noise |
| **Audiobook** | Audiobook recordings | Read speech, longer utterances, narrative prosody |
| **Dialogue** | Talk shows, panel discussions | Conversational, overlapping speech, informal |
| **Drama** | TV dramas and movies | Emotional, varied speaking styles, background music |
| **Telephone** | Phone call recordings | Narrowband, compressed, conversational |

This multi-domain coverage makes WenetSpeech unique among Chinese datasets. The Audiobook domain is closest to TTS-style data, while the Interview, Dialogue, and Drama domains introduce conversational and prosodic variation that can improve a model's robustness.

---

## Download

### Official Download Portal

```
https://wenet-e2e.github.io/WenetSpeech/
```

### Download Process

1. Visit the official WeNet website for the download links
2. The data is hosted on various mirrors (Aliyun OSS, etc.)
3. Due to the large size, the dataset is split into multiple archives

```bash
# Example download script (check official website for current links)
# The dataset is typically split into:
# - Part 1 (News, Interview): ~500 GB
# - Part 2 (Audiobook, Dialogue): ~400 GB
# - Part 3 (Drama, Telephone): ~200 GB
```

The exact download method and links change periodically. Always refer to the official website for the most up-to-date instructions.

### Preprocessed / Subset Versions

- **WenetSpeech4TTS**: A curated TTS-specific subset available through the CosyVoice project
- Various community-uploaded processed versions on HuggingFace (check for the latest)

---

## Dataset Structure

```
WenetSpeech/
├── L/                               # Large subset (10000+ hours)
│   ├── AUDIO_INFO.json
│   ├── texts                        # Text transcriptions
│   ├── segments                     # Segment lists
│   └── wavs/                        # Audio files
│       ├── news/
│       ├── interview/
│       ├── audiobook/
│       ├── audio/
│       ├── drama/
│       └── telephone/
├── M/                               # Medium subset (~1000 hours)
│   └── ...
├── S/                               # Small subset (~100 hours)
│   └── ...
└── DEV/                             # Development set (~20 hours)
    └── ...
```

The dataset provides three pre-defined training subsets of different scales to accommodate various computational budgets:
- **L (Large)**: Full 10,000+ hours
- **M (Medium)**: ~1,000 hours
- **S (Small)**: ~100 hours

Each audio file is accompanied by an ASR-generated transcription (automatically transcribed, not manually verified). This is an important distinction from datasets like AISHELL-3, which have manually verified transcriptions.

---

## WenetSpeech4TTS

**WenetSpeech4TTS** is a specially curated subset of WenetSpeech designed for TTS pretraining. It was used as the primary pretraining corpus for **CosyVoice** (by Alibaba / FunAudioLLM) and **CosyVoice 2**, two of the most prominent Chinese voice cloning models.

### Characteristics of WenetSpeech4TTS

- **Filtered for audio quality**: Higher SNR, cleaner recordings selected from the full WenetSpeech corpus
- **TTS-appropriate content**: Primarily audiobook and news domain content (formal read speech)
- **Text normalization**: Text is normalized for TTS training
- **Used by**: CosyVoice, CosyVoice 2, Fish Speech, IndexTTS

### Accessing WenetSpeech4TTS

WenetSpeech4TTS is distributed through the CosyVoice project:

```
https://github.com/FunAudioLLM/CosyVoice
```

Refer to the CosyVoice data preparation scripts for the exact preprocessing pipeline that converts WenetSpeech raw data into the WenetSpeech4TTS subset.

---

## Voice Cloning Suitability

WenetSpeech is **excellent for large-scale Chinese TTS pretraining** but requires careful preprocessing for voice cloning:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Scale** | Excellent | 10,000+ hours for large-scale pretraining |
| **Domain Diversity** | Excellent | 6 domains provide prosodic and acoustic variety |
| **Audio Quality** | Variable | Ranges from professional (news) to poor (telephone) |
| **Sample Rate** | Acceptable (16 kHz) | Suboptimal for high-quality TTS; fine-tune on higher-rate data |
| **Transcription Quality** | Moderate | ASR-generated (not manual); contains errors |
| **Prosody Variety** | Excellent | From monotone news to emotional drama |
| **License** | Restrictive (NC) | Non-commercial only under CC BY-NC-SA 4.0 |
| **Recording Consistency** | Low | Diverse recording conditions by design |

### TTS Use Cases

1. **TTS pretraining at scale**: The standard pipeline: pretrain on WenetSpeech -> fine-tune on AISHELL-3. This is exactly what CosyVoice does.
2. **Domain-robust TTS**: Multi-domain exposure creates TTS models that generalize better to diverse conditions.
3. **Prosody modeling**: Drama and dialogue domains provide prosodic variation beyond neutral read speech.
4. **Cross-domain TTS**: Train models that can synthesize speech with different styles (formal news vs. conversational).
5. **Data augmentation**: Use WenetSpeech to increase training data volume for any Chinese TTS pipeline.

### Recommended Pipeline for Chinese Voice Cloning

```
Step 1: WenetSpeech4TTS (~10,000h, 16kHz)
          --> Pretrain base TTS model
          --> Learn broad Chinese speech/text relationships
          --> Multi-domain exposure for robustness

Step 2: AISHELL-3 (85h, 44.1kHz)
          --> Fine-tune on high-quality studio recordings
          --> Upsample audio quality to 44.1 kHz
          --> Learn 218 distinct speaker identities

Step 3 (Optional): SMIIP-NV (33h)
          --> Fine-tune on emotional speech
          --> Add non-verbal vocalization capability
          --> Improve emotional expressiveness

Result: High-quality, emotionally expressive
         Chinese voice cloning model (CosyVoice approach)
```

### Limitations for Voice Cloning

- **CC BY-NC-SA license**: Cannot be used for commercial voice cloning products. Use Emilia or AISHELL-3 for commercial applications.
- **ASR-generated transcriptions**: Transcriptions contain errors. Manual verification or filtering is recommended.
- **16 kHz audio**: Final TTS quality will be limited to 16 kHz unless fine-tuned on higher-rate data (e.g., AISHELL-3 at 44.1 kHz).
- **Variable audio quality**: Requires significant filtering to extract TTS-suitable segments.
- **No explicit speaker labels**: Speaker diarization is not provided; cannot easily select data by speaker.

---

## Comparison with Other Chinese Datasets

| Dataset | Hours | Quality | Sample Rate | License | Best For |
|---------|-------|---------|-------------|---------|----------|
| WenetSpeech | 10,000+ | Variable | 16 kHz | CC BY-NC-SA 4.0 | **TTS/ASR pretraining** |
| AISHELL-3 | 85 | Excellent | 44.1 kHz | Apache 2.0 | **TTS fine-tuning** |
| Emilia Chinese | 49,922 | Variable | Variable | Custom | **Massive-scale pretraining** |
| AISHELL-1 | 178 | Good | 16 kHz | Apache 2.0 | ASR baseline |
| SMIIP-NV | 33 | Good | - | - | Emotional TTS |

**Recommendation**: If you need scale and cannot use Emilia (due to license or complexity), WenetSpeech + AISHELL-3 is the standard Chinese TTS recipe. If you need commercial rights, replace WenetSpeech with Emilia Chinese for pretraining.

---

## Citation

If you use WenetSpeech in your research, please cite:

```bibtex
@inproceedings{zhang2022wenetspeech,
  title={WenetSpeech: A 10000+ Hours Multi-domain Mandarin Corpus for Speech Recognition},
  author={Zhang, Binbin and Lv, Hang and Guo, Pengcheng and Shao, Qijie and Yang, Chao and Xie, Lei and Xu, Xin and Bu, Hui and Chen, Xiaoyu and Zeng, Chenchen and others},
  booktitle={Proc. ICASSP},
  year={2022}
}
```

---

## License

WenetSpeech is released under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** license.

Key implications:
- **NonCommercial**: You may **NOT** use the dataset for commercial purposes
- **ShareAlike**: Derivative works must be shared under the same license
- **Attribution required**: Must give appropriate credit

This means WenetSpeech can be used for academic research, open-source projects, and non-commercial model training, but **cannot** be used to train models for commercial products or services.

For commercial Chinese TTS training, consider:
- [AISHELL-3](../aishell/README.md) (Apache 2.0 -- commercial allowed)
- [Emilia](../emilia/README.md) (custom license -- check terms)
- [Common Voice](../common-voice/README.md) (CC0 -- no restrictions)

Full license text: https://creativecommons.org/licenses/by-nc-sa/4.0/

---

## Related Resources

- [WeNet Project](https://wenet-e2e.github.io/) -- End-to-end speech recognition toolkit
- [WenetSpeech Official Page](https://wenet-e2e.github.io/WenetSpeech/) -- Download links and documentation
- [WenetSpeech GitHub](https://github.com/wenet-e2e/WenetSpeech) -- Notes and tools
- [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) -- Model trained on WenetSpeech4TTS + AISHELL-3
- [CosyVoice 2](https://github.com/FunAudioLLM/CosyVoice) -- Updated version with SMIIP-NV emotional data
- [AISHELL-3](../aishell/README.md) -- High-quality Chinese TTS fine-tuning data
- [Emilia](../emilia/README.md) -- 49,922h Chinese for large-scale pretraining (alternative to WenetSpeech)
- [WenetSpeech-Yue](../wenetspeech-yue/README.md) -- 21,800h Cantonese counterpart

---

*Last updated: 2025*
