# Stage1开发治理

## Wiki唯一权威

设计、状态和未决事项只以Wiki为准。Agent不得通过源码注释、旧报告或旧控制包改变冻结语义。

## 分支

- PRECISE修复使用非main分支；
- FAST使用独立实验分支并从已通过PRECISE提交派生；
- 禁止合并main；
- 禁止修改Stage2；
- 禁止运行710帧全量回归。

## 连续执行工具

每次任务开始必须检查并自测`source/tools/astro_toolkit.py`，记录路径、SHA、帮助、自检、配置、返回码和日志。已授权的Git、构建、测试、Orchestrator、哈希和ZIP操作优先使用该工具。所有外部进程必须显式设置`timeout_sec`。缺功能时扩展原工具，不散落临时脚本。

工具不得绕过未授权操作、main保护或安全边界。

## 连续运行

在授权范围内一次调用连续完成Wiki、修复、测试、实验和交付。普通编译/测试失败应继续修复，不阶段性停下。

## 状态权限

Agent只能标记`IMPLEMENTED_UNREVIEWED`或`EXPERIMENTAL`，不得自行标记`REVIEW_ACCEPTED`。支持范围失败必须是BLOCKER。
