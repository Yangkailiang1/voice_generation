# Higgs Audio V2

> **团队**：Boson AI
> **类型**：Zero-shot TTS (Llama 3.2 backbone)
> **许可**：Apache 2.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| HuggingFace | https://huggingface.co/Boson-AI/Higgs-Audio-V2 |
| 发布于 | 2025.07 |
| 参数量 | 5.77B |
| 基座模型 | Llama 3.2 |
| 训练数据 | 大规模多语种语音数据 |
| 许可证 | Apache 2.0 ✅ |

---

## 核心特性

- **5.77B 超大参数**：当前零样本 TTS 中参数量最大的开源模型之一，容量带来的质量上限极高
- **Llama 3.2 基座**：基于最新的 Llama 3.2 架构，继承了其强大的序列建模和语义理解能力
- **零样本克隆**：仅需短参考音频即可实现高相似度合成
- **Apache 2.0**：友好开源许可，支持商用
- **HuggingFace 热门**：发布后迅速成为 HuggingFace 上最火的语音模型之一
- **超大模型优势**：更多的参数带来更自然的韵律、更细腻的情感表达、更广的发音覆盖

---

## 技术架构

```
文本 → Llama 3.2 Decoder (5.77B) → Audio Codec Token → Neural Vocoder → 波形
```

**核心组件**：
1. **Llama 3.2 Backbone (5.77B)**：核心语音合成引擎
   - 完整 Llama 3.2 架构（Grouped Query Attention、RoPE、SwiGLU）
   - 超大参数容量，能捕捉极为细腻的声学特征
2. **Speaker Encoder**：多层次说话人特征注入
   - 通过参考音频提取深层说话人表征
   - 支持 cross-attention 和 embedding 两种注入方式
3. **Audio Tokenizer**：高质量音频离散化方案
   - 支持多码本层次化表示
4. **Neural Vocoder**：高保真波形重建

关键创新：
- 首次将 Llama 3.2 这一最新 LLM 架构应用于语音合成
- 5.77B 的规模使得模型在韵律、情感、音色等维度达到极高表现
- 大规模预训练 + 精细后训练的数据策略

---

## 性能指标

| 指标 | 数值 |
|------|------|
| 参数量 | 5.77B |
| SIM (说话人相似度) | ~0.58 |
| MOS (自然度) | >4.50 |
| WER (英文) | ~2.0% |
| 推理速度 | 较慢（5.77B 模型较大） |
| HuggingFace 热度 | 顶级流行 |

---

## 部署要求

- GPU：建议 16 GB+ VRAM（5.77B 需较大显存）
- Python 3.9+
- 支持 CUDA bf16/fp16 推理
- 推荐使用 vLLM / exllamav2 等推理框架加速

---

## 模型规格对比

| 模型 | 参数量 | 基座 | 许可 |
|------|--------|------|------|
| Higgs Audio V2 | 5.77B | Llama 3.2 | Apache 2.0 |
| Orpheus-TTS 3B | 3B | Llama | Apache 2.0 |
| Chatterbox | 0.5B | Llama | MIT |
| MegaTTS3 | 0.45B | 自研 | 免费商用 |
| CosyVoice 2 | 0.5B | Qwen2 | Apache 2.0 |

---

## 适用场景

- ✅ **追求极致质量**的场景（大片配音、专业有声内容）
- ✅ 服务器端部署（16 GB+ VRAM）
- ✅ Apache 2.0 商用场景
- ✅ 需要 Llama 生态工具链集成
- ⚠️ 5.77B 推理资源需求大，不适合消费级 GPU
- ⚠️ 较新发布（2025.07），生态和文档仍在建设中
- ⚠️ 推理速度较慢，不适合实时场景

---

## 快速上手

```bash
# 下载模型
# huggingface-cli download Boson-AI/Higgs-Audio-V2

# Python 推理
from transformers import AutoModel, AutoProcessor
import torch

processor = AutoProcessor.from_pretrained("Boson-AI/Higgs-Audio-V2")
model = AutoModel.from_pretrained(
    "Boson-AI/Higgs-Audio-V2",
    torch_dtype=torch.bfloat16,
    device_map="auto"
)

inputs = processor(
    text="This is Higgs Audio V2 speaking.",
    prompt_audio="reference.wav",
)
audio = model.generate(**inputs)
```

---

## 2025 年动态

- 2025.07：Higgs Audio V2 发布，迅速登顶 HuggingFace 热榜
- Boson AI 持续推进大模型语音合成研究
- 5.77B 参数树立了零样本 TTS 规模的新标杆
