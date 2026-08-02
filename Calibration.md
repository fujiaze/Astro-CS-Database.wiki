# 校准

Master Dark保留Bias/Offset。

## 标准匹配Dark

\[
I_\mathrm{cal}=\frac{L-D}{F}
\]

## 曝光比例缩放

\[
I_\mathrm{cal}=\frac{L-B-k_t(D-B)}{F},\qquad k_t=\frac{t_L}{t_D}
\]

## 最优系数

\[
L-B=c+k(D-B)
\]

使用鲁棒估计。失败时输出明确结构化诊断，并自动回退到曝光比例缩放。若曝光时间缺失或回退也不能执行，则整帧失败。

HISS记录请求模式、实际模式、最终使用的 \(k\) 和必要HISTORY说明。

## Flat契约

外部提供允许格式、单色且尺寸匹配的Master Flat。CLI不重新归一化，不做Flat内容质量预扫描，不静默修复或钳制像素。
