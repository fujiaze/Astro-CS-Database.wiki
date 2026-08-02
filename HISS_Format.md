# HISS Format

- 单体容器：固定签名块、文件前部完整二进制 TLV Header、后续独立 attachment 子块。
- Header 是唯一权威目录；无 Footer、Checkpoint 和断点续写。
- 写入使用临时子块池与 `.partial`，完整同步后原子替换。
- 每个 Tile 是 NESTED 父像素；层级自适应：每 Tile 最多 `4^9=262144` 叶像素，Tile NSIDE 不低于16。
- occupancy 支持 FULL、BITMAP、SPARSE LIST；FULL 仅允许100%叶像素有效。
- Tile 子块至少有 occupancy、signal、support，可扩展 SNR 等可选块。
- 每个子块独立声明 type、required/optional、offset、stored/transform/decoded 长度、codec_id、transform_id 和 checksum。
- 必须支持 RAW；具体 codec、transform、阈值只通过 C++ 实验汇报，不由 Agent 自行冻结。
- signal float32，support uint8，SNR 控制点为 `local_ipix:uint32 + snr:float32`，估计器和尺度为子块级信息。
- 不保存原始输入图像完整 WCS/SIP；空间定位由 NSIDE、NESTED ipix、Tile 和 ICRS 完成。
