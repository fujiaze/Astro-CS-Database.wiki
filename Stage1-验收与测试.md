# Stage1 验收与测试

> 状态：冻结

本页定义 Stage1 的验收总原则、必测矩阵、性能剖析要求与验收失败条件。任何实现与本页冲突时以本页为准。

相关页面：[[Stage1-范围与架构]]、[[Stage1-校准规范]]、[[PlateSolve-PSF-测光规范]]、[[Stage1-Drizzle规范]]、[[HISS-格式规范]]、[[Stage1-性能与实验]]。

## 1. 总原则

### 1.1 生产代码

- 所有验收必须针对**生产代码路径**（C++ CLI + HISS Writer/Reader），不针对 Python 原型或独立单元原型；
- 生产代码必须通过 CLI 集成验证，不能只通过模块级单元测试替代。

### 1.2 零软通过

- **契约不满足必须真正失败**；
- **禁止 `ASSERT_TRUE(true)` 等软通过**；
- 测试必须有真实断言，断言失败必须让测试失败。

### 1.3 退出码

- CLI 成功必须返回**退出码 0**；
- 任何硬错误必须返回**非零退出码**；
- 不得用"警告但退出码 0"掩盖硬错误。

### 1.4 真实计数

- 测试报告的统计数字（星点数、参考星数、Tile 数、控制点数等）必须是**真实计数**，不得是占位符或固定常量。

## 2. 必测矩阵

### 2.1 校准测试

- 路径 A（标准匹配 Dark）：公式 `I_cal=(L-D)/F`；
- 路径 B（曝光时间比例缩放）：公式 `I_cal=[L-B-k_t(D-B)]/F`，`k_t=t_L/t_D`；
- 路径 C（最优 Dark 系数）：拟合 `L-B=c+k(D-B)`；
- 路径 C 失败回退到路径 B，并输出结构化诊断；
- 曝光时间缺失或比例回退失败时整帧硬失败；
- Master Flat 输入契约：只做格式校验，不做修复；
- 详见 [[Stage1-校准规范]]。

### 2.2 PlateSolve / PSF / 测光测试

- 星点**只检测一次**，PSF 复用同一批检测结果；
- Gaia BP/RP 光谱按当前滤镜/系统响应积分；
- 测光比例**在 Drizzle 前应用**；
- `BUNIT=ASTROCS_RELATIVE_FLUX`、`PHOTAPPL=TRUE`；
- **禁止输出未校准 ADU signal**；
- 详见 [[PlateSolve-PSF-测光规范]]。

### 2.3 NSIDE 测试

- 显式 NSIDE：直接采用，不警告、不修改、不因性能降低；
- 自动 NSIDE：使用最终 WCS/SIP 局部 Jacobian，整个有效视场内自适应采样；
- 至少支持 `NSIDE=2^22=4194304`；
- 不得设置低于该需求的固定上限；
- 详见 [[Stage1-Drizzle规范]] §1。

### 2.4 Drizzle 测试

- pixfrac 合法范围 `0 < pixfrac <= 1`，非法值报错；
- signal 公式 `F_p = Σ_j L_j * (a_jp / A_j_drop)`；
- support 公式 `S_p = (Σ_j a_jp) / A_p`；
- 守恒性：未被截断时一个源像素对所有目标像素贡献和恢复 `L_j`；
- 球面边界用真实 HEALPix 边界 + Girard 定理；
- 候选像素不漏选保证；
- 精度：内部 float64，signal 写 float32 小端无损，support 写 uint8；
- 独立参考路径验证；
- 详见 [[Stage1-Drizzle规范]]。

### 2.5 Tile 与 Occupancy 测试

- `d = min(9, log2(NSIDE/16))`；
- 每 Tile 叶像素数严格为 `4^d`；
- 每 Tile 最多 `4^9=262144` 个叶像素；
- `FULL` 仅当 `valid_count == leaf_count`（100%），不能用 80% 近似阈值；
- `BITMAP` / `SPARSE_LIST` 切换由 Writer 自动选择；
- Reader 展开后的数组与紧凑数组索引必须明确区分；
- 详见 [[HISS-格式规范]] §2、§6。

