# Orpheus-TTS

> **团队**：Canopy Labs
> **类型**：Zero-shot TTS (Llama-based)
> **许可**：Apache 2.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/canopyai/Orpheus-TTS |
| HuggingFace | https://huggingface.co/canopylabs/orpheus-tts |
| 发布于 | 2025.03 |
| 参数量 | 3B / 1B / 400M / 150M 四种规格 |
| 基座模型 | Llama 架构 |
| 许可证 | Apache 2.0 ✅ |

---

## 核心特性

- **多尺寸家族**：3B/1B/400M/150M 四种规模，灵活适配不同硬件资源
- **多语种**：支持多语言语音合成（包括中/英等）
- **Llama-based**：基于 Llama 架构，训练和推理效率高
- **零样本克隆**：仅需短参考音频即可克隆
- **Apache 2.0**：友好开源许可
- **Canopy Labs 高质量数据**：使用精心策划的语音数据训练
- **逐步优化**：从 3B 大模型逐步蒸馏/缩减到 150M 小模型

---

## 技术架构

```
文本 → Llama Decoder (3B/1B/400M/150M) → Audio Codec Token → Vocoder → 波形
```

**核心组件**：
1. **Llama Decoder**：核心语音 Token 生成模型
   - 4 种尺寸，每种在不同容量/质量间平衡
   - 使用 RoPE + RMSNorm + SwiGLU 标准 Llama 组件
2. **Speaker Conditioner**：参考音频 → 说话人嵌入，注入解码器
3. **Audio Tokenizer**：将音频离散化为可生成的 Token
4. **Neural Vocoder**：Token → 高保真波形

**模型选择指南**：

| 规格 | 参数量 | 推荐 VRAM | 适用场景 |
|------|--------|-----------|----------|
| 3B | 3B | 12 GB+ | 最高质量，服务器部署 |
| 1B | 1B | 8 GB+ | 质量与效率平衡 |
| 400M | 400M | 4 GB+ | 消费级 GPU |
| 150M | 150M | 2 GB+ | 边缘设备 / CPU |

---

## 性能指标

| 指标 | 3B | 1B | 400M | 150M |
|------|-----|-----|------|------|
| SIM (说话人相似度) | ~0.56 | ~0.53 | ~0.49 | ~0.45 |
| MOS (自然度) | ~4.50 | ~4.30 | ~4.00 | ~3.70 |
| WER (英文) | ~2.0% | ~2.5% | ~3.0% | ~4.0% |
| 推理速度 (RTF) | ~0.5 | ~0.3 | ~0.15 | ~0.08 |

---

## 部署要求

- GPU：根据模型规格选择（2 GB - 12 GB+）
- Python 3.9+
- 支持 CUDA 推理加速
- 150M 模型支持 CPU 推理

---

## 适用场景

- ✅ **多硬件适配**需求（从服务器到边缘设备）
- ✅ Apache 2.0 商用场景
- ✅ 需要多语种支持的语音克隆
- ✅ 质量要求高选 3B，速度要求高选 150M
- ✅ Llama 生态工具链集成（vLLM、exllamav2 等可加速）
- ⚠️ 3B 模型推理资源需求较大
- ⚠️ 150M 模型质量有一定下降

---

## 快速上手

```bash
git clone https://github.com/canopyai/Orpheus-TTS.git
cd Orpheus-TTS
pip install -r requirements.txt

# 下载模型（选择合适尺寸）
# huggingface-cli download canopylabs/orpheus-tts-3b
# huggingface-cli download canopylabs/orpheus-tts-1b
# huggingface-cli download canopylabs/orpheus-tts-400m
# huggingface-cli download canopylabs/orpheus-tts-150m

# 推理
python inference.py \
    --model orpheus-tts-1b \
    --text "This is a voice cloning demo." \
    --prompt_audio reference.wav \
    --output output.wav
```

---

## 2025 年动态

- 2025.03：Orpheus-TTS 发布，3B 模型开源
- 后续推出 1B / 400M / 150M 蒸馏版本
- Canopy Labs 持续优化数据质量和模型表现
