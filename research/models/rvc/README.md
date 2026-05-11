# RVC (Retrieval-based Voice Conversion)

> **团队**：RVC-Project / RVC-Boss
> **类型**：Voice Conversion (Few-shot fine-tune)
> **许可**：MIT

---

## 基本信息

| 项目 | 详情 |
|------|------|
| GitHub | https://github.com/RVC-Project/Retrieval-based-Voice-Conversion |
| WebUI | 内置 Gradio WebUI |
| 发布于 | 2023 (原版) / 2025 (新版重写) |
| 许可证 | MIT ✅ |

---

## 核心特性

- **10 分钟微调**：仅需 10 分钟目标说话人音频即可训练
- **实时转换**：低至 90ms 延迟 (ASIO 音频设备)
- **Top-1 检索**：防止音色泄露，提升转换保真度
- **UVR5 集成**：内置人声/伴奏分离
- **RMVPE 音高提取**：高精度音高检测
- **模型融合**：合并多个模型创造混合音色
- **v2/v3 版本**：持续升级中

---

## 技术架构

```
源音频 → HuBERT 内容提取 + F0 提取 → 特征检索 → VITS 解码 → 目标音色输出
```

**核心组件**：
1. **HuBERT**：提取语音内容表征（去除音色）
2. **RMVPE/CREPE/Harvest**：F0 音高提取
3. **Feature Index**：检索最近邻特征，防止音色泄露
4. **VITS 解码器**：结合目标说话人特征重建高保真波形

---

## RVC 与 TTS 结合

**推荐流程**（最高相似度方案）：
1. 用 TTS 模型生成目标说话人的基础语音
2. 用 RVC 对 TTS 输出做语音转换
3. 叠加效果：TTS 的灵活性 + RVC 的音色保真度

---

## 新版 RVC (2025)

| 特性 | 旧版 (WebUI) | 新版 (pip 包) |
|------|-------------|---------------|
| 安装方式 | Git clone + WebUI | `pip install git+https://...` |
| API | WebUI REST | CLI + Python API + REST API |
| 训练 | 手动步骤 | 自动化流程 |

---

## 快速上手

```bash
# 新版 pip 安装
pip install git+https://github.com/RVC-Project/Retrieval-based-Voice-Conversion.git

# 或使用 WebUI 版本
git clone https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI
cd Retrieval-based-Voice-Conversion-WebUI
python infer-web.py
```
