# Trace Vision — Traceformer 视觉（V-JEPA 式 latent 预测）

- `traceformer/vision.py` — 视觉 JEPA（patch 4×4，mask 40%，1D 卷积编码器 + predictor）+ §6 风眼预算 `FENGYAN` / `fengyan_budget`（10FPS / 40W PX / 2.0w tokens / 120S）
- `tools/train_vision.py` — MNIST 训练（latent loss 0.0017 → 0.0006）
- `traceformer/audio.py` · `tools/train_audio.py` — 听觉同款（合成音频 loss 0.1034）

---

**主仓库**: https://github.com/Ansel-official/traceformer · **论文**: [Traceformer V1.0 论文](https://github.com/Ansel-official/traceformer/blob/main/docs/42-paper-v1.0.md) · **站点**: https://ansel-official.github.io/traceformer/

All Rights Reserved © Ansel
