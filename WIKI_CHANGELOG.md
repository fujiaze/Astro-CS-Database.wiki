# Wiki Changelog

## R08 执行结果 (2026-08-02)

### Project_Status.md
- PRECISE: BLOCKED_NOT_ACCEPTED → EXPERIMENT_PENDING_REVIEW
  - 根因：WCS边细分收敛条件错误（gnomonic平面中点≠球面中点）
  - 修复：大圆弧平面偏差检验；max closure 5.02e-9→8.31e-13
- FAST v2: PLANNED_EXPERIMENT → EXPERIMENT_INITIAL
  - COMMON_EXACT+PRECISE_FALLBACK路径实现
  - 高NSIDE精度<0.15%加速1.5x；低NSIDE待CACHED_APPROX
- HISS: 新增候选commit 88aff60
- NSIDE: 新增候选commit e48bd60，18/18测试通过
- 新增R08执行结果章节和分支列表

### WIKI_CHANGELOG.md
- 更新为记录R08执行结果

### WIKI_SYNC_STATUS.md
- 更新为SYNCED

## R08 控制包基线 (2026-08-02)

- 纠正R07中"PRECISE已修复"和"候选零漏选"的未审核结论。
- 将FAST_GNOMONIC_2D标为失败实验。
- 明确禁止整体合并R07实验分支。
- 增加非FAST干净候选分支和FAST v2实验方向。
- 保持ACR严格隔离。
- 记录R07 FAST报告HEALPix尺度表错误及ACR隔离证据不足。
