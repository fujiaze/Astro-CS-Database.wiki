# HISS 格式规范

> 状态：冻结

本页定义 HISS（HEALPix Indexed Spherical Storage）格式：单帧 Stage1 正式球面数据库的容器布局、Tile 层级、Occupancy、子块目录、元数据与压缩策略。

HISS 是单帧 Stage1 的正式球面数据库，**不是调试缓存，也不是 PipelineFrame 快照**。

相关页面：[[Stage1-范围与架构]]、[[Stage1-Drizzle规范]]、[[Stage1-浏览器检查]]、[[Stage1-待确认事项]]、[[Stage1-性能与实验]]。

## 1. 球面索引

### 1.1 ordering 与坐标系

- HISS **只使用 NESTED ordering**；
- 所有 `ipix` 均为 NESTED 编号；
- 天球坐标系当前**固定为 ICRS**；
- 外部 RING 只能在**边界适配器**转换，HISS **不维护双格式**；
- HISS 空间定位由 `NSIDE + NESTED ipix + ICRS` 完成。

### 1.2 无覆盖区域

- 无覆盖区域**不写入**；
- **不用 signal=0 表示无数据**。

## 2. Tile 层级

### 2.1 定义

Tile 是一个 NESTED 父像素及其叶像素后代。

```
d = min(9, log2(NSIDE / 16))
NSIDE_tile = NSIDE / 2^d
```

### 2.2 硬规则

- Tile 父级 NSIDE **不低于 16**；
- 每 Tile 最多 `4^9 = 262144` 个叶像素；
- 一个 Tile 的叶像素数**严格为 `4^d`**（不是全天下父级像素总数）；
- Tile 特征角尺度最大约 `3.7°`；
- 支持约 `0.1″` 到 `1°` 输入尺度。

## 3. 主信号（signal）

### 3.1 类型

- IEEE 754 binary32（float32）；
- 小端存储；
- **无损存储**（解压后逐位恢复原始 float32）。

### 3.2 禁止

- 不允许 uint16 / uint8 量化；
- 不允许半精度；
- 不允许截断尾数；
- 不允许误差界限有损压缩。

### 3.3 单位语义

- `BUNIT = ASTROCS_RELATIVE_FLUX`；
- 表示已进入统一相对测光坐标；
- **不宣称绝对物理通量单位**；
- `PHOTAPPL = TRUE`（测光比例已应用）。

详见 [[PlateSolve-PSF-测光规范]]、[[Stage1-Drizzle规范]]。

## 4. Support

### 4.1 公式与语义

```
S_p = (Σ_j a_jp) / A_p
```

- **只表示单帧有效 drop 对目标 HEALPix 像素的几何覆盖比例**；
- **不包含** SNR、曝光时间、测光比例或质量权重；
- 合法范围 `0 ~ 1`。

### 4.2 数值规则

- 内部 float64 累计；
- **仅浮点误差级轻微超限允许钳制**；
- **明显超过 1 必须报错**，不能静默钳制；
- 目标像素面积非法时**必须报错**，不能回退到虚构值。

### 4.3 HISS 编码（已冻结）

- HISS 编码为 `uint8 round(255 * S)`；
- 读取为 `q / 255`。

## 5. SNR 控制点

### 5.1 单控制点结构

每个控制点只保存：

| 字段 | 类型 |
|---|---|
| `local_ipix` | uint32 |
| `snr` | float32 |

### 5.2 子块级元数据

SNR 子块级元数据**只保存一次**：

- `estimator_id`；
- `sampling_scale`；
- `count`。

### 5.3 硬规则

正式 Stage1 必须：

- 将控制点天球位置转换为当前 NSIDE NESTED `ipix`；
- 再拆分为 Tile `parent_ipix` 与 `local_ipix`；
- 写入对应 Tile 的 SNR 子块。

**不得在正式路径中传空指针后忽略 SNR。**

## 6. Occupancy 布局

### 6.1 三种布局

| 布局 | 条件 |
|---|---|
| `FULL` | **仅当** `valid_count == leaf_count`，即 100% 叶像素存在 |
| `BITMAP` | 部分覆盖且适合位图 |
| `SPARSE_LIST` | 低占用率，保存局部索引 |

### 6.2 硬规则

- `FULL` **不能使用 80% 等近似阈值**，必须严格 100%；
- `BITMAP` / `SPARSE` 下 signal / support 只保存有效像素的紧凑序列；
- Reader 展开后的数组与紧凑数组索引**必须明确区分**；
- **Writer 自动选择布局，用户和 GUI 不配置**。

