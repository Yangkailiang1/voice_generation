# IndexTTS

> **团队**：Bilibili
> **类型**：Zero-shot TTS (GPT-style + BigVGAN2)
> **许可**：Apache 2.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/index-tts/index-tts |
| 发布于 | 2025.02 |
| 参数量 | 未公开（中等规模 Transformer） |
| 训练数据 | 大规模多语种语音数据 |
| 许可证 | Apache 2.0 ✅ |

---

## 核心特性

- **SOTA 准确率**：WER 低至 **0.2418**，在同行中发音准确度极佳
- **零样本克隆**：仅需短参考音频即可克隆目标说话人
- **中英双语**：原生支持中文 + 英文，语码切换流畅
- **GPT-style 架构**：基于 GPT 式的自回归 Transformer 生成音频 Token
- **BigVGAN2 声码器**：采用业界领先的 BigVGAN2 作为声码器，合成质量高
- **情感与韵律**：能较好地保留参考音频的韵律和情感特征

---

## 技术架构

```
文本 → Phoneme Tokenizer → GPT-style AR Transformer → BigVGAN2 Vocoder → 波形
```

**核心组件**：
1. **Phoneme Tokenizer**：将文本转换为音素序列（中英文 G2P）
2. **GPT-style AR Transformer**：自回归预测音频 Token（含韵律和音色信息）
3. **BigVGAN2 Vocoder**：将音频 Token 解码为高保真波形

关键创新：
- 自回归生成确保了序列的连贯性和语言的韵律自然度
- BigVGAN2 声码器提供了极低的合成失真
- WER 指标 SOTA，特别适合对发音准确度有高要求的场景

---

## 性能指标

| 指标 | 数值 |
|------|------|
| WER (字错误率) | 0.2418 (SOTA) |
| SIM (说话人相似度) | ~0.53 |
| MOS (自然度) | ~4.30 |
| 推理速度 | 中等（自回归推理） |
| 语言支持 | 中文 + 英文 |

---

## 部署要求

- GPU：建议 8 GB+ VRAM
- Python 3.8+
- 依赖 PyTorch 2.0+

---

## 适用场景

- ✅ **对发音准确度要求极高**的场景（如新闻播报、有声书）
- ✅ 中英双语内容创作
- ✅ 开源友好的商业项目（Apache 2.0 许可）
- ✅ 需要高保真合成质量的场景
- ⚠️ 语言支持限于中英，暂不覆盖多语种
- ⚠️ 自回归推理速度中等，不是最快速的方案

---

## 快速上手

```bash
git clone https://github.com/index-tts/index-tts.git
cd index-tts
pip install -r requirements.txt

# 下载预训练模型
# huggingface-cli download index-tts/index-tts

# 零样本推理
python inference.py \
    --text "你好，这是语音克隆效果。" \
    --prompt_audio reference.wav
```

---

## 2025 年动态

- 2025.02：IndexTTS 正式开源发布
- WER 0.2418 持续保持零样本 TTS 领域最优水平之一
- 社区活跃，迭代中
