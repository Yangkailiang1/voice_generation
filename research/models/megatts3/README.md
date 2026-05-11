# MegaTTS3

> **团队**：字节跳动 (ByteDance)
> **类型**：Zero-shot TTS (Lightweight LM)
> **许可**：免费商用

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/Xzeeee/MegaTTS3 |
| HuggingFace | https://huggingface.co/ByteDance/MegaTTS3 |
| 发布于 | 2025.04 |
| 参数量 | 0.45B |
| 训练数据 | 大规模多语种语音数据 |
| 许可证 | 免费商用 ✅ |

---

## 核心特性

- **#1 on Speech Arena**：语音合成竞技场排名第一，综合质量最优
- **<400ms 延迟**：极低推理延迟，适合实时对话场景
- **仅 0.45B 参数**：轻量级设计，推理高效且部署成本低
- **零样本克隆**：仅需短参考音频即可实现高相似度克隆
- **多语种**：支持中、英等多种语言
- **免费商用**：友好许可，适合商业项目集成
- **高质量合成**：MOS 达到业界顶级水平

---

## 技术架构

```
文本 → 轻量 LM (0.45B) → 声学 Token → Mel Decoder → Vocoder → 波形
```

**核心组件**：
1. **Lightweight Language Model (0.45B)**：将文本 + 参考说话人嵌入转换为声学 Token
2. **Audio Tokenizer**：高效的音频离散化编解码方案
3. **Mel Decoder**：将离散 Token 还原为 Mel 频谱
4. **Vocoder**：高保真波形生成

关键创新：
- 极致轻量化设计（0.45B），却达 SOTA 质量
- 优化的推理管线实现 <400ms 延迟
- Speech Arena 的 #1 排名验证了其质量在主观听觉测试中的领先地位

---

## 性能指标

| 指标 | 数值 |
|------|------|
| Speech Arena 排名 | #1 |
| 参数量 | 0.45B |
| 推理延迟 | <400ms |
| SIM (说话人相似度) | ~0.56 |
| MOS (自然度) | >4.50 |
| 支持语言 | 中/英等多种 |

---

## 部署要求

- GPU：建议 4 GB+ VRAM（轻量模型，推理门槛低）
- Python 3.9+
- 支持 CUDA 推理加速

---

## 适用场景

- ✅ **实时语音对话**（<400ms 延迟）
- ✅ 需要 #1 排名质量的商业项目
- ✅ **资源受限部署**（仅需 4 GB VRAM）
- ✅ 商用场景（免费商用许可）
- ✅ 需要高语音自然度的内容创作
- ⚠️ 较新发布（2025.04），生态和教程仍在积累

---

## 快速上手

```bash
git clone https://github.com/Xzeeee/MegaTTS3.git
cd MegaTTS3
pip install -r requirements.txt

# 下载模型
# huggingface-cli download ByteDance/MegaTTS3

# 零样本推理
python infer.py \
    --text "This is a voice cloning demo." \
    --prompt_audio reference.wav \
    --output output.wav
```

---

## 2025 年动态

- 2025.04：MegaTTS3 正式发布并开源
- Speech Arena #1 排名，引发广泛关注
- 开源社区活跃整合中
