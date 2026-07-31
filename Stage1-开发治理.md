# Stage1开发治理

## 1. 分支

- PRECISE/HISS修复在非main修复分支进行；
- FAST在独立实验分支进行；
- 本轮禁止合并main；
- Stage2不得修改；
- 未授权不得运行710帧大型回归。

## 2. 连续执行

在已授权范围内，Agent应一次调用连续完成：

- Wiki同步；
- 代码修复；
- 测试；
- C++实验；
- 报告；
- 交付。

不得在普通阶段中途停止。

## 3. 科学语义与工程选择

Agent不得决定科学语义。

可实验的工程项必须：

1. 保持显式配置；
2. 运行C++实验；
3. 保存原始证据；
4. 写入Decision Queue；
5. 等待用户和助手审核。

## 4. 状态标记

Wiki只允许以下实现状态：

- `FROZEN_DESIGN`
- `IMPLEMENTED_UNREVIEWED`
- `REVIEW_REJECTED`
- `REVIEW_ACCEPTED`
- `EXPERIMENTAL`
- `NOT_IMPLEMENTED`

Agent不得自行写`REVIEW_ACCEPTED`。
