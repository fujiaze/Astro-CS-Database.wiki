# Project Status

| 模块 | 状态 | 说明 |
|---|---|---|
| Stage1科学设计 | FROZEN_DESIGN | 以本Wiki为唯一权威 |
| 校准三路径 | FROZEN_DESIGN | 最优Dark失败明确诊断并自动回退曝光比例 |
| PlateSolve/PSF复用 | FROZEN_DESIGN | 星点检测一次并复用 |
| Gaia测光 | FROZEN_DESIGN | Drizzle前应用，HISS保存统一相对测光累计通量 |
| NSIDE/NESTED | CANDIDATE_PENDING_REVIEW | R07有改进候选，但未完成独立参考和真实WCS验证 |
| PRECISE Drizzle | BLOCKED_NOT_ACCEPTED | R07最大通量误差2.92e-5、面积闭合5.60e-5，未达到<1e-10门槛；候选零漏选未证明 |
| FAST Drizzle v1 | EXPERIMENT_FAILED | 高NSIDE慢5–17%，低NSIDE面积误差9.35%、通量误差12.13%，禁止接生产 |
| FAST Drizzle v2 | PLANNED_EXPERIMENT | 块级WCS近似、模板/LUT、专用常见拓扑和PRECISE回退；参数未冻结 |
| HISS容器设计 | FROZEN_DESIGN | 前置Header和独立attachment子块 |
| HISS实现 | CANDIDATE_PENDING_REVIEW | I/O安全修复方向合理，待独立roundtrip和故障注入后决定 |
| Browser | IMPLEMENTED_UNREVIEWED | 待正式HISS端到端验证 |
| Stage2 | OUT_OF_SCOPE | 后续按最终Stage1/HISS标准修改 |
| ACR | INDEPENDENT_BRANCH | 与本工作线严格隔离 |

## main合并状态

`experiment/fast-drizzle-r06`禁止整体合并main。所有非FAST候选必须从main创建干净集成分支逐项验证，审核通过后另行授权。
