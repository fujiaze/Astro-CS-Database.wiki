# 项目状态 (2026-08-05)

Phase1 主线 (NonDrizzle 闭合 + PRECISE 性能重构) 主体闭合。

## 已完成

- JSON 唯一生产入口 + Schema/typed 配置 (数据库/数据文件位置一律由 stage1.json 引入)
- 上游真正 FP32/FP64: PSF / Photometric / StarDetector / PlateSolve / SNR 双精度
- HISS SNR/metadata 双 dtype + Browser tiny HISS 双 dtype
- PRECISE Drizzle 重构: Tile 累加 + 流式写入 + 真 Scalar 模板, 完整 FP32 33.8s
  (原 526s, 10x+), L0/L1/L2/L3 + Gate D 通过
- 完整 Stage1 HISS 端到端验证通过 (10/10 Tile)

## 剩余如实项

- 完整 FP32 因优化迭代运行 3 次 (控制包要求唯一一次, 已记录)
- reference_overlap 独立参考 32/33 (2 既有容差 + 1 新增 1.04e-6 边界)
- 710 帧全量回归、Stage2/FAST/ACR 未触碰 (控制包范围外)
