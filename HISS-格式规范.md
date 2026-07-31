# HISS格式规范

## 1. 数据语义

HISS保存单帧Stage1结果：

- signal：Gaia积分校准后的累计相对通量，float32；
- support：0到1几何覆盖率量化为uint8；
- occupancy：FULL、BITMAP或SPARSE LIST；
- SNR controls：稀疏控制点；
- HEALPix：NESTED、ICRS。

不同NSIDE不在Stage1中讨论叠加；Stage2后续适配本规范。

## 2. 容器结构

采用XISF式单体容器思想：

```text
固定签名块
→ 文件前部完整二进制Header
→ attachment子块
```

- Header是唯一权威目录；
- 不使用Footer；
- 不使用Checkpoint；
- 不支持断点续写；
- 先流式写入临时数据池；
- 全部完成后生成Header和`.partial`；
- flush后原子替换正式文件。

## 3. 固定签名块

固定前导必须显式小端序，不得使用主机端序`memcpy`。

建议规范字段：

```text
magic[8]       = HISS0100
header_length  = uint32 little-endian
feature_flags  = uint32 little-endian
```

`0100`是容器布局标识，不是用户可见产品v1/v2路线。

Reader必须利用`header_length`严格限制Header解析范围。

## 4. Header

Header采用可扩展二进制TLV或等效可跳过结构，至少包含：

- schema fingerprint；
- HEALPix/Drizzle科学定义；
- FITS风格精简观测字段；
- Tile目录；
- 子块目录；
- 必需功能标志。

未知可选记录可跳过；未知必需记录必须拒绝。

JSON可以作为可选人类可读附件，但不得成为容器解析和科学语义的唯一权威。

## 5. Tile

Tile对应一个NESTED父像素。

\[
d=\min\left(9,\log_2\frac{NSIDE}{16}\right)
\]

\[
NSIDE_{\mathrm{tile}}=\frac{NSIDE}{2^d}
\]

每Tile叶像素数：

\[
n_{\mathrm{leaf}}=4^d=
\left(\frac{NSIDE}{NSIDE_{\mathrm{tile}}}\right)^2
\]

不得错误使用全天天区像素总数`12*tile_nside²`。

## 6. Occupancy

### FULL

只允许：

\[
n_{\mathrm{valid}}=n_{\mathrm{leaf}}
\]

占用率99.9%也不能标记FULL。

### BITMAP

- 1 bit表示一个潜在叶像素；
- signal/support仅紧凑保存有效像素；
- occupancy子块是解码必需子块。

### SPARSE LIST

- 保存升序local_ipix；
- signal/support仅紧凑保存对应有效像素；
- occupancy子块是解码必需子块。

Writer不得硬编码未经批准的占用率阈值。应在当前明确配置的codec/transform下构造可选布局，比较完整实际存储大小并选择最小者，使用确定性tie-break规则。

## 7. 独立子块

至少支持：

- OCCUPANCY；
- SIGNAL；
- SUPPORT；
- SNR_CONTROLS；
- 可选扩展子块。

每个子块目录项必须独立携带：

- block_type和扩展type ID；
- required/optional；
- absolute offset；
- compressed_size；
- transform_size；
- decoded_size；
- codec_id；
- transform_id；
- checksum_type；
- checksum。

不同Tile和不同类型子块可以使用不同codec/transform。

## 8. 压缩

- RAW必须支持；
- codec与transform按子块声明；
- 压缩无收益时必须回退RAW；
- 回退后目录项必须准确反映真实存储；
- 未知codec出现在必需子块时必须拒绝；
- codec、transform、压缩级别、checksum和对齐默认值尚未冻结，只能通过C++实验汇报。

## 9. 严格Reader校验

Reader必须拒绝：

- Header越界或长度不合法；
- attachment偏移越界、重叠或溢出；
- 重复Tile或重复必需子块；
- 非二次幂NSIDE；
- 非NESTED ordering；
- 非ICRS坐标系；
- tile_nside与NSIDE关系错误；
- pixfrac非法；
- 缺少signal/support；
- BITMAP/SPARSE缺少occupancy；
- occupancy与紧凑数组长度不一致；
- 未知必需TLV、子块、codec或transform；
- HISS signal不是已应用测光的相对通量；
- checksum或解压长度错误。

不得对未知occupancy或非法网格退化成“尽量读取”。

## 10. 元数据

只保留：

- 传统FITS常用观测/仪器字段；
- HEALPix/Drizzle必要字段；
- Gaia测光比例与系统；
- 校准模式和最终Dark系数；
- 容器和子块解析必需字段；
- 软件构建与必要HISTORY。

不保存完整输入WCS/SIP，不建立大型状态数据库。
