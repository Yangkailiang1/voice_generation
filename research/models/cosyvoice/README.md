# CosyVoice

> **团队**：阿里巴巴通义语音实验室 (FunAudioLLM)
> **类型**：Zero-shot TTS + 指令式语音合成
> **许可**：Apache 2.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/FunAudioLLM/CosyVoice |
| HuggingFace | https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B |
| 论文 | CosyVoice: A Scalable Multilingual Zero-shot Text-to-speech Synthesizer based on Supervised Semantic Tokens |
| Stars | 16,100+ |
| 参数量 | 0.5B (CosyVoice2) / 0.5B (CosyVoice3) |
| 发布于 | 2024 (v1) / 2025.01 (v2) / 2025.12 (v3) |

---

## 核心特性

- **3 秒极速复刻**：仅需 3 秒参考音频即可零样本克隆
- **跨语种克隆**：支持中/英/日/韩/粤语/四川话/上海话/天津话等
- **流式推理**：CosyVoice 2 首包延迟低至 **150ms**，支持双向流式
- **指令控制**：支持自然语言指令控制情感和风格（如「用高兴的语气说」）
- **情感控制**：内置情感/方言/语速/音高等精细控制标签
- **低错误率**：CosyVoice 2 发音错误率下降 30-50%

---

## 技术架构

```
Supervised Semantic Tokens + Flow Matching + FSQ
```

1. **语义 Tokenizer**：将语音转换为离散语义 Token
2. **LLM (语言模型)**：文本 → 语义 Token（Qwen2 作为基座）
3. **Flow Matching 声学模型**：语义 Token → Mel 频谱
4. **HiFiGAN 声码器**：Mel 频谱 → 波形

关键创新：
- 使用 Supervised Semantic Tokens（用文本信号监督语音 Tokenizer 训练），同时保留说话人信息和语义内容
- Flow Matching 替代扩散模型，提升推理速度

---

## 性能指标

| 指标 | CosyVoice | CosyVoice 2 |
|------|-----------|-------------|
| SIM (说话人相似度) | ~0.546 | ~0.588 |
| WER (字错误率) | 2.1% | 1.6% |
| MOS (自然度) | 4.82 | 5.53 |
| 首包延迟 | — | 150ms |
| 参数量 | 0.8B | 0.5B |

---

## 部署要求

- GPU：建议至少 6 GB VRAM
- Python 3.8+
- 支持 Docker 部署
- 提供 Gradio WebUI 和 API

---

## 适用场景

- ✅ **中文语音克隆**首选（方言支持最佳）
- ✅ 需要实时流式输出的场景（聊天机器人、语音助手）
- ✅ 情感/风格可控的多语种 TTS
- ⚠️ 英文为主的项目可考虑 Spark-TTS 或 Fish-Speech

---

## 快速上手

```bash
git clone https://github.com/FunAudioLLM/CosyVoice.git
cd CosyVoice
pip install -r requirements.txt
# 下载预训练模型后即可推理
python inference.py
```

---

## 2025 年动态

- 2025.01：CosyVoice 2.0 发布，流式推理 + 参数减半
- 2025.12：CosyVoice 3 (Fun-CosyVoice3-0.5B) 发布，支持本地部署与二次开发
- 持续集成到通义百聆等多个阿里产品线
