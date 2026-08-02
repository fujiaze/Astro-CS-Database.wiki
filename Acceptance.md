# Phase1验收

所有正式证据必须来自同一个 `main` HEAD。

## PRECISE

固定矩阵至少覆盖：0.1″、1″、10″、1′、1°；pixfrac 0.1、0.25、0.5、1.0；赤道、中纬、近极、极点附近、RA跨0、HEALPix base-face和Tile边界；TAN、旋转/剪切CD和代表性SIP；相切、跨多个像素和跨Tile场景。

记录drop_area_reference、drop_area_computed、raw_sum_overlap、raw_area_abs/rel_err、candidate false negatives/positives、normalization_factor和post-normalization flux error。

硬门：解析/独立参考相对误差目标 `<1e-10`；候选false negatives为0；无崩溃、NaN、Inf；不得缩减矩阵或降低阈值。

## HISS

FULL/BITMAP/SPARSE全部roundtrip；float32 signal位级一致；support和occupancy一致；SNR和metadata一致；RAW及已实现codec完整往返；未知必需拒绝、未知可选跳过；损坏、截断、校验失败、原子替换和大于2GiB寻址通过。

## 真实Phase1

使用T1–T4代表性真实数据及银心三片完成完整链。未经当前明确授权，不运行完整710帧回归。

## 性能

功能闭合后才做剖析，不自动优化。报告各阶段wall/CPU、峰值RSS、I/O、Drizzle细分、HISS读写和Browser随机Tile。
