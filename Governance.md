# Governance

- Wiki 是唯一权威设计源；每次交付必须包含完整最新本地 Wiki，并与在线 Wiki 同步或明确 NOT_SYNCED。
- Agent 不得伪造用户确认，不得把实验推荐写成冻结结论。
- 未经审核的实现状态只能标记 `IMPLEMENTED_UNREVIEWED` 或 `EXPERIMENTAL`。
- 每次工程包只包含最新规范；旧冲突页面删除、替换或归档，不得并列。
- Agent 交付完整最新 Phase1 源码快照，不含 Git 历史、旧源码、构建产物和缓存，同时附本轮 diff 作为辅助证据。
- 外部进程必须设置超时；优先使用仓库自制工具并交付配置和结构化日志。
