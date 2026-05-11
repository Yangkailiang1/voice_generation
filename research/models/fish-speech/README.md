# Fish-Speech

> **团队**：Fish Audio
> **类型**：Zero-shot TTS (Dual-AR)
> **许可**：CC BY-NC-SA 4.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/fishaudio/fish-speech |
| 论文 | Fish-Speech: Leveraging Large Language Models for Advanced Multilingual Text-to-Speech Synthesis (arXiv 2411.01156) |
| Stars | 17,000+ |
| 参数量 | 0.5B (v1.4) / 更大 (OpenAudio S1) |
| 训练数据 | 100 万小时 (v1.5) |

---

## 核心特性

- **零样本 10-30 秒**：需要比 CosyVoice 略多的参考音频
- **13 种语言** (v1.5)：英/中/日/韩/法/德/阿拉伯/西班牙等
- **无音素依赖**：LLM 直接提取语言特征，无需 G2P（字音转换）
- **情感标签**：支持 `(angry)` `(whisper)` `(laughs)` 等内联情感控制
- **快速推理**：RTF 1:15 (RTX 4090)，大幅快于 XTTS
- **WebUI + API**：内置 WebUI，支持 Gradio / API Server

---

## 技术架构

```
文本 → Dual-AR Transformer → GFSQ → FF-GAN → 波形
```

**Dual-AR 架构**：
- Fast Transformer：粗粒度音频 Token 生成
- Slow Transformer：细粒度音频 Token 细化
- GFSQ：100% Codebook 利用率（优于传统 VQ）
- FF-GAN：高效的声码器设计

---

## 性能指标

| 指标 | 数值 |
|------|------|
| TTS-Arena 排名 | 全球 #2 (v1.5) |
| WER (OpenAudio S1) | 0.008 (极低) |
| 首包延迟 | <150ms |
| 推理速度 | RTX 4060: 1:5, RTX 4090: 1:15 |

---

## 适用场景

- ✅ 多语种语音克隆（13 语言覆盖好）
- ✅ 需要**极低延迟**实时合成
- ✅ 丰富的情感表达
- ⚠️ CC BY-NC-SA 许可限制商用

---

## 快速上手

```bash
git clone https://github.com/fishaudio/fish-speech.git
cd fish-speech
pip install -e .
# WebUI 启动
python tools/webui.py
```
