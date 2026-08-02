# Stage1 HEALPix Drizzle规范

## 固定语义

- HEALPix固定NESTED、ICRS；
- `ipix+NSIDE`直接定义天球位置，HISS不保存完整输入WCS/SIP；
- `0 < pixfrac <= 1`；
- signal为已完成Gaia积分校准的累计相对通量；
- support为0—1单帧几何覆盖率；
- PRECISE和FAST都不得改变NSIDE、pixfrac、测光和累计通量语义。

## 自动NSIDE

正式实现使用完整WCS/SIP的局部切平面2×2 Jacobian，取最小奇异值并自适应搜索全有效视场的最细尺度。选择最小二次幂NSIDE，使：

\[
\sqrt{\pi/(3NSIDE^2)}
\]

不粗于该尺度。

基准：0.1″→2^22，0.5″→2^19，1″→2^18，10″→2^15，60″→2^12，1°→2^6。

显式合法NSIDE原样接受；非法硬报错；不得因性能降低。

## PRECISE

PRECISE是科学参考路径：

- float64几何/累加，禁止`-ffast-math`；
- 官方或误差受控的真实HEALPix边界；
- 完整WCS/SIP源像素曲边自适应细分；
- 数值稳定的球面面积；
- 保守、可证明不漏选的候选查询；
- 0.1″—1°、赤道、极区、RA跨界、face边界、强SIP全部零失败；
- 不得把固定四角大圆、固定1/4/8采样或经验1.5缓冲作为最终精确算法；
- 不得排除失败场景。

## 通量与support

\[
F_p=\sum_j L_j a_{jp}/A_{j,drop}
\]

PRECISE必须先证明面积分割和候选完备，不能用归一化掩盖错误。只有舍入级残差才允许最终修正。

\[
S_p=\sum_j a_{jp}/A_p
\]

仅舍入级超1可钳制，明显超限硬失败。

## FAST

FAST只允许近似局部边界/重叠积分，不允许候选漏选、改变网格或改变科学语义。FAST在独立C++实验分支开发；PRECISE通过前不运行；参数和是否默认使用均未冻结。
