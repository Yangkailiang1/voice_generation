# OpenVoice

> **团队**：MyShell × MIT
> **类型**：Zero-shot Voice Conversion
> **许可**：MIT

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/myshell-ai/OpenVoice |
| Demo | https://huggingface.co/spaces/myshell-ai/OpenVoice |
| Stars | 36,000+ |
| 发布于 | 2024 (v1) / 2024.04 (v2) |
| 许可证 | MIT ✅ |

---

## 核心特性

- **3 秒即时克隆**：仅需 3 秒参考音频
- **精细化风格控制**：独立控制音色/情感/口音/节奏/语调
- **零样本**：无需任何训练即可克隆任意声音
- **模块化架构**：音色转换器 + 解码器分离，支持独立替换
- **6 种语言** (V2)：英/中/西/法/日/韩
- **已服务数千万次**：在 MyShell.ai 平台大规模验证

---

## 技术架构

```
源音频 → 音色转换器 (Base Speaker → Target Speaker) → 解码器 → 输出音频
```

**模块化设计**：
1. **Tone Color Converter**：调整音色特征
2. **Style Controller**：独立控制情感/口音/节奏
3. **Decoder**：生成最终波形

---

## OpenVoice V2 改进

| 特性 | V1 | V2 |
|------|----|----|
| 音频质量 | 较好 | 更高 |
| 原生多语言 | 有限 | 6 种语言 |
| 风格控制 | 基础 | 精细化 |
| Checkpoints | v1 | checkpoints_v2_0417 |

---

## 适用场景

- ✅ 需要**MIT 商用许可**的语音克隆
- ✅ 语音转换场景（非文本输入）
- ✅ 需要精细风格控制（情感/口音独立调整）
- ❌ 需要文本→语音的场景（OpenVoice 是音色转换，非 TTS）

---

## 快速上手

```bash
git clone https://github.com/myshell-ai/OpenVoice.git
cd OpenVoice
pip install -r requirements.txt

# 下载 checkpoint
# huggingface: myshell-ai/OpenVoiceV2

# 推理
python demo.py --source source.wav --target reference.wav
```
