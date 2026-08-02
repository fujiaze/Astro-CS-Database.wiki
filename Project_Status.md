# Project Status

| 模块 | 状态 | 说明 |
|---|---|---|
| Stage1科学设计 | FROZEN_DESIGN | 以本Wiki为唯一权威 |
| 校准三路径 | FROZEN_DESIGN | 最优Dark失败明确诊断并自动回退曝光比例 |
| PlateSolve/PSF复用 | FROZEN_DESIGN | 星点检测一次并复用 |
| Gaia测光 | FROZEN_DESIGN | Drizzle前应用，HISS保存统一相对测光累计通量 |
| NSIDE/NESTED | CANDIDATE_PENDING_REVIEW | R08从main重建候选(3D切向量Jacobian+9点采样)，18/18测试通过；待独立参考和真实WCS验证 |
| PRECISE Drizzle | EXPERIMENT_PENDING_REVIEW | R08独立实验分支修复：根因是WCS边细分收敛条件错误（平面中点≠球面中点），改为大圆弧平面偏差检验；max closure从5.02e-9降至8.31e-13<1e-10；待全矩阵验证 |
| FAST Drizzle v1 | EXPERIMENT_FAILED | 高NSIDE慢5–17%，低NSIDE面积误差9.35%、通量误差12.13%，禁止接生产 |
| FAST Drizzle v2 | EXPERIMENT_INITIAL | R08实现COMMON_EXACT+PRECISE_FALLBACK路径；高NSIDE精度<0.15%加速1.5x；低NSIDE仍需CACHED_APPROX；参数未冻结 |
| HISS容器设计 | FROZEN_DESIGN | 前置Header和独立attachment子块 |
| HISS实现 | CANDIDATE_PENDING_REVIEW | R08从main移植I/O安全修复(88aff60)；待全库构建、roundtrip和故障注入验证 |
| Browser | IMPLEMENTED_UNREVIEWED | 待正式HISS端到端验证 |
| Stage2 | OUT_OF_SCOPE | 后续按最终Stage1/HISS标准修改 |
| ACR | INDEPENDENT_BRANCH | 与本工作线严格隔离；R08期间未checkout/读取/构建/修改 |

## main合并状态

`experiment/fast-drizzle-r06`禁止整体合并main。R08创建以下分支：
- `integration/stage1-nonfast-r08`（从main，HISS/入口/NSIDE候选，3个commits）
- `experiment/precise-r08`（从main，PRECISE <1e-10修复，1个commit）
- `experiment/fast-v2-r08`（从precise-r08，FAST v2实验，1个commit）

所有分支均未合并main，待用户审核授权。

## R08 执行结果

### 非 FAST 候选（integration/stage1-nonfast-r08）
- HISS I/O 安全修复（88aff60）：fflush/fclose失败处理+溢出检查+统一清理
- 入口硬校验（912af3b）：pixfrac/RING/多通道拒绝
- 自动 NSIDE（e48bd60）：3D切向量Jacobian+9点采样，18/18测试通过

### PRECISE 闭合修复（experiment/precise-r08）
- 根因：WCS边细分收敛条件检查"平面中点vs球面中点"，但gnomonic投影平面中点≠球面中点
- 修复：改为检查WCS中点是否在(p0,p1)大圆弧平面上（偏差~5.5e-17 rad）
- 结果：max closure从5.020e-9降至8.308e-13，满足<1e-10
- 完全包含分支用解析面积π/(3·NSIDE²)

### FAST v2 实验（experiment/fast-v2-r08）
- 实现COMMON_EXACT（切平面2D裁剪）和PRECISE_FALLBACK（极区回退）
- 高NSIDE精度<0.15%，加速1.5x；低NSIDE仍需CACHED_APPROX路径
- 路径分布：COMMON_EXACT 91.48%，PRECISE_FALLBACK 8.52%
