# Stage1 HISS Browser检查

Browser用于检查Stage1 HISS，不承担Stage2。

必须能够按需查看：

- signal；
- support；
- 稀疏SNR控制点；
- 元数据；
- no-data；
- ICRS坐标；
- Tile边界；
- 数值查询。

## 性能与正确性

- 首次打开不得加载整份HISS；
- 根据Tile目录进行空间读取；
- 不得把tile_nside硬编码为64；
- 必须支持合法的16、64、128以及高NSIDE下大于64的tile_nside；
- 支持RA 0/360跨越和极区；
- 数值查询必须与Reader一致；
- BITMAP/SPARSE查询不得混淆紧凑索引和展开索引。

## LOD语义

signal是累计通量：

- 降分辨率聚合时应求和；
- 若显示表面亮度或平均值，必须作为独立显示变换明确标注；
- support单独按面积语义聚合；
- 不允许用简单平均signal冒充原始物理语义。
