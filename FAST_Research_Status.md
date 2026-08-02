# FAST Drizzle研究状态

FAST暂停，不进入本轮Phase1生产代码。旧FAST分支在历史归并后删除，commit通过main的merge祖先链继续可追溯。

已知：局部gnomonic平面裁剪路线在高NSIDE没有明显减少主要计算，在低NSIDE大像素场景球面误差过大，不适合作为正式主路线。

未来只在Phase1闭合后研究块级WCS/SIP复用、HEALPix几何缓存、Tile批处理、子像素相位/权重LUT、常见拓扑专用路径、SIMD/GPU和可验证PRECISE回退。
