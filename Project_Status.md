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

## 当前阻断

- PRECISE Drizzle必须在完整尺度和天区矩阵中闭合；
- 候选HEALPix像素必须独立证明零漏选；
- HISS所有occupancy和roundtrip测试必须零失败；
- 自动NSIDE必须通过真实WCS/SIP验证；
- 标准Stage1链必须在真实数据上端到端成功；
- Browser必须正确局部读取和显示HISS；
- 必须完成性能剖析，但本阶段不先优化。

## FAST状态

FAST研究暂停。此前实验历史保留，但局部切平面裁剪路线不进入生产构建。Phase1完成后另行研究缓存、批处理、查表和可验证回退。
