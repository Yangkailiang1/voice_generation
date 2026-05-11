# 音频克隆 (Voice Cloning) 技术调研

> 调研时间：2026年5月 | 覆盖 2024-2025 年最新进展

---

## 什么是语音克隆？

语音克隆 (Voice Cloning) 是指：给定一个目标说话人的少量参考音频（通常 3-30 秒），模型能够用该目标说话人的音色，朗读任意文本——合成出听起来像同一个人在说话的自然语音。

核心能力：
- **Zero-shot Cloning**：无需训练/微调，仅用参考音频直接合成
- **Few-shot Fine-tuning**：用目标说话人的少量数据微调模型，提升相似度
- **Multi-lingual**：支持跨语言克隆（如用中文参考音色说英文）

---

## 技术路线分类

### 1. 零样本 TTS 路线（主流）
代表：CosyVoice, Spark-TTS, Fish-Speech, F5-TTS, IndexTTS, MegaTTS3
- 大规模预训练 → 零样本推理
- 输入：文本 + 参考音频 → 输出：目标音色朗读的语音
- 优点：无需训练，秒级克隆
- 缺点：相似度上限受限于模型泛化能力

### 2. 语音转换 (Voice Conversion) 路线
代表：RVC, OpenVoice, SoVITS
- 输入音频 → 提取内容特征 → 替换为目标音色 → 重建语音
- 优点：保留原音频的韵律/情感/口音
- 缺点：需要语音输入（非文本输入）

### 3. 少样本微调路线
代表：GPT-SoVITS, RVC (fine-tune), XTTS (fine-tune)
- 预训练模型 + 目标说话人数据微调
- 优点：相似度极高（>90%）
- 缺点：需要目标说话人数据（通常 1-30 分钟）

---

## 模型/项目清单

本目录包含以下模型/代码仓库的详细调研：

| 序号 | 项目 | 类型 | 最小样本 | 中文 | 开源 | 推荐度 |
|------|------|------|----------|------|------|--------|
| 1 | [CosyVoice](./models/cosyvoice/README.md) | Zero-shot TTS | 3s | ✅ 方言 | Apache 2.0 | ⭐⭐⭐⭐⭐ |
| 2 | [Spark-TTS](./models/spark-tts/README.md) | Zero-shot TTS | 3s | ✅ | Apache 2.0 | ⭐⭐⭐⭐⭐ |
| 3 | [F5-TTS](./models/f5-tts/README.md) | Zero-shot TTS | 3s | ✅ | CC BY-NC-SA | ⭐⭐⭐⭐ |
| 4 | [Fish-Speech](./models/fish-speech/README.md) | Zero-shot TTS | 10s | ✅ 多语言 | CC BY-NC-SA | ⭐⭐⭐⭐⭐ |
| 5 | [IndexTTS](./models/index-tts/README.md) | Zero-shot TTS | 5s | ✅ | 待确认 | ⭐⭐⭐⭐ |
| 6 | [MegaTTS3](./models/megatts3/README.md) | Zero-shot TTS | 3s | ✅ | 免费商用 | ⭐⭐⭐⭐⭐ |
| 7 | [GPT-SoVITS](./models/gpt-sovits/README.md) | Few-shot TTS+VC | 5s | ✅ 方言 | MIT | ⭐⭐⭐⭐⭐ |
| 8 | [OpenVoice](./models/openvoice/README.md) | Zero-shot VC | 3s | ✅ | MIT | ⭐⭐⭐⭐ |
| 9 | [MaskGCT](./models/maskgct/README.md) | Zero-shot TTS+VC | 3s | ✅ | Research | ⭐⭐⭐⭐ |
| 10 | [RVC](./models/rvc/README.md) | Voice Conversion | 10min | ✅ | MIT | ⭐⭐⭐⭐⭐ |
| 11 | [XTTS-v2](./models/xtts/README.md) | Zero-shot TTS | 3s | ✅ 多语言 | CPML | ⭐⭐⭐⭐ |
| 12 | [VoiceCraft](./models/voicecraft/README.md) | Zero-shot TTS+Editing | 3s | ❌ | CC BY-NC-SA | ⭐⭐⭐ |
| 13 | [Chatterbox](./models/chatterbox/README.md) | Zero-shot TTS | 3s | ❌ | MIT | ⭐⭐⭐ |
| 14 | [Orpheus-TTS](./models/orpheus-tts/README.md) | Zero-shot TTS | 3s | ✅ | Apache 2.0 | ⭐⭐⭐ |
| 15 | [VALL-E](./models/valle/README.md) | 论文参考 | 3s | ❌ | 未开源 | ⭐⭐ |
| 16 | [Bark](./models/bark/README.md) | TTS | N/A | ❌ | MIT | ⭐⭐ |
| 17 | [Higgs Audio V2](./models/higgs-audio/README.md) | Zero-shot TTS | 3s | ✅ | Apache 2.0 | ⭐⭐⭐⭐ |

---

## 2025 年推荐组合方案

### 对于你的项目需求（用户录音 → 识别音色 → 输入文字输出音频）：

**首选方案：CosyVoice 2.0 + 微调**
- 零样本 3 秒快速体验 → 少样本微调提升相似度
- 中文支持最好（支持粤语、四川话等方言）
- 150ms 流式首包延迟，适合实时场景

**备选方案：Spark-TTS + RVC**
- Spark-TTS 提供零样本 TTS 基座
- 如需更高相似度，用 RVC 做语音转换叠加

**最高相似度：GPT-SoVITS**
- V4 版本仅需 1 分钟干声即可训练高相似度模型
- 社区最大（45K+ Stars），教程/生态最丰富

---

## 数据集

详见 [datasets/](../datasets/README.md) 目录。

---

## 微调技术

详见 [techniques/fine-tuning.md](./techniques/fine-tuning.md)，涵盖：
- 零样本/少样本/全量微调三种范式对比
- DiffGAN-ZSTTS、VoiceGuider (LoRA)、R-VC 等最新技术
- 数据量 vs 方法选择的决策指南

---

## 相关资源

- [Awesome TTS Models](https://github.com/tjian12306/awesome-tts-modes) — TTS 模型汇总
- [Awesome Audio Datasets](https://github.com/zruiii/awesome-audio-datasets) — 开源音频数据集汇总
- [TTS Arena](https://huggingface.co/spaces/TTS-AGI/TTS-Arena) — TTS 模型盲测排行榜
- [OpenSLR](https://www.openslr.org/) — 语音数据集托管平台
