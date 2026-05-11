# Bark

> **团队**：Suno AI
> **类型**：Text-to-Speech（非语音克隆 / 非 zero-shot TTS）
> **许可**：MIT

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/suno-ai/bark |
| HuggingFace | https://huggingface.co/suno/bark |
| 发布于 | 2023.04 |
| 模型大小 | 3.7 GB（多个子模型组合） |
| 参数量 | 约 1B+ (三阶段合计) |
| 许可证 | MIT ✅ |

---

## 核心特性

- **非语音克隆**：Bark 是「文字到语音」的 TTS 模型，**不具备零样本语音克隆能力**
- **非语音声音**：可生成笑声、叹息、音乐、环境音等非语言声音（`[laughter]`、`[music]`、`[sighs]`）
- **10+ 语言**：支持英/中/日/韩/法/德/西/葡/意/荷/波/俄/土/阿/印地语等，但非英语质量明显下降
- **MIT 许可**：最宽松开源许可
- **全Transformer 架构**：Suno 团队为音乐/音频生成设计的架构
- **类似 VALL-E**：三阶段生成范式（Semantic → Coarse Acoustic → Fine Acoustic），但实际效果与应用差距

---

## 技术架构

```
文本 → 语义 Token (GPT-style AR) → 粗声学 Token (AR) → 细声学 Token (AR) → EnCodec Decoder → 波形
```

**三阶段生成**：
1. **Semantic Stage (GPT-style AR)**：文本 → 语义 Token
   - 将文本语义转换为高层次的音频语义表示
   - 能够生成非语音 Token（`[laughter]`、`[music]` 等）
2. **Coarse Acoustic Stage (AR)**：语义 Token → 粗声学 Token（前两层 EnCodec）
   - 补充音频的粗粒度声学特征
3. **Fine Acoustic Stage (AR)**：粗声学 Token → 细声学 Token（后六层 EnCodec）
   - 生成高保真音频细节
4. **EnCodec Decoder**：完整 EnCodec Token → 24 kHz 波形

**限制**：
- 三个子模型均为自回归，推理速度极慢
- 仅支持 24 kHz 采样率，不支持更高采样率
- GPU 推理也较慢，CPU 推理几乎不可用

---

## 性能指标

| 指标 | 数值 |
|------|------|
| MOS (自然度, 英文) | ~3.80 |
| MOS (非英文) | ~3.00-3.50 |
| 推理速度 | 极慢（三阶段 AR） |
| 采样率 | 24 kHz |
| 模型大小 | 3.7 GB |
| 语言支持 | 10+ 但非英语质量显著下降 |

---

## 部署要求

- GPU：建议 8 GB+ VRAM（CPU 推理极慢不推荐）
- Python 3.8+
- HuggingFace Transformers

---

## Bark 与语音克隆模型的关系

| 维度 | Bark | 语音克隆模型 (如 CosyVoice/X-TTS) |
|------|------|------------------------------------|
| 语音克隆 | ❌ 不支持 | ✅ 核心功能 |
| 说话人控制 | 仅提供 preset speaker | 可克隆任意说话人 |
| 非语音声音 | ✅ 核心特色 | ❌ 通常不支持 |
| 合成质量 | 中等 | 高 |
| 推理速度 | 极慢 | 快至实时 |
| 定位 | TTS with non-speech | Voice Cloning |

---

## 适用场景

- ✅ 需要**非语言声音**生成（笑声、叹息、音乐提示等）
- ✅ 研究与实验（推理速度慢但架构有参考价值）
- ✅ MIT 许可的自由使用
- ❌ **需要语音克隆**（Bark 完全不具备此能力——请使用 CosyVoice、Fish-Speech 等）
- ❌ 需要实时或快速推理
- ❌ 非英语语言的高质量合成

---

## 快速上手

```bash
# 通过 HuggingFace Transformers
pip install transformers scipy

# Python 推理 (极简)
from transformers import AutoProcessor, BarkModel

processor = AutoProcessor.from_pretrained("suno/bark")
model = BarkModel.from_pretrained("suno/bark")

inputs = processor(
    text="Hello [laughter] this is Bark speaking.",
    voice_preset="v2/en_speaker_6",
)
audio_array = model.generate(**inputs)
```

---

## 2023 年动态

- 2023.04：Bark 在 GitHub 和 HuggingFace 发布，引起广泛关注
- Suno AI 此后转向音乐生成（Suno v3/v4 音乐生成模型），Bark 基本处于维护停滞状态
- 当前语音克隆 TTS 领域已有大量更优方案（CosyVoice、Fish-Speech 等），Bark 的定位是研究参考
