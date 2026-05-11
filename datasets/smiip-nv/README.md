# SMIIP-NV

## Basic Information

| Property | Value |
|----------|-------|
| **Full Name** | SMIIP-NV: A Mandarin Chinese Emotional Speech Corpus with Non-Verbal Vocalizations |
| **Publisher** | AISHELL / Tsinghua University / Co-authors |
| **Year** | 2025 |
| **Total Duration** | ~33 hours |
| **Language** | Chinese Mandarin |
| **Focus** | Emotional speech with non-verbal vocalizations (laughs, cries, coughs, sighs, etc.) |
| **Publication Venue** | ACM MM 2025 (ACM International Conference on Multimedia) |
| **Sample Rate** | Variable (check dataset release) |
| **Audio Format** | WAV (mono) |
| **License** | See dataset release for details |
| **Primary Use Case** | Training emotional expressiveness in Chinese TTS/voice cloning models |
| **Notable Adopters** | CosyVoice 2 (used for emotional fine-tuning) |

---

## Description

**SMIIP-NV** (Speech with Multi-dimensional Information and Interaction Patterns -- Non-verbal Vocalizations) is a specialized Chinese Mandarin speech dataset focused on **emotional speech** and **non-verbal vocalizations (NVs)**. Released in 2025 through an AISHELL collaboration, it is designed to address a critical gap in TTS and voice cloning: the ability to produce emotionally expressive speech with natural non-verbal sounds.

Traditional TTS datasets (LibriTTS, AISHELL-3, VCTK) consist almost entirely of neutral read speech. While these produce clean, intelligible synthetic speech, the output lacks the emotional range and paralinguistic vocalizations (laughs, sighs, cries, coughs) that make human speech sound natural and expressive. SMIIP-NV provides data that explicitly includes these non-verbal elements, enabling TTS models to learn when and how to generate them.

### Key Characteristics

- **Emotional speech categories**: Multiple emotion types (happy, sad, angry, surprised, neutral, etc.)
- **Non-verbal vocalizations**: Includes laughs, cries, coughs, sighs, gasps, throat clearing, and other paralinguistic sounds
- **Chinese Mandarin**: Focused on Mandarin emotional expression patterns
- **TTS-oriented**: Designed specifically for training emotional TTS and voice cloning models
- **2025 ACM MM publication**: Peer-reviewed academic work
- **Used in CosyVoice 2**: Integrated into the emotional expressiveness training of Alibaba's CosyVoice 2 model

---

## Dataset Contents

### Emotional Categories

SMIIP-NV covers a range of emotional expressions with explicit labels:

| Category | Description | Voice Cloning Value |
|----------|-------------|---------------------|
| **Neutral** | Emotionally neutral speech | Baseline prosody |
| **Happy** | Joyful, excited speech | Expressing happiness, enthusiasm |
| **Sad** | Melancholic, subdued speech | Expressing sympathy, sadness |
| **Angry** | Forceful, agitated speech | Expressing frustration, urgency |
| **Surprised** | Startled, amazed speech | Expressing surprise, wonder |
| **Fearful** | Anxious, tense speech | Expressing concern, worry |
| **Disgusted** | Aversive, dismissive speech | Expressing distaste, rejection |

### Non-Verbal Vocalizations (NV)

The dataset's distinguishing feature is its inclusion of non-verbal vocalizations:

| NV Type | Description | Examples |
|---------|-------------|----------|
| **Laughs** | Spontaneous and scripted laughter | Chuckles, giggles, belly laughs |
| **Cries** | Crying and sobbing vocalizations | Weeping, sobbing, whimpering |
| **Coughs** | Various cough types | Dry coughs, wet coughs, throat clearing |
| **Sighs** | Audible exhalations expressing emotion | Resignation sighs, relief sighs |
| **Gasps** | Quick inhalations | Surprise gasps, pain gasps |
| **Throat clearing** | Pre-speech vocal preparation | "Ahem" sounds |
| **Breath sounds** | Audible breathing patterns | Heavy breathing, panting |

