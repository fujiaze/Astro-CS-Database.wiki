# AstroCS Wiki

本 Wiki 是项目唯一权威标准。

## 阶段边界

### Phase1 — 单帧球面标准化

```text
FITS
→ Calibration
→ Star/PSF
→ PlateSolve
→ DR3SP Photometric
→ SNR
→ Plane→Sphere PRECISE Drizzle
→ IVOA HiPS
```

Phase1正式产物：

- signal Image HiPS；
- support Image HiPS；
- SNR Catalogue HiPS；
- provenance/manifest。

HISS 已 DEPRECATED，仅 legacy validation。

### Phase2 — 球面马赛克建模、排异与叠加

Phase2 不再使用 HICS 作为正式设计。

```text
Phase1 HiPS × N
→ 最大 coverage union
→ union 内稀疏光度控制点
→ ONE UnifiedPhotometricModel
→ 动态内存工作块
→ 输入帧校准到统一模型
→ iterative rejection
→ SNR/support/quality weighted integration
→ IVOA HiPS Mosaic
```

核心创新：

> 在梯度形状与 SNR 定义解耦的前提下，使用 SNR/uncertainty 作为控制点可信度，
> 从稀疏球面光度控制点联合建立统一光度模型；低 SNR 数据不得把高 SNR 数据拉偏。

模型可以：

- sparse 持久化并在线求值；
- dense materialize 后写临时缓存；
- 两者必须数值等价。

### Phase3 — 球面到平面产品

从最终球面 HiPS/内部球面数据选区，经 Sphere→Plane PRECISE 路径输出二维产品。

## 当前状态

```text
PHASE1_CODE_FREEZE = PASS
HIPS_PRODUCTION = PASS
PHASE1_DATASET_DOMAIN = WAITING_T1
HISS = DEPRECATED

ACR = MERGED_TO_MAIN

PHASE2 = IMPLEMENTATION
```

Phase2详情见：

- `Phase2_Architecture`
- `Phase2_Unified_Photometric_Model`
- `Phase2_Block_Integration`
- `Phase2_Rejection`
- `Phase2_Validation`
