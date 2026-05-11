# AISHELL Series

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | AISHELL Speech Datasets |
| **Publisher** | Beijing AISHELL Technology Co., Ltd / Hillhouse AISHELL |
| **Years** | 2018-present |
| **Total Duration** | 1,416+ hours (across all datasets) |
| **Languages** | Chinese Mandarin (AISHELL-1/2/3/4); English + Chinese (AISHELL-NV) |
| **License** | Apache 2.0 (AISHELL-1/2/3/4); See individual dataset for SMIIP-NV |
| **OpenSLR IDs** | SLR33 (AISHELL-1), SLR93 (AISHELL-3) |
| **Website** | https://www.aishelltech.com/ |
| **Download** | OpenSLR (SLR33, SLR93) or direct from AISHELL |

---

## Description

The **AISHELL series** is a family of Chinese speech datasets spanning ASR, TTS, multi-speaker, and multi-channel scenarios. The datasets are widely used in the Chinese speech processing community and serve as the primary TTS training data for many Chinese voice cloning models. Each subset targets a different research problem.

### Datasets Overview

| Dataset | Duration | Speakers | Sample Rate | Focus | OpenSLR | Year |
|---------|----------|----------|-------------|-------|---------|------|
| **AISHELL-1** | 178 hours | 400 | 16 kHz | ASR (baseline) | SLR33 | 2018 |
| **AISHELL-2** | 1,000 hours | 1,991 | 16 kHz | ASR (large-scale) | - | 2019 |
| **AISHELL-3** | 85 hours | 218 | 44.1 kHz | **TTS (voice cloning)** | SLR93 | 2020 |
| **AISHELL-4** | 120 hours | - | 16 kHz | Multi-channel ASR | - | 2021 |
| SMIIP-NV | 33 hours | - | - | Emotional + NV speech | - | 2025 |

---

## AISHELL-1: Speech Recognition Baseline

### Overview
AISHELL-1 is a 178-hour Mandarin Chinese speech corpus designed for ASR research. It is the most widely used Chinese ASR benchmark dataset.

| Property | Value |
|----------|-------|
| **Duration** | 178 hours |
| **Speakers** | 400 (from different accent regions in China) |
| **Utterances** | 141,600+ |
| **Sample Rate** | 16,000 Hz |
| **Audio Format** | 16-bit WAV (mono) |
| **Recording Environment** | Quiet indoor environment |
| **Recording Equipment** | High-fidelity microphone, iOS/Android devices |
| **Topics** | Smart home, autonomous driving, news, industrial production |
| **Accent Regions** | Northern China (majority), Southern China, Cantonese-accented Mandarin |
| **OpenSLR** | SLR33 |

### Download

```bash
# OpenSLR SLR33
wget https://www.openslr.org/resources/33/data_aishell.tgz           # ~15 GB
wget https://www.openslr.org/resources/33/resource_aishell.tgz        # ~1 GB (lexicon, transcripts)
```

### Dataset Structure

```
data_aishell/
├── wav/
│   ├── train/
│   │   ├── S0002/                   # Speaker ID
│   │   │   ├── BAC009S0002W0122.wav
│   │   │   ├── BAC009S0002W0123.wav
│   │   │   └── ...
│   │   └── ...
│   ├── dev/
│   └── test/
└── transcript/
    └── aishell_transcript_v0.8.txt  # All transcriptions
```

### Voice Cloning Suitability

AISHELL-1 is primarily an ASR dataset. For TTS, prefer AISHELL-3. However, it can be used for TTS pretraining due to its scale and speaker diversity.

---

## AISHELL-2: Large-Scale Speech Recognition

### Overview
AISHELL-2 is a significantly larger ASR dataset with 1,000 hours of Mandarin speech from 1,991 speakers. It is designed for large-scale ASR model training.

| Property | Value |
|----------|-------|
| **Duration** | 1,000 hours |
| **Speakers** | 1,991 |
| **Utterances** | ~1,000,000 |
| **Sample Rate** | 16,000 Hz |
| **Channel** | Mono |
| **Domain** | 12 domains including smart home, news, sports, entertainment, navigation, etc. |
| **License** | Apache 2.0 |

### Download

AISHELL-2 is not freely available on OpenSLR. It is distributed directly by AISHELL. Contact AISHELL for access.

### Voice Cloning Suitability

Similar to AISHELL-1: ASR-focused, 16 kHz. Can supplement Chinese TTS pretraining at scale but AISHELL-3 is strongly preferred for TTS-specific training.

