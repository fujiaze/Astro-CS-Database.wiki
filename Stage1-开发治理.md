# Stage1开发治理

## 1. Wiki唯一权威

设计、状态和未决事项只以Wiki为准。Agent不得通过源码注释、旧报告或旧控制包改变已冻结语义。

## 2. 分支

- PRECISE/HISS修复使用非main修复分支；
- FAST使用独立实验分支；
- 本轮禁止合并main；
- 禁止修改Stage2；
- 禁止运行710帧大型回归。

## 3. 连续执行与自制工具

每次任务开始必须：

1. 查找仓库已有工程工具，至少检查`source/tools/astro_toolkit.py`和README；
2. 运行最小自检并记录工具路径、版本、帮助、示例配置、返回码和日志；
3. 在已授权范围内优先用该工具执行批量Git、构建、测试、Orchestrator、哈希、文件操作和日志收集；
4. 每个外部进程必须声明`timeout_sec`；
5. 工具缺少必要操作时，在原工具上补充、测试和记录，不散落一次性无超时脚本；
6. 工具仅用于减少重复中断，不得绕过未授权操作、安全边界或本包禁止事项。

在授权范围内一次调用连续完成Wiki、修复、测试、实验和交付，不在普通阶段停下。

## 4. 决策权限

Agent不得决定科学语义。未决工程项只能显式配置、C++实验、保存原始证据、进入Decision Queue，等待用户与审核助手确认。

## 5. 状态标记

允许：`FROZEN_DESIGN`、`NOT_IMPLEMENTED`、`IMPLEMENTED_UNREVIEWED`、`EXPERIMENTAL`、`REVIEW_REJECTED`、`REVIEW_ACCEPTED`。Agent不得自行写`REVIEW_ACCEPTED`。
