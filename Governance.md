# 工程治理

## Wiki唯一权威

已冻结科学语义、接口、数据格式和当前状态只在 Wiki 中维护。每次交付必须包含完整最新 Wiki 快照。本地 Wiki 与在线 Wiki 应保持同步；无法访问时标记 `NOT_SYNCED` 并给出待同步清单。

## Git治理

本轮将历史收敛到 `main`，以后不再建立编号化 Stage1 分支。旧分支删除前必须证明tip已通过正式merge成为main祖先；FAST/失败实验必须使用ours merge，不改变生产文件树；必须保存commit分类、merge证据和前后引用；ACR ref不得变化。

禁止改写历史、force push和删除无法证明已被主线保留的分支。

## Agent连续执行工具

每轮开始必须检查并优先使用 `source/tools/astro_toolkit.py`。至少执行help/version、自检、Git引用快照、带`timeout_sec`的外部命令、结构化日志、文件哈希、测试和Orchestrator运行。缺少功能时扩展现有工具，不得散落临时脚本；工具不能绕过权限和门禁。