---

## AISHELL-3: Multi-Speaker TTS (Best for Chinese Voice Cloning)

### Overview
**AISHELL-3 is the best open-source Chinese TTS dataset available.** It was specifically designed for multi-speaker text-to-speech synthesis and voice cloning. With 85 hours of high-quality 44.1 kHz audio from 218 native Mandarin speakers, it is the go-to dataset for training Chinese voice cloning models.

| Property | Value |
|----------|-------|
| **Duration** | ~85 hours |
| **Speakers** | 218 (65 female, 153 male) |
| **Utterances** | 88,035 |
| **Sample Rate** | 44,100 Hz |
| **Audio Format** | 16-bit WAV (mono) |
| **Recording Environment** | Professional recording studio (anechoic chamber) |
| **Recording Equipment** | High-fidelity microphone (44.1 kHz / 16-bit) |
| **Text Coverage** | Mandarin Chinese characters with diverse phonetic coverage |
| **Prosody** | Default read speech with neutral prosody |
| **Age Range** | Various, from young adults to seniors |
| **Accents** | Native Mandarin speakers from various regions of China |
| **OpenSLR** | SLR93 |

### Download

```bash
# OpenSLR SLR93
wget https://www.openslr.org/resources/93/data_aishell3.tgz           # Training data (~20 GB)
wget https://www.openslr.org/resources/93/resource_aishell3.tgz       # Metadata & resources
```

### Dataset Structure

```
data_aishell3/
├── train/
│   └── wav/
│       ├── SSB0005/                  # Speaker ID
│       │   ├── SSB00050001.wav       # Utterance
│       │   ├── SSB00050001.txt       # Transcription
│       │   ├── SSB00050002.wav
│       │   ├── SSB00050002.txt
│       │   └── ...
│       └── ...                       # 218 speakers total
├── test/
├── content.txt                       # Master transcript
├── label_train-set.txt               # Train/test split
└── lexicon.txt                       # Pronunciation lexicon
```

Each speaker has approximately:
- **~420 utterances** on average
- **~23 minutes** of audio per speaker
- Files named as `SSB{SpeakerID}{UtteranceID}.wav`

### Speaker Statistics

| Gender | Count | Avg. Utterances | Avg. Duration |
|--------|-------|-----------------|---------------|
| Female | 65 | ~420 | ~23 min |
| Male | 153 | ~420 | ~23 min |
| **Total** | **218** | **~420** | **~23 min** |

### Voice Cloning Suitability

AISHELL-3 is **excellent for Chinese voice cloning and TTS training**:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Audio Quality** | Excellent | Professional studio recording; clean and consistent |
| **Speaker Diversity** | Good | 218 speakers of varying ages and genders |
| **Sample Rate** | Excellent (44.1 kHz) | High-fidelity; suitable for production TTS |
| **Recording Consistency** | Excellent | Controlled studio environment |
| **Transcription Quality** | Excellent | Professionally transcribed and verified |
| **License** | Excellent (Apache 2.0) | Permissive for commercial use |
| **Per-Speaker Data** | Limited (~23 min) | Good for multi-speaker models; insufficient for single-speaker from scratch |
| **Prosody Variety** | Moderate | Neutral read speech; limited emotional variation |

### Recommended Use Cases

1. **Primary TTS training data** for Chinese voice cloning (e.g., CosyVoice, GPT-SoVITS, Fish Speech, IndexTTS, Spark-TTS)
2. **Multi-speaker TTS** -- Train a single model on all 218 speakers for diverse Chinese voice synthesis
3. **Fine-tuning Chinese voice clones** -- Fine-tune pretrained models to specific speakers
4. **High-fidelity vocoder training** -- 44.1 kHz audio for training HiFi-GAN, BigVGAN, or other neural vocoders
5. **Speaker encoder evaluation** -- 218 speakers for evaluating Chinese speaker embeddings
6. **Combine with WenetSpeech4TTS** -- Use AISHELL-3 for high-quality fine-tuning after large-scale WenetSpeech pretraining

### Best Practices for Chinese Voice Cloning

```
Step 1: Pretrain on WenetSpeech/WenetSpeech4TTS (~10,000h, 16kHz)
          --> Learn broad Chinese speech/text relationships

Step 2: Fine-tune on AISHELL-3 (85h, 44.1kHz)
          --> Adapt to high-quality, studio-recorded audio
          --> Learn 218 distinct speaker voices

Step 3 (Optional): Fine-tune on SMIIP-NV (33h, emotional)
          --> Add emotional expressiveness and non-verbal vocalizations

Result: High-quality Chinese voice cloning model
         with diverse voice palette and emotional range
```