### 2.6 HISS 容器测试

- 子块目录项必须包含：`block_type` / required/optional flags / 64位 offset / `compressed_size` / `uncompressed_size` / `codec_id` / `transform_id` / `checksum_type` / `checksum`；
- 容器布局：签名 → Header → attachment，**无 Footer**；
- 流式临时池写入，**不能把所有 Tile 压缩数据长期保存在内存**；
- 原子提交 `.partial` → `.hiss`；
- Windows 平台**不能先删除旧正式文件再 rename**；
- 显式小端序，Reader 不依赖本机端序；
- 64 位 seek / offset；
- 必须支持 RAW codec；
- 未知 codec 出现在必需块时拒绝；
- 详见 [[HISS-格式规范]]。

### 2.7 CLI 和 Browser 测试

- CLI 子命令 `stage1` / `stage2`；
- 多通道输入**硬报错**，不能静默取第一通道；
- NSIDE 范围 `[16, 4194304]`；
- Browser 先读 Header/目录不加载整文件；
- Browser 按视野读取 Tile；
- Browser 可分别查看 signal/support/SNR；
- Browser 可查询指定 ipix/天球位置；
- BITMAP/SPARSE 查询与 Reader 一致；
- 详见 [[Stage1-CLI接口]]、[[Stage1-浏览器检查]]。

## 3. 性能剖析要求

性能剖析必须按阶段记录以下指标（详见 [[Stage1-性能与实验]]）：

| 指标 | 说明 |
|---|---|
| wall time | 墙钟时间 |
| CPU time | CPU 时间 |
| RSS | 常驻内存 |
| I/O | 磁盘读写量 |

每阶段（CALIBRATE / PLATESOLVE / PSF / PHOTOMETRIC / SNR / DRIZZLE / HISS_WRITE）均需记录上述指标。

Browser 延迟指标：

- 首次打开文件延迟；
- 首个 Tile 读取延迟；
- 连续浏览读取延迟。

## 4. 验收失败条件

出现以下任一情况，**验收失败**：

### 4.1 测试本身的问题

- 任何测试**退出码非零**；
- 存在**软通过**（`ASSERT_TRUE(true)` 等）；
- 测试用占位符或固定常量代替真实计数；
- 测试未覆盖必测矩阵中的任一项。

### 4.2 科学语义问题

- **丢 SNR**：正式路径传空指针后忽略 SNR，或控制点未写入对应 Tile 的 SNR 子块；
- **可输出未校准 ADU**：`BUNIT` 为 `ADU`/`COUNTS`，或 `PHOTAPPL` 缺失/为 `FALSE`，或测光比例在 Drizzle 后才应用；
- **四角大圆弧近似**：用 HEALPix 四角大圆弧代替真实 HEALPix 边界；
- 平面切空间近似作为生产精确路径；
- SNR / 质量权重乘入 Stage1 signal；
- `sum_flux / sum_area` 平均化；
- support 明显超过 1 时静默钳制；
- support 用 80% 近似阈值判断 FULL。

### 4.3 工程纪律问题

- **未决参数硬编码**：把未冻结的工程参数（默认 codec / 压缩级别 / transform / BITMAP-SPARSE 阈值 / checksum 算法 / 数据块对齐）自行冻结为默认值；
- **Wiki 冲突**：实现与本 Wiki 冻结规范冲突；
- **缺证据**：未提供必测矩阵对应的测试证据；
- **伪完成**：模块已写但未正式接入 CLI、单元原型冒充 CLI 集成、估算冒充实测、失败测试被无条件通过、只改报告不改代码。

## 5. 验收证据

每项必测矩阵必须提供：

- 测试用例标识；
- 实际运行输出（日志、退出码、计数）；
- 与冻结规范的对照说明；
- 性能剖析数据。

证据保存到 `工程控制/evidence/`，**永不覆盖已有证据，只新增**。
