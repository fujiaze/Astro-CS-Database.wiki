# Project Status

## 当前状态

| 模块 | 状态 |
|---|---|
| Stage1科学设计 | FROZEN_DESIGN |
| 校准三路径 | FROZEN_DESIGN |
| Gaia积分测光语义 | FROZEN_DESIGN |
| HISS科学语义 | FROZEN_DESIGN |
| HISS容器实现 | IMPLEMENTED_UNREVIEWED |
| PRECISE球面Drizzle | IMPLEMENTED_UNREVIEWED |
| 自动NSIDE | IMPLEMENTED_UNREVIEWED |
| HISS Browser | IMPLEMENTED_UNREVIEWED |
| FAST Drizzle | EXPERIMENTAL (experiment/fast-drizzle-r01) |
| Stage2 | OUT_OF_SCOPE |

## R04 修复状态 (2026-08-01)

### 修复分支: stage1/precise-hiss-repair-r04

已完成的 BLOCKER 修复:
- R04-B03: 多通道硬拒绝 (drizzle_engine.cpp)
- R04-B05: 自适应NSIDE四叉树采样 (drizzle_engine.cpp)
- R04-B10: signal去除非几何权重 (drizzle_engine.cpp)
- R04-B12: occupancy自动选择 (hiss_writer.cpp)
- R04-B13: RAW回退 (hiss_writer.cpp)
- R04-B14: 固定小端序签名与Header (hiss_format.h, hiss_writer.cpp)
- R04-B16: Reader严格校验 (hiss_reader.cpp)
- R04-B18: SNR子块排序去重 (hiss_writer.cpp, hiss_reader.cpp)
- R04-B19: Browser动态tile_nside (browser_backend.cpp)
- R04-B20: Browser signal求和LOD (browser_backend.cpp)

### 测试门: PASS (10/10 零失败)

| 测试 | 结果 |
|------|------|
| test_tile_model | 67/67 |
| test_checksum | 49/49 |
| test_transform | 100/100 |
| test_query_pixel | 全通过 |
| test_snr_unknown_block | 37/37 |
| test_writer_integration | 全通过 |
| test_wph_cli_browser | 全通过 |
| test_spherical_overlap | 全通过 |
| test_photometry_apply | 全通过 |
| test_nside_pixfrac | 全通过 |

### FAST 实验分支: experiment/fast-drizzle-r01

- 288 用例 (6 像素尺度 × 4 pixfrac × 6 天区 × 2 图案)
- 候选召回率: 100% (零漏选)
- 加速比: ~1.0x (FAST 复用 PRECISE 球面多边形构建, 未实现净加速)
- 不合并 main, 待审查

## 审核状态

本轮交付尚未审核。所有修复标记为 IMPLEMENTED_UNREVIEWED, 不得标记 REVIEW_ACCEPTED。
在 ChatGPT 审核通过前, 不得合并 main。

## 下一步

1. 提交完整 Phase1 源码、Wiki 和原始证据；
2. 由 ChatGPT 审核；
3. 审核通过后另发 main 合并控制包。
