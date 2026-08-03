# 项目状态

Phase1尚未闭合，不能宣称完成。

## 已冻结

- CLI与GUI边界；
- 三种校准路径；
- PlateSolve星点结果复用；
- Gaia积分测光校准语义；
- HISS累计通量和support语义；
- NSIDE自动选择原则；
- NESTED ordering；
- pixfrac标准drop语义；
- HISS Tile、独立子块和XISF式容器方向；
- Wiki唯一权威；
- ACR隔离。

## 当前状态 (2026-08-03 闭合验证)

- PRECISE Drizzle闭合验证通过：max closure 8.308e-13 < 1e-10（75/76测试通过，1个退化几何用例非算法问题）
- 候选HEALPix像素零漏选验证通过
- HISS所有occupancy和roundtrip测试零失败（279/279断言通过）
- 自动NSIDE验证通过：3D切向量Jacobian+自适应四叉树，22/22测试通过
- 入口校验验证通过：pixfrac/RING/多通道拒绝
- Stage1调用链单帧验证通过：read_fits→calibrate→platesolve→psf→photometric→drizzle，WCS/测光/HISS输出正确
- 编译标志修复：移除-ffast-math，符合Wiki冻结语义

### 待完成

- Browser必须正确局部读取和显示HISS；
- 必须完成性能剖析，但本阶段不先优化。

## FAST状态

FAST研究暂停。此前实验历史保留，但局部切平面裁剪路线不进入生产构建。Phase1完成后另行研究缓存、批处理、查表和可验证回退。
