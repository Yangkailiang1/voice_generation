# F5-TTS

> **团队**：SWivid (社区驱动)
> **类型**：Zero-shot TTS (Flow Matching + DiT)
> **许可**：CC BY-NC-SA 4.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/SWivid/F5-TTS |
| 论文 | F5-TTS: A Fairytaler that Fakes Fluent and Faithful Speech with Flow Matching |
| 发布于 | 2024 Q4 |
| 参数量 | ~335M (F5-TTS) / ~200M (E2-TTS 分支) |
| 训练数据 | 100K 小时多语种 |

---

## 核心特性

- **非自回归架构**：全 Flow Matching + DiT，无需 Duration Model 和音素对齐
- **Sway Sampling**：高效推理策略，RTF 低至 **0.15**
- **低显存**：推理仅需 ~2,994 MB VRAM
- **无缝语码切换**：支持中英混合文本无感切换
- **ConvNeXt 文本精炼**：改善发音准确度
- 支持 CUDA / DirectML / MPS 多种后端

---

## 技术架构

```
文本 → ConvNeXt Text Refinement → Flow Matching DiT → Vocoder → 波形
```

独创的 **Sway Sampling** 推理策略：
- 非均匀时间步采样，大幅减少推理步数
- 15 步即可达到高质量，无需 50-100 步

---

## 性能指标

| 指标 | F5-TTS | E2-TTS |
|------|--------|--------|
| RTF (A100) | 0.15 | 0.18 |
| VRAM | 2,994 MB | — |
| WER (LibriSpeech test-clean) | ~1.8% | — |
| SIM | ~0.50 | — |

---

## 适用场景

- ✅ 低显存环境 (4 GB GPU)
- ✅ 需要**极快推理**（0.15 RTF）
- ✅ 中英混合文本合成
- ⚠️ CC BY-NC-SA 许可限制商用

---

## 快速上手

```bash
git clone https://github.com/SWivid/F5-TTS.git
cd F5-TTS
pip install -r requirements.txt

# 零样本推理
python inference-cli.py --model "F5-TTS" \
  --ref_audio "prompt.wav" --ref_text "reference text" \
  --gen_text "Hello, this is a test."
```
