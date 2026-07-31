# Stage1 性能与实验

> 状态：实验待决

本页定义 Stage1 中 C++ 实验的核心规则、数据集要求、实验范围与输出格式。本页所有内容均为**实验规则**，实验产出的推荐值**不得自行冻结为默认值**，必须进入 [[Stage1-待确认事项]] 由用户决策。

相关页面：[[HISS-格式规范]]、[[Stage1-验收与测试]]、[[Stage1-待确认事项]]、[[Stage1-开发治理]]。

## 1. C++ 实验核心规则

### 1.1 实验边界

- **未决项只能用 C++ 实验并汇报**，不得自行冻结为默认值；
- 实验目的是为 [[Stage1-待确认事项]] 中的 Decision Queue 提供数据支撑；
- 实验推荐值写入 `decision_queue.md` 的"Agent 推荐"字段，状态保持 `WAITING_FOR_USER_DECISION`。

### 1.2 必须复用生产路径

实验**必须复用生产路径**，不得在 benchmark 中另写一套：

- 使用生产 `HissWriter` / `HissReader`；
- 使用生产 transform / codec 注册表；
- 不在 benchmark 目录另写独立的 Writer/Reader/codec 实现。

这保证实验数据对正式冻结决策有效。

## 2. 数据集要求

实验数据集必须覆盖以下场景：

| 数据集 | 用途 |
|---|---|
| 代表性 Tile | 真实分布的 signal/support 数据 |
| 小型 FITS | 端到端快速验证 |
| 合成数据 | 已知答案的对照 |
| 最大 `262144` 叶像素 Tile | 单 Tile 压力测试 |
| 高 NSIDE（含 `2^22`） | 大文件定位与 64 位 offset 验证 |
| 接近 100 MP 压力场景 | 内存与 I/O 压力 |

## 3. 实验范围

### 3.1 Codec / transform 实验

- **按子块类型分别测试**：signal / support / bitmap / list；
- 每子块类型独立记录压缩比、压缩吞吐、解压吞吐、单 Tile 延迟、峰值内存；
- 必须包含 RAW 基线对比；
- 压缩无收益时必须能回退 RAW（已冻结，见 [[HISS-格式规范]] §10.1）。

### 3.2 Occupancy 实验

- `FULL` **只等于 100%**（已冻结，不能用 80% 近似阈值）；
- 实验只针对 `BITMAP` / `SPARSE_LIST` 切换阈值；
- 记录不同占用率下两种布局的文件大小、写入耗时、读取延迟。

### 3.3 Checksum 实验

- 候选算法对比（如 CRC32 / CRC64 / xxHash / SHA-256 等）；
- 记录计算开销、碰撞概率（理论）、对单 Tile 解码延迟的影响。

### 3.4 对齐实验

- 候选对齐策略（如 1 字节 / 4 字节 / 8 字节 / 4096 字节页对齐）；
- 记录文件大小开销、随机读取延迟、顺序读取吞吐。

## 4. 输出格式

实验输出必须按以下结构组织：

```
results/
├── raw/
│   ├── <experiment_name>.csv      # 原始测量数据
│   └── ...
├── experiment_report.md            # 实验汇总报告
└── decision_queue.md               # 决策队列（同步到 Wiki 待确认事项）
```

### 4.1 raw CSV

每个实验一个 CSV，包含：实验名、数据集、子块类型、codec_id、transform_id、压缩比、压缩吞吐、解压吞吐、单 Tile 延迟、峰值内存、wall time、CPU time。

### 4.2 experiment_report.md

汇总各实验结论，给出 Agent 推荐与风险说明，**不写"已决定"**。

### 4.3 decision_queue.md

同步到 [[Stage1-待确认事项]]，每项含：未决问题 / 候选 / 实验数据路径 / Agent 推荐 / 风险 / 状态 = `WAITING_FOR_USER_DECISION`。

## 5. 性能剖析要求

### 5.1 每阶段耗时

按 Stage1 流程每阶段记录（详见 [[Stage1-验收与测试]] §3）：

- wall time；
- CPU time；
- RSS；
- I/O。

阶段：CALIBRATE / PLATESOLVE / PSF / PHOTOMETRIC / SNR / DRIZZLE / HISS_WRITE。

### 5.2 Writer 临时池剖析

- 临时数据池峰值内存；
- 流式写入期间 Tile 内存释放情况；
- 验证**不能把所有 Tile 的压缩数据长期保存在内存**。

### 5.3 Reader 冷热缓存剖析

- 冷缓存首次读取延迟；
- 热缓存重复读取延迟；
- 不同 Tile 数量下的内存占用。

### 5.4 Browser 延迟剖析

- 首次打开文件延迟；
- 首个 Tile 读取延迟；
- 连续浏览读取延迟；
- 详见 [[Stage1-浏览器检查]] §4。