### Why Non-Verbal Vocalizations Matter for Voice Cloning

In natural human speech, non-verbal vocalizations serve critical communicative functions:

1. **Emotional authenticity**: A laugh or sigh conveys emotion more powerfully than words alone
2. **Conversational naturalness**: Natural conversation includes pauses, breaths, laughs, and filler sounds
3. **Listener engagement**: Speech with appropriate emotional expression and NVs is more engaging
4. **Character consistency**: In voice cloning, the cloned voice should replicate not just timbre but also vocal mannerisms

SMIIP-NV provides paired data where text transcriptions are annotated with both:
- The verbal content (what the speaker says)
- The non-verbal events (laughs, coughs, sighs, etc.) with their temporal locations

This enables TTS models to learn:
- **When** to insert non-verbal vocalizations in generated speech
- **How** to generate natural-sounding NVs that match the speaker's identity
- **Emotional context** that triggers appropriate NVs

---

## Download

SMIIP-NV is an AISHELL-affiliated release. Download details are available through:

- **AISHELL Platform**: Contact AISHELL for access
- **Academic release**: Available for research purposes; check the ACM MM 2025 paper for access instructions
- **CosyVoice 2**: The data preprocessing pipeline in CosyVoice 2 provides instructions for obtaining and preparing SMIIP-NV

---

## Voice Cloning Suitability

SMIIP-NV is uniquely valuable for **emotional voice cloning** but is used as a supplementary dataset, not a primary training corpus:

| Aspect | Suitability | Notes |
|--------|-------------|-------|
| **Emotional Range** | Excellent | Explicit emotional labeling; the primary value of this dataset |
| **NV Coverage** | Unique | Only major dataset with systematic non-verbal vocalization annotation |
| **Duration** | Small (33h) | Supplementary only; not sufficient for primary model training |
| **Language** | Specific (Mandarin) | Designed for Chinese emotional voice cloning |
| **Quality** | Good | Controlled recording conditions |
| **Dataset Type** | Fine-tuning | Used for emotional specialization after primary TTS training |

### Recommended Use Cases

1. **Emotional voice cloning fine-tuning**: The primary use case; fine-tune a pretrained TTS model on SMIIP-NV to add emotional expressiveness
2. **Non-verbal vocalization generation**: Train models to generate natural laughs, coughs, and sighs in synthetic speech
3. **Emotion classification**: Use the labeled emotional categories for training emotion recognition models
4. **Emotional prosody transfer**: Learn to transfer emotional style while preserving speaker identity
5. **Emotional data augmentation**: Supplement neutral TTS training data with emotional examples

### CosyVoice 2 Training Pipeline (Including SMIIP-NV)

```
Step 1: WenetSpeech4TTS (~10,000h, 16kHz)
          --> Large-scale Chinese speech pretraining
          --> Learn general Chinese speech/text relationships

Step 2: AISHELL-3 (85h, 44.1kHz)
          --> Multi-speaker TTS fine-tuning
          --> Learn 218 speaker identities at high quality
          --> Produce clean, neutral prosody

Step 3: SMIIP-NV (33h)
          --> Emotional expressiveness fine-tuning
          --> Learn emotional prosody patterns
          --> Learn non-verbal vocalization generation
          --> Add laugh, cry, cough capabilities

Result: CosyVoice 2 -- High-quality Chinese voice cloning
         with emotional expressiveness and NV generation
```

### Limitations

- **Small size (33h)**: Not intended as primary training data; designed for fine-tuning only
- **Chinese Mandarin only**: Emotional expression and NV patterns are language-specific; cross-lingual transfer is an open research question
- **Controlled recording**: The emotional expressions are acted/performed, not spontaneous. Natural emotional speech may differ.
- **New dataset (2025)**: Community tooling, best practices, and integration patterns are still evolving
- **Limited speaker diversity**: Designed for emotional coverage, not speaker diversity
- **No single-speaker large corpora**: Cannot train a single emotional voice from scratch

---

## Comparison with Other Emotional Speech Datasets

