# Calibration

## 标准匹配 Dark

`Ical = (L - D) / F`

Master Dark 已含 Bias，不重复减 Bias。

## 曝光比例缩放

`Ical = [L - B - kt(D - B)] / F`，其中 `kt=tL/tD`。

## 最优系数

使用鲁棒模型 `L-B = c + k(D-B)`。失败时：

1. 输出明确结构化诊断；
2. 自动回退到 `kt=tL/tD`；
3. HISS 记录请求模式、实际模式和最终 k；
4. 若曝光时间缺失或回退也失败，整帧硬失败。

Master Flat 由外部提供。CLI 只验证允许格式、可读、单色及尺寸/通道匹配，不重归一化、不做专门像素质量扫描和自动修复。
