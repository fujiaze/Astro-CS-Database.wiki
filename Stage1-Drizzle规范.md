# Stage1 HEALPix Drizzle规范

## 1. 输出网格

- HEALPix ordering固定为NESTED；
- 天球坐标系固定为ICRS；
- `ipix`和`NSIDE`直接定义天球位置；
- HISS不保存原始图像完整WCS/SIP；
- WCS/SIP只在Stage1内部用于源像素到球面的映射。

## 2. NSIDE

### 显式NSIDE

用户明确给出合法NSIDE时：

- CLI直接采用；
- 不警告；
- 不修改；
- 不因性能降低。

### 自动NSIDE

未提供时：

1. 用最终WCS/SIP局部Jacobian计算实际局部像素尺度；
2. 覆盖整个有效视场；
3. 使用自适应细分，而不是固定5点或9×9采样；
4. 对尺度梯度大的区域递归细分，直到结果收敛；
5. 选择最小的二次幂NSIDE，使HEALPix像素不粗于最细输入尺度。

支持范围必须覆盖约0.1″到1°输入；0.1″输入可能需要`NSIDE=2^22`。

## 3. pixfrac

合法范围：

\[
0<\mathrm{pixfrac}\le1
\]

标准drop语义：

- 以源像素中心缩小；
- 线性尺寸乘pixfrac；
- 面积乘pixfrac²；
- 源像素总信号不变；
- drop内面密度按1/pixfrac²增加。

非法pixfrac必须硬报错，不允许切换成点采样。

## 4. signal

源像素 \(j\) 对目标像素 \(p\) 的贡献：

\[
F_p=\sum_j L_j\frac{a_{jp}}{A_{j,\mathrm{drop}}}
\]

其中：

- \(L_j\) 是已完成Gaia测光校准的源像素总通量；
- \(a_{jp}\) 是真实球面重叠面积；
- \(A_{j,\mathrm{drop}}\) 是drop球面面积。

HISS signal直接保存累计通量，不得再除以support或面积。

任何SNR、曝光或质量权重不得乘入Stage1 signal。有效性掩膜只能决定是否跳过该源像素。

每个未被有效域截断的源drop必须满足：

\[
\sum_p F_{jp}=L_j
\]

## 5. support

\[
S_p=\frac{\sum_j a_{jp}}{A_p}
\]

- 仅表示单帧几何覆盖；
- 与SNR、曝光、测光比例和Stage2权重无关；
- 合法范围0到1；
- 浮点误差级超限可钳制；
- 明显超限必须报错；
- 目标像素面积非法时必须报错，不得用1.0替代；
- 写入`round(255*S)`的uint8。

## 6. PRECISE模式

PRECISE是科学参考路径，要求：

- 完整WCS/SIP；
- 官方或解析正确的HEALPix真实边界；
- 源像素曲边与HEALPix曲边进行误差受控的自适应细分；
- 真实球面相交和面积；
- 候选像素查询具有“不漏选”的保守保证；
- 不使用固定四角大圆边界、固定1-ring或经验半径常数作为正确性保证；
- 通过独立高精度参考和细分收敛测试。

固定四角、大圆菱形、固定4/8/16采样和未经证明的`1.5×pixel_resolution`缓冲都不是合格PRECISE实现。

## 7. FAST实验模式

FAST仅在独立实验分支开发，当前不得合并main。

允许近似：

- 局部边界表示；
- 局部重叠面积或kernel积分。

禁止改变：

- NSIDE、NESTED、ICRS；
- pixfrac语义；
- Gaia测光坐标；
- 累计通量语义；
- 候选像素无漏选要求；
- 每个drop的总通量守恒；
- 最终signal/support数据类型。

PRECISE是FAST的对照基线。FAST算法、网格大小、细分策略、误差上限和最终默认值均未冻结；Agent只能做C++实验并汇报。

## 8. 确定性

相同输入和参数在不同线程数下应得到：

- 相同输出，或
- 在已记录且严格受控的浮点容差内一致。

不得依赖`unordered_map`的不稳定遍历顺序形成不可复现的累加结果。合并应采用固定Tile/ipix顺序或确定性归并。
