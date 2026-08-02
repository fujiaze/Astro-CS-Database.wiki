# Drizzle

## 共同语义

- `0 < pixfrac <= 1`。
- 标准 drop：线性尺寸乘 pixfrac，面积乘 pixfrac²，源像素总信号不变。
- 完整 WCS/SIP 映射到球面。
- HISS signal 为累计通量：`Fp = Σ Lj * a_jp / A_j_drop`。
- support 为几何覆盖比例：`Sp = Σ a_jp / Ap`，最终 uint8 `round(255*S)`。
- 坐标、边界、面积和累加使用 float64；最终 signal float32。

## PRECISE

PRECISE 是科学参考。对于未被有效域截断的每个 drop：

- 候选集必须包含所有真实相交 HEALPix 像素；
- `Σ a_jp` 必须在明确误差门内等于 `A_j_drop`；
- 不允许把 5–12% 误差称为球面固有效应；
- 不能通过放宽测试、跳过极区或标记 Known Limitation 通过验收；
- 源 WCS 曲边和 HEALPix 曲边必须按误差收敛自适应逼近，不能使用与输出尺度无关的固定绝对阈值作为最终方案。

## FAST

产品方向冻结为 FAST/PRECISE 两模式，最终默认 FAST，但在审核通过前 FAST 仅是实验分支。

FAST 只允许近似局部边界和重叠积分；不得改变 NSIDE、NESTED、pixfrac、累计通量、support 和 Gaia 测光语义。候选查询不得漏选。每个 drop 需要报告归一化前闭合误差，并保证最终通量守恒。具体算法、参数和误差门需 C++ 实验后由用户批准。
