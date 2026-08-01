# Wiki 变更日志 (R04 修复, 2026-08-01)

## 修改

- Project_Status.md: 更新模块状态 (REVIEW_REJECTED → IMPLEMENTED_UNREVIEWED), 新增 R04 修复状态和测试门结果, 新增 FAST 实验摘要
- Stage1-待确认事项.md: 新增 DQ-001~DQ-012 编号, 添加 FAST 实验结果摘要, 明确需要确认者

## 新增

- WIKI_SYNC_STATUS.md: Wiki 同步状态
- WIKI_CHANGELOG.md: 本文件

## 当前状态变化

| 模块 | 旧状态 | 新状态 |
|------|--------|--------|
| HISS容器实现 | REVIEW_REJECTED | IMPLEMENTED_UNREVIEWED |
| PRECISE球面Drizzle | REVIEW_REJECTED | IMPLEMENTED_UNREVIEWED |
| 自动NSIDE | REVIEW_REJECTED | IMPLEMENTED_UNREVIEWED |
| HISS Browser | IMPLEMENTED_UNREVIEWED / 存在阻断 | IMPLEMENTED_UNREVIEWED |
| FAST Drizzle | NOT_IMPLEMENTED / EXPERIMENT_PLANNED | EXPERIMENTAL |

## 未决项变化

- 新增 DQ-001~DQ-006: HISS 工程参数 (codec/transform/压缩/checksum/tie-break/线程)
- 新增 DQ-007~DQ-008: PRECISE 实现参数 (容差/独立参考)
- 新增 DQ-009~DQ-012: FAST Drizzle 参数 (算法/近似/误差/加速比)
- 所有参数标记为 UNFROZEN, 待用户与 ChatGPT 审核后冻结

## 2026-08-01 R05审核更新
- R04交付标记REVIEW_REJECTED。
- PRECISE通量基线失败，FAST实验失效。
- 增加正式自动NSIDE、PRECISE、HISS三长度/科学TLV、完整测试和astro_toolkit规则。
