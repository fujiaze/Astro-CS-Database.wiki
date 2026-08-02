# PRECISE HEALPix Drizzle

## Signal语义

\[
F_p=\sum_j L_j\frac{a_{jp}}{A_{j,\mathrm{drop}}}
\]

其中 \(L_j\) 是已完成测光校准的源像素总信号，\(A_{j,\mathrm{drop}}\) 是pixfrac后drop球面面积，\(a_{jp}\) 是drop与目标HEALPix像素的真实重叠面积。未被有效域截断时，一个源像素全部输出贡献和必须恢复 \(L_j\)。

## Support

\[
S_p=\frac{\sum_j a_{jp}}{A_p}
\]

只表示单帧几何覆盖比例，合法范围0～1。仅浮点误差级超限可钳制；明显超限必须报错。

内部使用float64几何与累加，最终signal为float32，support为 `round(255S)` 的uint8。

## pixfrac

\[
0<\mathrm{pixfrac}\le1
\]

以源像素中心缩小footprint；线性尺度乘pixfrac，面积乘pixfrac²，总信号不变。

## PRECISE要求

完整WCS/SIP；源边界和真实HEALPix曲边的尺度相关自适应细分；球面重叠；候选集合必须独立证明零漏选；不能用归一化后通量掩盖原始面积不闭合；不使用fast-math改变科学结果；固定测试矩阵不得缩减。

FAST不属于当前生产路径。