| Dataset | Language | Duration | Emotion Categories | NV Support |
|---------|----------|----------|-------------------|------------|
| **SMIIP-NV** | Chinese | 33h | Multiple (6+) | **Yes -- systematic** |
| ESD (Emotional Speech Database) | Chinese, English | ~29h | 5 (neutral, happy, angry, sad, surprise) | No |
| IEMOCAP | English | ~12h | 9+ | Some (laughs, breaths) |
| CREMA-D | English | ~7h | 6 | No |
| RAVDESS | English | ~24h (speech) | 8 | No |
| MSP-Podcast | English | ~100h | 8+ | Some (natural) |

SMIIP-NV is unique among emotional speech datasets for its **systematic annotation of non-verbal vocalizations** within a TTS-oriented framework and its **Chinese language focus**.

---

## Integration with Voice Cloning Models

### CosyVoice 2 Integration

SMIIP-NV was used in training CosyVoice 2 to achieve emotional expressiveness and NV generation. The training approach:

1. **Data preprocessing**: NV annotations are aligned with speech segments
2. **Token-based approach**: NVs are treated as special tokens in the text-to-speech pipeline (e.g., `[laugh]`, `[cough]`, `[cry]`)
3. **Emotion conditioning**: Emotion labels are used as conditioning inputs to control the emotional tone of generated speech
4. **Fine-tuning**: The base CosyVoice model (trained on WenetSpeech4TTS + AISHELL-3) is fine-tuned on SMIIP-NV for a small number of steps

### Future Directions

SMIIP-NV enables research directions including:
- **Emotion-controllable voice cloning**: Cloned voices that can express a range of emotions
- **Non-verbal vocalization synthesis**: Generating natural laughs, sighs, and other NVs that match the speaker's voice
- **Conversational TTS**: Voice cloning for conversational agents that can laugh, sigh, and express emotions naturally
- **Emotional style transfer**: Transferring emotional expressiveness from a reference speaker to the cloned voice
- **Paralinguistic speech synthesis**: Generating speech with natural paralinguistic features beyond just verbal content

---

## Citation

If you use SMIIP-NV in your research, please cite the ACM MM 2025 paper:

```bibtex
@inproceedings{smipnv2025,
  title={SMIIP-NV: A Mandarin Chinese Emotional Speech Corpus with Non-Verbal Vocalizations for Expressive Speech Synthesis},
  author={SMIIP-NV Authors},
  booktitle={Proceedings of the 33rd ACM International Conference on Multimedia (ACM MM)},
  year={2025}
}
```

Also cite CosyVoice 2 if you use its SMIIP-NV integration pipeline:

```bibtex
@article{cosyvoice2,
  title={CosyVoice 2: Enhanced Emotional Speech Synthesis with Non-Verbal Vocalizations},
  author={Alibaba / FunAudioLLM Team},
  journal={arXiv preprint},
  year={2025}
}
```

---

## License

The license for SMIIP-NV is determined by the dataset release terms established by AISHELL and the publication authors. Check the official release for specific license details.

For commercial applications, verify the license terms with AISHELL. For academic research, the dataset is typically available through research collaboration or direct request.

---

## Related Resources

- [AISHELL](../aishell/README.md) -- Primary Chinese TTS dataset (AISHELL-3) used for base model training
- [CosyVoice 2](https://github.com/FunAudioLLM/CosyVoice) -- Voice cloning model that integrates SMIIP-NV for emotional expressiveness
- [WenetSpeech](../wenetspeech/README.md) -- Large-scale Chinese pretraining data (used by CosyVoice)
- [WenetSpeech4TTS](../wenetspeech/README.md#wenetspeech4tts) -- TTS-specific Mandarin subset
- [Emilia](../emilia/README.md) -- Large-scale multilingual speech generation dataset
- [ESD (Emotional Speech Database)](https://github.com/HLTSingapore/Emotional-Speech-Data) -- Emotional speech dataset in Chinese and English
- [ACM MM 2025](https://acmmm2025.org/) -- Publication venue

---

*Last updated: 2025*
