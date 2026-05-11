# MaskGCT

> **团队**：趣丸科技 (Quwan Tech) + 港中大深圳 (CUHK Shenzhen)
> **类型**：Zero-shot TTS + Voice Editing + Voice Conversion
> **许可**：Apache 2.0 (含于 Amphion 工具包)

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub (Amphion) | https://github.com/open-mmlab/Amphion |
| 论文 | MaskGCT: Masked Generative Codec Transformer for Zero-Shot TTS |
| 发布于 | 2024.10 |
| 参数量 | 未公开（非自回归 Transformer） |
| 训练数据 | 100K 小时多语种语音 |
| 许可证 | Apache 2.0 ✅ |

---

## 核心特性

- **三合一能力**：同时支持 TTS、Voice Editing、Voice Conversion
- **非自回归架构**：基于 Masked Transformer，推理质量高且稳定
- **零样本克隆**：仅需短参考音频即可克隆
- **Amphion 生态**：集成于 OpenMMLab 的 Amphion 语音工具包，具备完整的训练/评估/数据集工具链
- **Voice Editing**：支持对已有音频进行精细编辑（替换词语、修改韵律）
- **高稳定性**：非自回归模型避免了自回归的 error accumulation 问题

---

## 技术架构

```
文本 → Phoneme Encoder → Masked Generative Codec Transformer → Audio Codec Decoder → 波形
```

**核心组件**：
1. **Text-to-Semantic**：将文本转换为语义表示
2. **Masked Generative Codec Transformer**：非自回归的 Mask-and-Predict 生成范式
   - 通过多次迭代的 mask/re-predict 逐步细化声学 Token
   - 避免了自回归模型的累积误差和推理速度慢的问题
3. **Audio Codec**：高质量的音频编解码器
4. **Speaker Condition**：参考音频的说话人特征注入

关键创新：
- Mask-and-Predict 范式在语音合成中的成功应用
- 统一架构支持 TTS、编辑和转换三种任务
- 100K 小时大规模训练，覆盖广泛的语音风格

---

## 性能指标

| 指标 | 数值 |
|------|------|
| SIM (说话人相似度) | ~0.55 |
| MOS (自然度) | ~4.30 |
| WER (英文) | ~2.5% |
| 语言支持 | 中/英为主 |
| 训练规模 | 100K 小时 |

---

## 部署要求

- GPU：建议 8 GB+ VRAM
- Python 3.8+
- 基于 Amphion 框架安装

---

## 适用场景

- ✅ 需要 TTS + Editing + VC **三合一能力**的项目
- ✅ 需要完整语音研究工具链（Amphion 生态）
- ✅ 对**推理稳定性**要求高的场景（非自回归架构优势）
- ✅ 需要精细语音编辑（Audio Editing）
- ⚠️ 安装依赖 Amphion 框架，入门门槛略高
- ⚠️ 非自回归模型迭代推理，单次推理可能略慢于自回归方案

---

## 快速上手

```bash
# 通过 Amphion 安装
git clone https://github.com/open-mmlab/Amphion.git
cd Amphion

# 安装依赖
pip install -r requirements.txt

# 下载 MaskGCT 预训练模型
# 参考 Amphion 文档下载对应 checkpoint

# TTS 推理
python -m amphion.bin.tts_inference \
    --config config/maskgct.json \
    --text "Hello, this is a cloned voice." \
    --ref_audio reference.wav
```

---

## 2024-2025 年动态

- 2024.10：MaskGCT 论文发布，并开源集成进 Amphion 工具包
- 趣丸科技与港中大深圳持续合作推进语音 AI 研究
- Amphion 工具包持续更新，支持更多模型