### Limitations

- **Small per-speaker data**: ~23 minutes per speaker; cannot train a single-speaker TTS model on just one speaker
- **Neutral read speech only**: No emotional, conversational, or spontaneous speech
- **Mandarin only**: No dialect or regional language coverage
- **Studio recording bias**: Clean audio without natural environmental variation

---

## AISHELL-4: Multi-Channel Speech Recognition

### Overview
AISHELL-4 is a 120-hour multi-channel Mandarin Chinese speech dataset designed for meeting transcription and multi-speaker ASR.

| Property | Value |
|----------|-------|
| **Duration** | 120 hours |
| **Sessions** | 211 meetings |
| **Speakers** | ~400+ |
| **Channels** | 8-channel microphone array |
| **Sample Rate** | 16,000 Hz |
| **Domain** | Meeting conversations |
| **Focus** | Multi-channel ASR, speaker diarization |
| **License** | Apache 2.0 |

### Voice Cloning Suitability

AISHELL-4 is primarily for meeting ASR research and is not recommended for TTS/voice cloning due to:
- Conversational overlapping speech (not suitable for TTS)
- 16 kHz sample rate
- Multi-channel array recordings
- High speaker overlap and crosstalk

---

## Dataset Comparison (Chinese TTS)

| Dataset | Hours | Speakers | Sample Rate | Best For | License |
|---------|-------|----------|-------------|----------|---------|
| **AISHELL-3** | 85 | 218 | 44.1 kHz | **Primary Chinese TTS** | Apache 2.0 |
| WenetSpeech | 10,000+ | - | 16 kHz | Chinese TTS pretraining | CC BY-NC-SA 4.0 |
| Emilia Chinese | 49,922 | 25,000+ | Variable | Large-scale Chinese speech | Custom |
| SMIIP-NV | 33 | - | - | Emotional Chinese speech | - |

---

## Citation

If you use AISHELL datasets in your research, please cite the corresponding papers:

**AISHELL-1:**
```bibtex
@inproceedings{bu2017aishell1,
  title={AISHELL-1: An open-source Mandarin speech corpus and a speech recognition baseline},
  author={Bu, Hui and Du, Jiayu and Na, Xingyu and Wu, Bengu and Zheng, Hao},
  booktitle={2017 20th Conference of the Oriental Chapter of the International Coordinating Committee on Speech Databases and Speech I/O Systems and Assessment (O-COCOSDA)},
  year={2017},
  organization={IEEE}
}
```

**AISHELL-3:**
```bibtex
@inproceedings{shi2021aishell3,
  title={AISHELL-3: A Multi-Speaker Mandarin TTS Corpus},
  author={Shi, Yao and Bu, Hui and Xu, Xin and Zhang, Shaoji and Li, Ming},
  booktitle={Proc. INTERSPEECH},
  year={2021}
}
```

---

## License

AISHELL-1, AISHELL-2, AISHELL-3, and AISHELL-4 are released under the **Apache License 2.0**, which permits commercial use with proper attribution and includes patent grant provisions.

- **Commercial use**: Allowed (with Apache 2.0 notice)
- **Modification**: Allowed
- **Redistribution**: Allowed (with Apache 2.0 notice)
- **Patent grant**: Included
- **Attribution required**: Yes (Apache 2.0 notice must be included)

Full license text: https://www.apache.org/licenses/LICENSE-2.0

SMIIP-NV has its own license. See the [SMIIP-NV README](../smiip-nv/README.md) for details.

---

## Related Resources

- [OpenSLR SLR33](https://www.openslr.org/33/) -- AISHELL-1 download
- [OpenSLR SLR93](https://www.openslr.org/93/) -- AISHELL-3 download
- [AISHELL Official Website](https://www.aishelltech.com/) -- Commercial datasets and services
- [SMIIP-NV](../smiip-nv/README.md) -- Emotional speech + non-verbal vocalizations
- [WenetSpeech](../wenetspeech/README.md) -- Large-scale Chinese pretraining data
- [Emilia](../emilia/README.md) -- Massive multilingual dataset including Chinese
- [CosyVoice](https://github.com/FunAudioLLM/CosyVoice) -- Chinese voice cloning model trained on AISHELL-3 + WenetSpeech

---

*Last updated: 2025*
