# AstroCS Wiki

本Wiki是AstroCS全部冻结设计、当前状态和未决事项的唯一权威来源。

## 当前范围

当前只实现和验收Stage1：

```text
单色Light → 三选一校准 → PlateSolve → 复用星点做PSF
→ Gaia BP/RP光谱积分测光校准 → 稀疏SNR控制点
→ 自动或显式NSIDE → HEALPix Drizzle → HISS
```

Stage2不参与本轮，不得反向限制Stage1。

## R04审核结论（2026-08-01）

R04交付状态为`REVIEW_REJECTED`，不得合并main。

核心原因：

- R04实验中PRECISE通量相对误差中位数约33.239，即约3324%，最大约1.11×10^13，不能作为FAST参考；
- FAST实验源码缺失关键`benchmark_precise_fast.cpp`和`fast_overlap.cpp`，无法复建和完整审查；
- 正式Orchestrator自动NSIDE仍使用错误常数和仅CD矩阵路径，没有调用完整WCS/SIP自适应实现；
- PRECISE几何仍依赖固定采样与经验候选缓冲，不满足误差受控和不漏选要求；
- 交付的测试、报告和源码存在旧版本冲突，不能证明完整Stage1零失败。

## 当前实现状态

- Stage1科学设计：`FROZEN_DESIGN`
- HISS科学/容器设计：`FROZEN_DESIGN`
- HISS当前实现：`REVIEW_REJECTED`
- PRECISE Drizzle当前实现：`REVIEW_REJECTED`
- 自动NSIDE正式链路：`REVIEW_REJECTED`
- Browser当前实现：`IMPLEMENTED_UNREVIEWED`
- FAST Drizzle R04实验：`REVIEW_REJECTED`
- Stage2：`OUT_OF_SCOPE`

R05必须先恢复PRECISE科学基线，验收通过后才允许重新解释FAST实验。

## Wiki治理

- 已冻结内容只写在Wiki；
- Agent每次先更新本地Wiki，再执行代码；
- 每次交付完整最新Wiki并证明与在线Wiki一致；
- 控制包、报告和源码注释不得成为并列规范；
- Agent不得自行标记`REVIEW_ACCEPTED`。