### 6.3 未冻结项

`BITMAP` / `SPARSE` 切换阈值**尚未冻结**，只能实验汇报。详见 [[Stage1-待确认事项]]、[[Stage1-性能与实验]]。

## 7. 子块与容器

### 7.1 Tile 子块组成

每个 Tile 包含独立可寻址子块：

- `occupancy`（**FULL 时省略**）；
- `signal`；
- `support`；
- SNR controls；
- 未来可选扩展。

### 7.2 子块目录项字段（已冻结）

每个子块目录项**必须**包含：

| 字段 | 说明 |
|---|---|
| `block_type` | 子块类型 |
| `required` / `optional` flags | 必需 / 可选标志 |
| 64 位文件 `offset` | 子块在文件中的偏移 |
| `compressed_size` | 压缩后大小 |
| `uncompressed_size` | 压缩前大小 |
| `codec_id` | 解码器标识 |
| `transform_id` | 变换标识 |
| `checksum_type` | 校验和类型 |
| `checksum` | 校验和 |

### 7.3 解码权威性

- 同一 HISS 内不同子块**允许不同 codec / transform**；
- 实际解码**以子块目录项为权威**；
- 文件级默认字段**不能替代子块声明**；
- 未知可选块**可跳过**；
- 未知必需块**必须拒绝**。

## 8. 容器布局

### 8.1 整体结构

参考 XISF 单体思路：

```
固定签名 (magic)
  → 文件前部完整二进制 Header / 目录
  → 独立 attachment 子块
```

### 8.2 硬规则

- **Header 是唯一权威目录**；
- **不设置 Footer、Checkpoint 或断点续写**；
- 先将压缩子块**流式写入临时数据池**并释放 Tile 内存；
- 全部完成后生成 Header，组装 `.partial`；
- 校验、flush 后**原子提交正式 `.hiss`**；
- **不能把所有 Tile 的压缩数据长期保存在内存**；
- Windows 等平台**不能先删除旧正式文件再 rename**，必须采用安全原子替换或不破坏旧文件的等效策略；
- 所有数值按**显式小端序**写入，Reader 不依赖本机端序；
- 大文件定位使用**真正的 64 位 seek / offset**。

## 9. 元数据

### 9.1 必须表达

至少需要表达：

- 容器 magic / schema / header length / feature flags；
- `NSIDE` / `NESTED` / `ICRS` / `tile_nside`；
- `pixfrac` / Drizzle kernel；
- signal / support 类型与语义；
- `BUNIT = ASTROCS_RELATIVE_FLUX`；
- Gaia 测光比例已应用及实际比例（`PHOTAPPL = TRUE`）；
- `DATE-OBS` / `EXPTIME` / `FILTER` 等传统 FITS 字段；
- 请求 / 实际 Dark 模式与最终系数；
- Master 标识；
- 必要 HISTORY。

### 9.2 不保存

- **不保存完整 WCS/SIP**（WCS/SIP 只用于 Stage1 内部映射）。

详见 [[Stage1-校准规范]] §5、[[PlateSolve-PSF-测光规范]] §5。

## 10. 压缩与工程参数

### 10.1 已冻结

- 每子块**独立 `codec_id` / `transform_id`**；
- **必须支持 RAW**（不压缩）；
- 压缩无收益可**回退 RAW**；
- Reader 根据子块声明解码；
- 未知 codec 出现在必需块时**拒绝**。

### 10.2 尚未冻结（Agent 不得自行定案）

以下参数**尚未冻结**，只能用 C++ 实验并汇报，**不得自行冻结为默认值**：

- 默认 codec；
- 压缩级别；
- signal / support / bitmap / list 的 transform；
- BITMAP / SPARSE 阈值；
- checksum 算法；
- 数据块对齐。

详见 [[Stage1-待确认事项]]、[[Stage1-性能与实验]]。

## 11. 完整性

必须包括：

- 固定 Magic；
- 明确字节序（显式小端）；
- schema fingerprint 或等价布局识别；
- Header 长度；
- Tile 目录位置；
- 块长度；
- 块类型；
- 每块校验；
- 原子写入或临时文件完成后替换；
- 截断文件和损坏块的明确错误。

文件内部布局识别不等于维护 HISS v1/v2 产品路线。
