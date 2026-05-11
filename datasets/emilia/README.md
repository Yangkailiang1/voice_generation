# Emilia

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | Emilia: A Large-Scale and Diverse Multilingual Speech Generation Dataset |
| **Publisher** | Amphion Team (The Chinese University of Hong Kong, Shenzhen / Shanghai AI Lab / etc.) |
| **Year** | 2024 |
| **Total Duration** | ~101,000 hours |
| **Languages** | 6: Chinese (49,922h), English (46,828h), Japanese (2,610h), Korean (1,183h), French (832h), German (384h) |
| **Number of Speakers** | 30,000+ estimated |
| **Sample Rate** | Variable (source-dependent; typically 16-48 kHz) |
| **Audio Format** | WAV (varies by source) |
| **Preprocessing Pipeline** | Emilia-Pipe |
| **License** | Custom (see License section) |
| **HuggingFace** | https://huggingface.co/Amphion/Emilia |
| **GitHub** | https://github.com/open-mmlab/Amphion |
| **Paper** | [Emilia: A Large-Scale and Diverse Multilingual Speech Generation Dataset](https://arxiv.org/abs/2407.05355) |

---

## Description

**Emilia** is the **largest open-source speech generation dataset in the world**, created by the Amphion team. With approximately **101,000 hours** of audio across 6 languages, it represents an unprecedented resource for training large-scale multilingual speech generation and voice cloning models. Emilia is particularly notable for containing roughly equal amounts of Chinese (~49,922 hours) and English (~46,828 hours) data, plus substantial amounts of Japanese, Korean, French, and German.

The dataset was specifically designed for **speech generation** (TTS, voice cloning) rather than ASR, addressing the scale limitation that has historically constrained TTS model development. It is accompanied by **Emilia-Pipe**, a comprehensive preprocessing pipeline for cleaning, filtering, and preparing the data for model training.

### Key Characteristics

- **Largest speech generation dataset**: 101,000 hours surpasses all previous speech generation corpora
- **Chinese-English balance**: Nearly equal volumes of Chinese and English data, enabling bilingual model training
- **6 languages**: Chinese, English, Japanese, Korean, French, German
- **Speech generation focus**: Designed for TTS, voice cloning, and speech synthesis (not ASR)
- **Emilia-Pipe pipeline**: Standardized preprocessing for quality filtering, text normalization, and format standardization
- **Used by F5-TTS, Fish Speech, and others**: Powers several state-of-the-art multilingual voice cloning models
- **YouTube-derived**: Audio sourced from publicly available internet content (YouTube, podcasts, etc.)

---

## Language Breakdown

| Language | Hours | Percentage | Speakers (est.) |
|----------|-------|------------|-----------------|
| **Chinese (ZH)** | 49,922 | 49.4% | ~25,000+ |
| **English (EN)** | 46,828 | 46.4% | ~30,000+ |
| Japanese (JA) | 2,610 | 2.6% | ~1,500+ |
| Korean (KO) | 1,183 | 1.2% | ~800+ |
| French (FR) | 832 | 0.8% | ~500+ |
| German (DE) | 384 | 0.4% | ~300+ |
| **Total** | **~101,000** | **100%** | **~58,000+** |

The dataset is heavily concentrated in Chinese and English (together accounting for ~96%), with meaningful but smaller amounts of data for the other four languages.

---

## Download Links

### HuggingFace (Primary)

```
https://huggingface.co/Amphion/Emilia
```

The dataset is available on HuggingFace under the `Amphion/Emilia` organization. Given the massive size (~101,000 hours), downloads are organized by language:

```python
from datasets import load_dataset

# Download Chinese subset
dataset_zh = load_dataset("Amphion/Emilia", "zh", split="train")

# Download English subset
dataset_en = load_dataset("Amphion/Emilia", "en", split="train")

# Download other languages
dataset_ja = load_dataset("Amphion/Emilia", "ja", split="train")
dataset_ko = load_dataset("Amphion/Emilia", "ko", split="train")
dataset_fr = load_dataset("Amphion/Emilia", "fr", split="train")
dataset_de = load_dataset("Amphion/Emilia", "de", split="train")
```

### Emilia-Pipe Preprocessing

The Amphion team provides **Emilia-Pipe**, a preprocessing toolkit for cleaning and formatting the Emilia dataset for TTS training:

```
https://github.com/open-mmlab/Amphion/tree/main/preprocessors/Emilia
```

Emilia-Pipe provides:
- Audio quality filtering (SNR, duration, clipping detection)
- Text normalization and language identification
- Speaker diarization
- Standardized format conversion
- Train/validation split generation

---

## Dataset Structure

```
Emilia/
├── ZH/
│   ├── {language}/{video_id}/
│   │   ├── {speaker_id}_{segment_id}.wav
│   │   ├── {speaker_id}_{segment_id}.txt
│   │   └── metadata.json
│   └── ...
├── EN/
│   └── ...
├── JA/
├── KO/
├── FR/
├── DE/
├── dataset_infos.json
└── README.md
```

After running through Emilia-Pipe, the data is organized into a standardized format suitable for direct consumption by TTS training frameworks:

```
Emilia-Processed/
├── ZH/
│   ├── wavs/
│   │   ├── utt_000001.wav
│   │   ├── utt_000002.wav
│   │   └── ...
│   ├── metadata.csv               # file_name | text | speaker_id | language | duration
│   └── speakers.csv                # speaker_id | gender | language
├── EN/
└── ...
```

---

## Emilia-Pipe: Preprocessing Pipeline

Emilia-Pipe is a critical component of the Emilia ecosystem. It handles:

### Quality Filtering
- **SNR estimation**: Filter low-SNR (noisy) segments
- **DNSMOS scoring**: Perceptual quality estimation
- **Duration filtering**: Remove too-short or too-long segments
- **Clipping detection**: Remove distorted audio
- **Language identification**: Verify language labels

### Text Processing
- **Text normalization**: Standardize numbers, abbreviations, and special characters
- **Language-specific normalization**: Language-aware text cleaning (Chinese characters, Japanese kana, etc.)
- **Punctuation handling**: Normalize or remove punctuation as needed for the target model

### Speaker Processing
- **Speaker diarization**: Identify and label speaker segments
- **Speaker consistency**: Ensure consistent speaker labeling across segments
- **Gender estimation**: Optional gender annotation

### Output
- **Standardized format**: WAV audio + metadata CSV files
- **Configurable**: All filtering thresholds are configurable
- **Parallel processing**: Designed for large-scale processing

---

## Voice Cloning Suitability

Emilia is **excellent for large-scale multilingual pretraining** but benefits from fine-tuning on higher-quality data:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Scale** | Unmatched | 101,000 hours; largest speech generation dataset |
| **Language Coverage** | Very Good | 6 languages with Chinese-English bilingual balance |
| **Audio Quality** | Variable | Internet-sourced; quality varies; Emilia-Pipe filtering essential |
| **Speaker Diversity** | Excellent | 58,000+ speakers across languages |
| **Domain Diversity** | Very Good | YouTube content: monologue, dialogue, educational, entertainment |
| **Prosody Variety** | Very Good | Natural speaking styles from internet content |
| **Sample Rate** | Variable | Depends on source; may need resampling |
| **Transcription Quality** | Variable | ASR-generated; quality depends on source language |
| **License** | Custom | Verify terms for your use case |

### TTS Use Cases

1. **Massive-scale TTS pretraining**: The standard approach used by F5-TTS and Fish Speech
2. **Bilingual Chinese-English TTS**: Equal volumes of both languages for balanced bilingual models
3. **Multilingual voice cloning**: 6-language coverage for multilingual cloning (CN+EN+JA+KO+FR+DE)
4. **Zero-shot TTS at scale**: 58,000+ speakers for learning robust speaker representations
5. **Speech foundation model pretraining**: Self-supervised learning on 101,000 hours

### Models Trained on Emilia

| Model | How Emilia Was Used |
|-------|---------------------|
| **F5-TTS** | Primary English + multilingual pretraining data |
| **Fish Speech** | Primary Chinese + multilingual pretraining data |
| **Amphion** (reference) | Primary training corpus for the Amphion TTS toolkit |

### Recommended Pipeline Using Emilia

```
Step 1: Download Emilia (all 6 languages, ~101,000h)
          --> HuggingFace: Amphion/Emilia

Step 2: Run Emilia-Pipe preprocessing
          --> Quality filtering (SNR, DNSMOS, duration)
          --> Text normalization per language
          --> Speaker diarization

Step 3: Pretrain multilingual TTS model
          --> Use all 6 languages with language tags
          --> ~101,000h of diverse speech data

Step 4: Fine-tune per language
          --> English: LibriTTS-R (585h) + VCTK (44h) for quality
          --> Chinese: AISHELL-3 (85h) for studio quality
          --> Japanese/Korean: CSS10 or other per-language datasets

Result: High-quality multilingual voice cloning model
         with broad language and speaker coverage
```

### Emilia vs. Other Large-Scale Datasets

| Dataset | Hours | Languages | License | Speech Gen Focus | Best For |
|---------|-------|-----------|---------|------------------|----------|
| **Emilia** | 101,000 | 6 (CN+EN+JA+KO+FR+DE) | Custom | Yes | **Multilingual TTS pretraining** |
| MLS | 50,500 | 8 (European) | CC BY 4.0 | No (ASR) | ASR pretraining |
| WenetSpeech | 10,000 | 1 (Mandarin) | CC BY-NC-SA | No (ASR) | Mandarin ASR/TTS |
| Common Voice | 38,932 | 289 | CC0 | No (ASR) | Low-resource languages |
| GigaSpeech 2 | 30,000 | 1 (English) | Varies | No (ASR) | English ASR |

### Limitations for Voice Cloning

- **Variable quality**: Despite Emilia-Pipe filtering, internet-sourced audio cannot match studio recordings (AISHELL-3, VCTK)
- **ASR transcriptions**: Transcription quality varies by language and source; may contain errors
- **No Chinese dialects**: Chinese data is Mandarin; no Cantonese, Shanghainese, etc. (use WenetSpeech-Yue for Cantonese)
- **Custom license**: Terms need careful review before commercial use
- **Huge storage requirement**: 101,000 hours is extremely large; full download requires terabyte-scale storage
- **YouTube content bias**: Conversational and entertainment-oriented; less formal read speech
- **Preprocessing overhead**: Emilia-Pipe is necessary for quality filtering; adds significant compute time

---

## Comparison: Emilia vs. WenetSpeech for Chinese TTS

| Aspect | Emilia Chinese | WenetSpeech |
|--------|---------------|-------------|
| Duration | 49,922 hours | 10,000+ hours |
| Speech Gen Focus | Yes | No (ASR) |
| Quality Filtering | Emilia-Pipe | Manual filtering needed |
| License | Custom | CC BY-NC-SA 4.0 |
| Processing Pipeline | Built-in (Emilia-Pipe) | Community tools |
| Language Diversity | 6 languages | Mandarin only |
| Community Adoption | Growing (F5-TTS, Fish Speech) | Established (CosyVoice, many ASR models) |

If you need Chinese + multilingual and plan to use F5-TTS or Fish Speech: **Emilia**. If you need established Chinese ASR pretraining: **WenetSpeech**.

---

## Citation

If you use Emilia in your research, please cite:

```bibtex
@article{he2024emilia,
  title={Emilia: A Large-Scale and Diverse Multilingual Speech Generation Dataset},
  author={He, Haorui and Shang, Zengqiang and Wang, Chaoren and Li, Xuyuan and others},
  journal={arXiv preprint arXiv:2407.05355},
  year={2024}
}
```

Also cite the Amphion toolkit:

```bibtex
@article{zhang2023amphion,
  title={Amphion: An Open-Source Audio, Music and Speech Generation Toolkit},
  author={Zhang, Xueyao and Xue, Liumeng and Gu, Yicheng and Wang, Yuancheng and others},
  journal={arXiv preprint arXiv:2312.09911},
  year={2023}
}
```

---

## License

Emilia is released under a **custom license**. Users must check the specific terms on the HuggingFace page:

```
https://huggingface.co/Amphion/Emilia
```

Key considerations:
- The license may restrict certain types of commercial use
- The underlying YouTube content may have its own terms
- Always verify the current license terms before use in production or commercial applications

For fully open/commercial-friendly alternatives:
- English: [LibriTTS-R](../libritts-r/README.md) (CC BY 4.0) + [VCTK](../vctk/README.md) (CC BY 4.0)
- Chinese: [AISHELL-3](../aishell/README.md) (Apache 2.0)
- Multilingual: [Common Voice](../common-voice/README.md) (CC0)

---

## Related Resources

- [Emilia on HuggingFace](https://huggingface.co/Amphion/Emilia) -- Primary download
- [Amphion GitHub](https://github.com/open-mmlab/Amphion) -- TTS toolkit and Emilia-Pipe preprocessing
- [Amphion Team](https://github.com/open-mmlab) -- OpenMMLab speech team
- [F5-TTS](https://github.com/SWivid/F5-TTS) -- TTS model trained on Emilia + LibriTTS-R + VCTK
- [Fish Speech](https://github.com/fishaudio/fish-speech) -- TTS model trained on Emilia + other Chinese data
- [AISHELL-3](../aishell/README.md) -- High-quality Chinese fine-tuning data
- [LibriTTS-R](../libritts-r/README.md) -- High-quality English fine-tuning data
- [WenetSpeech](../wenetspeech/README.md) -- Alternative Chinese pretraining data (10,000+ hours)
- [WenetSpeech-Yue](../wenetspeech-yue/README.md) -- 21,800h Cantonese (use for Cantonese; Emilia is Mandarin only)

---

*Last updated: 2025*
