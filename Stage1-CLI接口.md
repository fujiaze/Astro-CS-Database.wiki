# Stage1 CLI 接口

## 状态

**范围已冻结；具体参数名可在实现前统一。**

## 1. 设计原则

CLI 是底层运算接口：

- 参数显式；
- 默认少；
- 无交互；
- 无软警报；
- 确定性；
- 错误码稳定；
- 适合 GUI 调用。

## 2. 标准校准模式

概念接口：

```text
astrocs stage1
  --light <path>
  --master-dark <path>
  --master-flat <path>
  --calibration-mode standard
  --output <path>
  [--nside <power-of-two>]
```

数学公式：

\[
(L-D)/F
\]

Master Bias 在标准模式中不是必需参数。

## 3. 暗场优化模式

概念接口：

```text
astrocs stage1
  --light <path>
  --master-bias <path>
  --master-dark <path>
  --master-flat <path>
  --calibration-mode dark-optimization
  --output <path>
  [--nside <power-of-two>]
```

数学公式：

\[
[L-B-k(D-B)]/F
\]

## 4. 不进入 CLI 的逻辑

CLI 不执行：

- 文件搜索；
- 自动匹配；
- 分组；
- session/date；
- 设备判断；
- GUI 警报；
- Master 生成；
- 裁切；
- Overscan；
- CFA；
- 自动切换校准模式；
- 自动接受或拒绝欠采样。

## 5. 硬错误

CLI 必须检查：

- 文件可读；
- 图像为单通道；
- 尺寸兼容；
- 必需 Master 存在；
- Master 数据有限；
- Flat 可除；
- NSIDE 合法；
- WCS/PlateSolve 可用；
- 暗场优化可求解；
- HISS 可原子写入。

CLI 返回：

- 稳定错误码；
- 机器可读错误字段；
- 简短人类说明；
- 不静默降级。

## 6. 事件输出

GUI 只需要接收：

- job_started；
- stage_started；
- stage_progress；
- stage_completed；
- warning_record（仅算法事实，不是用户决策警报）；
- error；
- job_completed。

像素和 Tile 数据不通过 JSON 输出。
