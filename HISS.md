# HISS

## 容器

采用XISF式单体容器：固定签名 → 文件前部完整二进制Header → 独立attachment子块。Header是唯一权威目录，不设置Footer、Checkpoint和断点续写。

写入：子块流式写临时池 → 生成Header → 组装 `.partial` → 完整性验证与OS级同步 → 原子替换正式 `.hiss`。

## HEALPix与Tile

- NESTED；ICRS；
- 每个Tile对应一个NESTED父像素；
- 每Tile最多 \(4^9=262144\) 个叶像素；
- Tile父级NSIDE不低于16。

## Occupancy

- FULL：仅100%叶像素存在；
- BITMAP：中高占用部分覆盖；
- SPARSE LIST：低占用部分覆盖。

BITMAP和SPARSE的signal/support只保存有效像素，并由occupancy恢复位置。

## 独立子块

至少occupancy、signal、support和可选SNR。每个子块独立声明block_type、required/optional、offset、压缩前后长度、codec_id、transform_id、checksum_type和checksum。允许同一HISS内不同子块使用不同codec，必须支持RAW。具体默认codec、transform和阈值需C++实验后由用户确认。

## SNR

每点只保存Tile局部 `local_ipix:uint32` 和 `snr:float32`；估计器及窗口尺度存子块级元数据。
