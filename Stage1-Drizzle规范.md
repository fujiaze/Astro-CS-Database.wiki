# Stage1 HEALPix Drizzle规范

## 1. 固定语义

- 输出HEALPix固定NESTED、ICRS；
- `ipix+NSIDE`直接定义天球位置，HISS不保存完整输入WCS/SIP；
- pixfrac合法范围严格为`0 < pixfrac <= 1`；
- signal是已完成Gaia积分测光校准的累计相对通量；
- support是0到1的单帧几何覆盖率；
- PRECISE和FAST都不得改变NSIDE、pixfrac、测光和累计通量语义。

## 2. 自动NSIDE

正式Stage1入口必须调用同一生产实现：

1. 使用最终WCS/SIP局部Jacobian；
2. 自适应覆盖完整有效视场；
3. 找到最细局部线性像素尺度；
4. 选择最小二次幂NSIDE，使HEALPix特征尺度不粗于最细输入尺度；
5. 支持至`2^22`；
6. 不得仅由CD矩阵平均值计算；
7. 不得使用错误的`1186/NSIDE`尺度公式；HEALPix特征尺度应由像素面积公式一致计算。

显式NSIDE合法则原样接受，非法则硬报错，禁止截断或取整。

## 3. 通量与support

对源drop j：

\[
F_{jp}=L_jrac{a_{jp}}{A_{j,drop}}
\]

未被有效域截断时必须满足：

\[
\sum_pF_{jp}=L_j
\]

PRECISE不得通过事后归一化隐藏候选漏选或面积错误；必须先证明面积分割收敛。FAST可以在候选完备且误差已量化的前提下作逐drop归一化以保证总通量，但必须记录局部分配误差。

support：

\[
S_p=rac{\sum_ja_{jp}}{A_p}
\]

仅浮点误差级超1可钳制，明显超限硬报错；`A_p<=0`硬报错。

## 4. PRECISE

PRECISE是科学参考路径：

- 不使用`-ffast-math`；
- 完整WCS/SIP；
- 源像素曲边和HEALPix真实边界均采用误差受控的自适应细分；
- 候选查询有保守不漏选保证，不依赖经验`1.5×pixel_resolution`；
- 球面相交面积与独立C++参考交叉验证；
- 必须在赤道、极区、RA跨界、face边界、强SIP、0.1″到1°、小pixfrac和高NSIDE下收敛；
- 固定1/4/8/16采样只能作为初始策略，不能作为PRECISE正确性终点。

PRECISE验收前，任何FAST误差和速度结论均无效。

## 5. FAST实验

PRECISE过门后，在独立分支实现FAST。允许近似局部边界和重叠/积分，不允许漏选候选像素或改变科学语义。FAST实验必须包含完整C++源码、与PRECISE同输入同参数对照、原始结果和误差分布。Agent不得自行冻结算法、网格、误差上限或默认值。

## 6. 确定性

相同输入、不同重复次数和线程数必须得到相同结果，或在预先声明的严格浮点界限内一致。累加顺序必须固定，不得依赖`unordered_map`遍历顺序。
