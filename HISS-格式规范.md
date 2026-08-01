# HISS格式规范

## 1. 科学数据

- signal：Gaia积分校准后的累计相对通量，float32；
- support：0到1几何覆盖率量化为uint8；
- occupancy：FULL、BITMAP、SPARSE_LIST；
- SNR controls：精简稀疏控制点；
- HEALPix：NESTED、ICRS。

正式HISS不得保存未校准ADU signal；`PHOTAPPL`必须为true，`PHOTSCAL`必须正且有限，`BUNIT=ASTROCS_RELATIVE_FLUX`。

## 2. 容器

固定小签名块 → 文件前部完整二进制Header → 独立attachment子块。Header是唯一权威目录；不使用Footer、Checkpoint或断点续写。子块先流式写临时池，最终组装`.partial`后安全原子替换。

## 3. Header

使用可扩展二进制TLV。必需TLV至少包括：

- schema fingerprint；
- GRID_SPEC；
- SCIENCE_METADATA（精简FITS风格typed key/value记录）；
- TILE_DIRECTORY。

SCIENCE_METADATA至少权威表达signal/support语义、测光已应用状态、测光比例、校准模式和必要观测字段。JSON只能是可选可读镜像，不得成为科学语义唯一来源。

## 4. Tile

Tile为NESTED父像素，`n_leaf=4^d`。FULL仅允许100%有效；BITMAP/SPARSE只紧凑保存有效signal/support。Writer应在当前实际codec/transform下构造候选occupancy payload并比较最终存储大小，确定性选择最小者；不得使用未经审核的占用率阈值。

## 5. 子块描述符

每个子块独立记录：

- type、extension type、required/optional；
- absolute offset；
- `stored_size`：磁盘压缩payload字节数；
- `transform_size`：解压后、逆变换前字节数；
- `decoded_size`：逆变换后最终数据字节数；
- codec_id、transform_id、checksum_type、checksum。

三种长度不得混用。SPARSE_LIST索引及所有容器整数必须显式little-endian，禁止host-endian memcpy。

## 6. 压缩

RAW必须支持；codec和transform逐子块声明；无收益时真实回退RAW。默认codec/transform/checksum仍未冻结，只能C++实验后汇报。

## 7. Reader

严格拒绝非法Header、越界/重叠offset、重复Tile/必需子块、非法网格、RING、非ICRS、非法pixfrac、缺少科学元数据、ADU signal、长度不一致、未知必需TLV/子块/codec/transform及checksum错误。

## 8. 元数据精简

保留传统FITS常用观测/仪器字段、HEALPix/Drizzle、Gaia测光、校准模式/Dark系数、构建信息和必要HISTORY。不保存完整输入WCS/SIP，不建立状态数据库。
