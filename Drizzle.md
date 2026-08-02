# Drizzle

## 冻结共同语义

- `0 < pixfrac <= 1`；
- 标准drop：线性尺寸乘pixfrac、面积乘pixfrac²，源像素总信号不变；
- 完整WCS/SIP映射到球面；
- signal为累计通量 `Fp = Σ Lj*a_jp/A_j_drop`；
- support为几何覆盖 `Sp = Σa_jp/A_p`，存储为uint8；
- 几何与累计使用float64，最终signal float32；
- NESTED和已冻结NSIDE语义不因FAST/PRECISE改变。

## PRECISE

PRECISE是科学参考，当前实现未通过审核。必须满足：

- 原始面积和通量闭合相对误差 `<1e-10`；
- 独立集合参考证明候选false negative为0；
- 源曲边和HEALPix曲边按尺度相关误差预算自适应逼近；
- 不得用最终归一化掩盖原始几何误差；
- 不得把失败降级为Known Limitation后计作通过。

R07结果最大通量误差2.92e-5、面积误差5.60e-5，故仍为BLOCKED。

## FAST v1

`FAST_GNOMONIC_2D`实验失败：高NSIDE无速度优势，低NSIDE误差不可接受。禁止接入生产或设为默认。

## FAST v2方向

继续保留FAST/PRECISE双模式产品方向，但FAST v2只允许在独立C++实验中开发：

- 块级WCS/SIP近似与误差界；
- HEALPix Tile几何和权重模板缓存；
- 常见候选拓扑专用路径；
- 保守候选查询；
- 病态场景自动回退PRECISE；
- 报告归一化前几何误差和最终科学误差。

具体算法、参数和默认状态均未冻结。
