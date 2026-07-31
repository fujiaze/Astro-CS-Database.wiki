# Stage1 待确认事项

> 状态：实验待决

本页记录尚未由用户最终确认的工程参数（Decision Queue）。Agent **不得**将其自行转为已冻结默认值。

每项格式：

- **未决问题**：待决策的内容；
- **候选**：可选方案；
- **实验数据路径**：支撑决策的实验数据位置；
- **Agent 推荐**：Agent 基于实验给出的推荐（**不是决定**）；
- **风险**：决策可能带来的风险；
- **状态**：固定为 `WAITING_FOR_USER_DECISION`。

实验规则见 [[Stage1-性能与实验]]。冻结参数见 [[HISS-格式规范]] §10。

## Decision Queue

### DQ-001 默认 codec

- **未决问题**：HISS 子块的默认 codec 选什么？
- **候选**：RAW（无压缩）/ LZ4 / Zstandard / byte-shuffle + LZ4 / byte-shuffle + Zstandard；
- **实验数据路径**：`results/raw/codec_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：默认选错会导致压缩比或解压吞吐不达标，需重新冻结；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-002 压缩级别

- **未决问题**：使用有级别参数的 codec（如 Zstandard）时默认级别选什么？
- **候选**：Zstandard level 1 / 3 / 6 / 9 / 19 等不同级别；
- **实验数据路径**：`results/raw/codec_level_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：高级别压缩比好但压缩吞吐低，可能影响 Writer 总耗时；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-003 transform（byte shuffle / delta / varint）

- **未决问题**：signal / support / bitmap / list 各子块使用什么 transform？
- **候选**：byte shuffle / delta / varint / 无 transform；
- **实验数据路径**：`results/raw/transform_*.csv`（按子块类型分别测试）；
- **Agent 推荐**：待实验完成后填写；
- **风险**：transform 与 codec 组合不当可能反而降低压缩比或增加解码延迟；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-004 BITMAP / SPARSE 切换阈值

- **未决问题**：`BITMAP` 与 `SPARSE_LIST` 之间切换的占用率阈值是多少？
- **候选**：候选阈值待实验确定（`FULL` 已冻结为严格 100%，不在本项范围）；
- **实验数据路径**：`results/raw/occupancy_threshold_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：阈值不当会导致文件变大或读取延迟升高；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-005 checksum 算法

- **未决问题**：子块 checksum 使用什么算法？
- **候选**：CRC32 / CRC64 / xxHash / SHA-256 等；
- **实验数据路径**：`results/raw/checksum_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：弱算法碰撞概率高，强算法计算开销大；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-006 attachment 对齐

- **未决问题**：attachment 子块的数据对齐策略是什么？
- **候选**：1 字节（不对齐）/ 4 字节 / 8 字节 / 4096 字节页对齐；
- **实验数据路径**：`results/raw/alignment_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：对齐不足影响随机读取性能，对齐过度浪费空间；
- **状态**：`WAITING_FOR_USER_DECISION`。

### DQ-007 可逆缓存和并行参数

- **未决问题**：Writer / Reader 的可逆缓存大小与并行参数如何设置？
- **候选**：缓存大小、线程数、Tile 级并行度等组合；
- **实验数据路径**：`results/raw/parallel_*.csv`；
- **Agent 推荐**：待实验完成后填写；
- **风险**：参数不当导致内存超限或并行扩展性差；
- **状态**：`WAITING_FOR_USER_DECISION`。

## 已冻结项（仅供参考，不在本页决策范围）

以下内容已冻结，不属于待确认事项，列出仅供对照：

- Stage1 only / 单色输入 / 多通道硬报错；
- GUI 负责分组和警报；
- 只使用已有 Master；
- 无 Overscan / 裁切 / CFA / Master 制作；
- 三种 Dark 校准路径（A / B / C）及回退规则；
- signal float32 小端无损；
- support `uint8 round(255*S)`；
- SNR 控制点 `local_ipix:uint32` + `snr:float32`；
- 自动 NSIDE 1～2×过采样，上限 `2^22`；
- 显式 NSIDE 直接采用；
- Drizzle 不允许低精度近似；
- 球面边界用真实 HEALPix 边界 + Girard 定理；
- 子块目录项字段；
- 容器无 Footer / 原子提交 / 显式小端 / 64 位 offset；
- 必须支持 RAW codec；
- 710 必须由用户明确批准。

详见各冻结页面：[[Stage1-范围与架构]]、[[Stage1-校准规范]]、[[PlateSolve-PSF-测光规范]]、[[Stage1-Drizzle规范]]、[[HISS-格式规范]]、[[Stage1-CLI接口]]。
