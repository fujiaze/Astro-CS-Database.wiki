# Stage1 待确认事项

本页只记录尚未由用户最终确认的细节。Agent 不得将其自行转为已冻结。

## HISS

1. signal/support 的精确 Drizzle 归一化公式；
2. HEALPix Tile 层级和目标未压缩块大小；
3. Codec：
   - byte-shuffle + LZ4；
   - byte-shuffle + Zstandard 低等级；
4. Tile checksum 算法；
5. Metadata 物理编码；
6. schema fingerprint 的生成方式。

## ~~暗场优化~~（已冻结）

k = t_light / t_dark，从 FITS 头 EXPTIME 读取。详见 Stage1-校准规范 §6。

## Drizzle

1. 输入像素值的最终物理语义；
2. footprint 与 output pixel 的面积归一化；
3. pixfrac 的精确定义；
4. support 的单位与归一化；
5. 守恒量和正式误差门限。

## 说明

其余内容，尤其以下事项，已经冻结：

- Stage1 only；
- 单色输入；
- GUI负责分组和警报；
- 只使用已有 Master；
- 无 Overscan/裁切/CFA/Master 制作；
- 标准公式 \((L-D)/F\)；
- 暗场优化公式 \([L-B-k(D-B)]/F\)；
- 暗场优化系数 k = t_light / t_dark（**已冻结**）；
- signal float32；
- support float32；
- SNR控制点 float32；
- 自动 NSIDE 1–2×过采样；
- 显式 NSIDE 默认接受；
- Drizzle 不允许低精度近似；
- 功能完成后先做性能分析；
- 710 必须由用户明确批准。
