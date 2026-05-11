# VoiceCraft

> **团队**：Meta FAIR + UT Austin
> **类型**：Zero-shot TTS + Voice Editing
> **许可**：CC BY-NC-SA 4.0

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/jasonppy/VoiceCraft |
| 论文 | VoiceCraft: Zero-Shot Speech Editing and Text-to-Speech in the Wild (ACL 2024) |
| 发布于 | 2024 (ACL 2024 接收) |
| 参数量 | 330M / 830M 两个版本 |
| 训练数据 | 大规模英文语音数据 |
| 许可证 | CC BY-NC-SA 4.0 |

---

## 核心特性

- **零样本语音编辑**：可对任意语音进行单词级替换/插入/删除，保持音色一致性
- **零样本 TTS**：仅需短参考音频即可克隆
- **顶级学术认可**：ACL 2024 正式论文，核心方法含因果掩码和条件解码
- **两种规模**：330M 轻量版和 830M 高性能版，适应不同资源需求
- **Token In-Filling**：创新的双向上下文理解，编辑处自然过渡
- **英文定向**：专注于英文场景，质量深挖

---

## 技术架构

```
原始音频 → EnCodec Tokenizer → 因果掩码 Transformer → 条件解码 → EnCodec Decoder → 编辑后音频
```

**核心组件**：
1. **EnCodec Tokenizer**：将音频编码为离散 Token
2. **Causal Masked Transformer**：通过因果注意力机制 + 条件掩码实现双向上下文感知
3. **Conditional Decoding**：在上述下文条件约束下生成编辑区域的音频 Token
4. **EnCodec Decoder**：Token → 波形

**语音编辑流程**：
- 输入原始音频 + 编辑位置标注（要修改的词区间）
- 模型根据前后文（双向）生成替换区间的音频 Token
- 保证编辑区域与原始音频的音色、韵律无缝衔接

---

## 性能指标

| 指标 | 330M | 830M |
|------|------|------|
| SIM (说话人相似度) | ~0.45 | ~0.50 |
| MOS (自然度) | ~3.80 | ~4.10 |
| WER (英文) | ~3.0% | ~2.5% |
| 编辑自然度 (编辑场景) | 较好 | 好 |
| 语言支持 | 英文 | 英文 |

---

## 部署要求

- GPU：330M 版 4 GB+ / 830M 版 8 GB+
- Python 3.8+
- 基于 PyTorch

---

## 适用场景

- ✅ **语音编辑**是第一需求（替换/插入单词而保持音色）
- ✅ 英文场景下的零样本语音克隆
- ✅ 学术研究（ACL 2024，方法可复现）
- ✅ 资源受限场景（330M 轻量版）
- ⚠️ CC BY-NC-SA 许可限制商用
- ⚠️ 仅支持英文，不支持多语种
- ⚠️ 纯 TTS 场景的质量不是最优（核心竞争力在编辑）

---

## 快速上手

```bash
git clone https://github.com/jasonppy/VoiceCraft.git
cd VoiceCraft
pip install -r requirements.txt

# 下载预训练模型
# huggingface-cli download pyp1/VoiceCraft

# 零样本 TTS 推理
python inference_tts.py \
    --text "This is a cloned voice." \
    --prompt_audio reference.wav

# 语音编辑
python inference_edit.py \
    --audio original.wav \
    --edit_boundary "2.5 3.2" \
    --target_text "new words"
```

---

## 2024 年动态

- VoiceCraft 论文被 ACL 2024 接收（NLP/AI 顶会）
- Meta FAIR + UT Austin 合作成果，学术界广泛关注
- 语音编辑领域的重要 baseline
