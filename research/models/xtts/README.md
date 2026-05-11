# XTTS-v2

> **团队**：Coqui AI
> **类型**：Zero-shot TTS
> **许可**：CPML (Coqui Public Model License)

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/coqui-ai/TTS |
| 许可证 | CPML |
| 发布于 | 2024 (v2) |
| 前身 | XTTS-v1 / YourTTS / Tortoise-TTS |
| 训练数据 | 多语种 LibriVox 有声书 + 内部数据 |

---

## 核心特性

- **3 秒零样本克隆**：仅需 3 秒参考音频即可克隆任意说话人
- **17 种语言**：英/中/日/韩/法/德/西/意/葡/波/土/俄/荷/捷/阿/匈/印地语
- **跨语种合成**：用任意语言参考音频，生成任意目标语言的语音
- **长文本稳定性**：对长文本输入稳定性好，不会出现明显的质量退化
- **情感保留**：能在一定程度上保留参考音频的情感表现
- **完整工具链**：集成于 Coqui TTS 框架，支持训练/微调/推理全流程

---

## 技术架构

```
文本 → GPT-2 (Perceiver) → 声学特征 (VAE) → HiFi-GAN 声码器 → 波形
```

**核心组件**：
1. **Perceiver Encoder**：将参考音频编码为说话人嵌入（Speaker Embedding）
2. **GPT-2 Decoder**：自回归生成声学特征 Token，受说话人嵌入和文本条件控制
3. **VAE Audio Tokenizer**：将音频压缩为离散潜变量
4. **HiFi-GAN Vocoder**：将声学特征解码为高保真波形

关键创新：
- 使用 Perceiver-based 的说话人编码器，支持可变长度参考音频
- GPT-2 自回归声学生成，对长文本稳定
- 多语言联合训练提升了跨语种克隆能力

---

## 性能指标

| 指标 | 数值 |
|------|------|
| SIM (说话人相似度) | ~0.51 |
| MOS (自然度) | ~4.10 |
| WER (英文) | ~3.5% |
| 克隆所需音频 | ≥ 3 秒 |
| 支持语言数 | 17 |
| 推理速度 | 中等 (非实时，RTF ~0.5-1.0) |

---

## 部署要求

- GPU：建议至少 6 GB VRAM
- Python 3.9+
- 依赖 PyTorch 2.0+

---

## 适用场景

- ✅ **多语种语音克隆**首选（17 种语言覆盖最广）
- ✅ 需要**跨语种合成**（中→英 / 英→日等）
- ✅ 需要完整训练/微调框架的项目
- ✅ 有声书/内容创作场景（长文本稳定）
- ⚠️ CPML 许可需注意商用限制
- ⚠️ 推理速度中等，不适合实时场景

---

## 快速上手

```bash
# 通过 Coqui TTS 使用
git clone https://github.com/coqui-ai/TTS.git
cd TTS
pip install -e .

# 安装 XTTS 模型
pip install TTS

# 推理
tts --text "Hello, this is a cloned voice." \
    --model_name "tts_models/multilingual/multi-dataset/xtts_v2" \
    --speaker_wav "reference.wav" \
    --language_idx en \
    --out_path output.wav
```
