# PeakEye — Traceformer 视觉（V-JEPA 式 latent 预测）

> 视觉板块代号：**PeakEye**（对应手稿 §6 风眼 / 视觉）

- `traceformer/vision.py` — 视觉 JEPA（patch 4×4，mask 40%，1D 卷积编码器 + predictor）
- 视觉 latent loss：0.0017 → **0.0006**（MNIST，1200 步）
- `traceformer/audio.py` · `tools/train_vision.py` · `tools/train_audio.py` — 听觉同款（合成音频 loss 0.1034）
- §6 风眼预算 `FENGYAN` / `fengyan_budget`：**10FPS / 40W PX / 2.0w tokens / 120S**

**链接**
- 主仓库 https://github.com/Ansel-official/traceformer
- 论文 https://github.com/Ansel-official/traceformer/blob/main/docs/42-paper-v1.0.md
- 站点 https://ansel-official.github.io/traceformer/

MIT License · © 2026 Ansel (Ansel-official)
