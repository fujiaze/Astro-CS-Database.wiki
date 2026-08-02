# AstroCS Wiki

本Wiki是AstroCS全部冻结设计、当前状态和未决事项的唯一权威来源。

## 当前范围

当前只实现和验收Stage1：

```text
单色Light → 三选一校准 → PlateSolve → 复用星点做PSF
→ Gaia BP/RP光谱积分测光校准 → 稀疏SNR控制点
→ 自动或显式NSIDE → HEALPix Drizzle → HISS
```

Stage2不参与当前工作，不得反向限制Stage1。

## R05审核结论（2026-08-01）

R05交付状态为`REVIEW_REJECTED`，不得合并main。

阻断原因：

- PRECISE在正式支持的1°/pixel、极区point场景通量误差约303305倍；
- PRECISE仍使用近似HEALPix边界、固定源边采样和经验候选缓冲；
- FAST在1°/pixel有候选漏选；
- FAST在0.1″、0.5″、1″实验中使用错误NSIDE=32768，结果不代表正式网格；
- 自动NSIDE、SNR、HISS持久化、Browser严格字段和验收统计仍需修复；
- 不能排除失败用例后声称全部通过。

## 当前状态

- Stage1科学设计：`FROZEN_DESIGN`
- HISS科学/容器设计：`FROZEN_DESIGN`
- R05 PRECISE：`REVIEW_REJECTED`
- R05 FAST：`REVIEW_REJECTED`
- R05 HISS实现：`IMPLEMENTED_UNREVIEWED`
- R05 Browser：`IMPLEMENTED_UNREVIEWED`
- Stage2：`OUT_OF_SCOPE`

R06必须先恢复完整PRECISE基线，之后才能重新实验FAST。
