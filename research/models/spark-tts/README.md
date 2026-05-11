# Spark-TTS

> **团队**：SparkAudio
> **类型**：Zero-shot TTS (LLM-based)
> **许可**：Apache 2.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/SparkAudio/Spark-TTS |
| 论文 | Spark-TTS: An Efficient LLM-Based Text-to-Speech Model with Single-Stream Speech Codec |
| 发布于 | 2025 年 3 月 |
| Stars | 快速增长中 |
| 参数量 | 0.5B |
| 基座模型 | Qwen2.5 |

---

## 核心特性

- **3 秒零样本克隆**：仅需 3 秒参考音频
- **基于 Qwen2.5 LLM**：首个完全基于 Qwen2.5 的 TTS 模型
- **BiCodec 编解码**：单流解耦语义 Token + 全局 Token，无需额外的 Flow Matching 模型
- **虚拟说话人**：支持性别/音高/语速自由组合创建虚拟音色
- **原生中英双语**：支持中文 + 英文无缝切换
- **生产部署友好**：支持 Nvidia Triton + TensorRT-LLM 推理 (RTF ~0.07-0.14)
- **Apache 2.0**：最宽松的开源许可之一

---

## 技术架构

```
文本 → Qwen2.5 LLM → BiCodec Token → Vocoder → 波形
```

关键创新：
- 无需 Flow Matching / Diffusion 模型，LLM 直接输出可被声码器解码的音频 Token
- Single-stream design：语义信息 + 全局说话人特征在一个流中编码
- BiCodec 实现内容/音色解耦

---

## 性能指标

| 指标 | 数值 |
|------|------|
| SIM (说话人相似度) | ~0.545 |
| WER (英文) | ~2.5% |
| WER (中文) | ~4.0% |
| RTF (Triton) | 0.07-0.14 |

---

## 适用场景

- ✅ 需要**商用许可** (Apache 2.0) 的中英双语语音克隆
- ✅ 服务端批量推理 (Triton/TensorRT 优化)
- ✅ 虚拟音色生成（性别/音高控制）
- ✅ LLM 生态集成（基于 Qwen，易与对话系统打通）

---

## 快速上手

```bash
git clone https://github.com/SparkAudio/Spark-TTS.git
cd Spark-TTS
pip install -r requirements.txt
python infer.py --text "你好世界" --prompt_audio prompt.wav
```
