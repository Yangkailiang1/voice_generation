# Chatterbox

> **团队**：Resemble AI
> **类型**：Zero-shot TTS (Llama-based)
> **许可**：MIT

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/resemble-ai/chatterbox |
| HuggingFace | https://huggingface.co/resemble-ai/chatterbox |
| 发布于 | 2025.05 |
| 参数量 | 0.5B (Llama-based) |
| 基座模型 | Llama 架构 |
| 许可证 | MIT ✅ |

---

## 核心特性

- **LLM-native TTS**：基于 Llama 大语言模型架构从头训练，而非在 LLM 上加 adapter
- **0.5B 参数**：在质量和效率间取得优秀平衡
- **零样本克隆**：仅需短参考音频即可实现高保真说话人克隆
- **MIT 许可**：最宽松的开源许可，可自由商用
- **情感表达丰富**：LLM 架构天然具备上下文理解能力，韵律和情感更自然
- **Resemble AI 背书**：知名语音 AI 公司的工程化产品
- **流式推理友好**：Llama 架构天然支持 KV-Cache，推理加速空间大

---

## 技术架构

```
文本 → Llama LLM (0.5B) → Audio Codec Token → Neural Vocoder → 波形
```

**核心组件**：
1. **Llama Backbone (0.5B)**：核心语音生成模型
   - 采用标准 Llama 架构（RoPE、RMSNorm、SwiGLU）
   - 将文本 Token + 说话人条件转换为 Audio Codec Token
2. **Speaker Conditioning**：通过参考音频提取说话人嵌入，注入 LLM 各层
3. **Audio Codec**：离散音频 Token 编解码方案
4. **Neural Vocoder**：将 Codec Token 解码为高保真波形

关键创新：
- **不是 adapter 方案**：Chatterbox 是 native LLM-based TTS（整个 backbone 参与语音建模），而非在预训练的 text LLM 上加 voice adapter
- 充分利用 Llama 架构的优势：可扩展推理、训练高效、社区生态丰富
- 0.5B 参数即可覆盖广泛语音风格

---

## 性能指标

| 指标 | 数值 |
|------|------|
| SIM (说话人相似度) | ~0.54 |
| MOS (自然度) | ~4.40 |
| WER (英文) | ~2.2% |
| 参数量 | 0.5B |
| 推理速度 | 较快（Llama KV-Cache） |

---

## 部署要求

- GPU：建议 6 GB+ VRAM
- Python 3.9+
- 支持 vLLM 等 LLM 推理框架加速

---

## 适用场景

- ✅ **MIT 商用许可**需求（最友好）
- ✅ LLM 技术栈对齐的项目（易与对话 LLM 集成）
- ✅ 需要高质量、自然韵律的合成
- ✅ 英文为主的语音合成场景
- ⚠️ 2025.05 新发布，生态和文档仍在建设中
- ⚠️ 中文等多语种支持待验证

---

## 快速上手

```bash
git clone https://github.com/resemble-ai/chatterbox.git
cd chatterbox
pip install -e .

# 下载模型
# huggingface-cli download resemble-ai/chatterbox

# 推理
python inference.py \
    --text "Hello, this is Chatterbox speaking." \
    --prompt_audio reference.wav \
    --output output.wav
```

---

## 2025 年动态

- 2025.05：Chatterbox 正式开源发布（MIT 许可）
- Resemble AI 持续推进语音 AI 产品线
- 作为 native LLM TTS 的代表性开源方案受到关注
