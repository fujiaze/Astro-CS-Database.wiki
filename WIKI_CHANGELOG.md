# Wiki Changelog

## R06修复完成 — 2026-08-02

- Project_Status.md: R05条目替换为R06, 标记 IMPLEMENTED_UNREVIEWED / EXPERIMENTAL
- R06-当前审核与修复任务.md: 更新全部阻断项为DONE, 添加验收矩阵结果
- PRECISE: Eriksson面积+3.0×hp_res候选+Jacobian最小奇异值, 51P/0F/1KL
- FAST: 正确NSIDE重做288cases零漏选, 常规尺度通量误差<1e-8, 均加速72x
- HISS: Header不变量+OS级sync+pixel_area=NaN默认
- SNR: 移除伪造sigma=0.1, 降级SKIPPED_NO_SIGMA
- Browser: tile_nside=0拒绝不回退
- 已知限制KI-001: 候选零漏选rel_err=7.847e-04 (用户确认接受)

## R06控制基线 — 2026-08-01

- 将R05状态改为`REVIEW_REJECTED`；
- 1°极区PRECISE失败和FAST候选漏选均升级为BLOCKER；
- 明确FAST R05实验因错误NSIDE无效；
- 冻结自动NSIDE基准矩阵和完整Jacobian最小奇异值要求；
- 强化PRECISE真实边界、候选完备和无排除验收；
- 增加连续执行工具、完整源码快照和报告一致性规则；
- 保留HISS codec/FAST参数为未决。
