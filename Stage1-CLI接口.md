# Stage1 CLI 接口

> 状态：冻结

本页定义 Stage1 CLI 的子命令、stage1 参数、多通道拒绝规则、NSIDE 范围与自动 NSIDE 行为。任何实现与本页冲突时以本页为准。

相关页面：[[Stage1-范围与架构]]、[[Stage1-校准规范]]、[[PlateSolve-PSF-测光规范]]、[[Stage1-Drizzle规范]]、[[HISS-格式规范]]。

## 1. 设计原则

CLI 是底层运算接口：

- 参数显式；
- 默认少；
- 无交互；
- 无软警报；
- 确定性；
- 错误码稳定；
- 适合 GUI 调用。

## 2. 子命令

CLI 提供两个子命令：

| 子命令 | 说明 |
|---|---|
| `stage1` | 执行单帧 Stage1 流程，输出 HISS |
| `stage2` | Stage2（当前明确停止，除非用户授权） |

当前只实现 `stage1`。`stage2` 仅作为子命令占位，不实现其逻辑。

## 3. stage1 参数

### 3.1 参数列表

```text
astrocs stage1 --config <config.json> [选项]
```

| 参数 | 说明 |
|---|---|
| `--config` | 配置文件路径（JSON），包含输入输出与校准参数 |
| `--nside` | 显式 HEALPix NSIDE，2 的幂，范围 `[16, 4194304]`；未提供时自动选择 |
| `--pixfrac` | Drizzle pixfrac，范围 `(0, 1]`；非法值报错 |
| `--dark` | Master Dark 路径（已包含 Bias/Offset） |
| `--flat` | Master Flat 路径（已校准归一化） |
| `--bias` | Master Bias 路径（路径 B / C 必填） |
| `--log-level` | 日志级别（如 `error` / `warn` / `info` / `debug`） |

`--config` 与命令行参数的关系：命令行参数覆盖配置文件中的同名字段。

### 3.2 校准模式选择

校准路径（A / B / C）通过配置文件 `calibration.mode` 字段选择，详见 [[Stage1-校准规范]]。命令行也可通过 `--dark-mode` 等参数覆盖（具体命名以实现为准，但必须显式）。

### 3.3 NSIDE 行为

#### 显式 NSIDE

- 用户提供合法 NSIDE 时**直接采用**；
- **不警告、不修改、不因性能降低**；
- 必须满足 HEALPix NESTED 合法约束（NSIDE = 2^k）；
- 合法范围 `[16, 4194304]`（即 `2^4` 到 `2^22`）；
- 超出范围或不为 2 的幂时返回硬错误。

#### 自动 NSIDE

未传入 NSIDE 时：

- 使用最终 WCS/SIP 的**局部 Jacobian**；
- 在**整个有效视场内自适应采样**，不能只采中心 / 四角 / 固定稀疏网格；
- 对尺度变化明显区域**递归细分**直到满足明确收敛 / 误差条件；
- 选择**最小的 2 次幂 NSIDE**，使 HEALPix 线性尺度不粗于视场内最细输入像素尺度；
- 由相邻 NSIDE 的 2 倍关系保证约 1～2 倍线性过采样；
- **至少支持约 0.1″ 输入所需的 NSIDE = 2^22 = 4194304**；
- **不得设置低于该需求的固定上限**。

详见 [[Stage1-Drizzle规范]] §1。

### 3.4 pixfrac 行为

- 合法范围 `0 < pixfrac <= 1`；
- 非法值**必须报错**，不能转为点采样；
- 详见 [[Stage1-Drizzle规范]] §3。

## 4. 多通道硬报错

- 输入 Light 必须为单通道；
- **多通道输入必须硬报错，不能静默取第一通道**；
- 这是不可妥协的硬规则，详见 [[Stage1-范围与架构]] §4。

## 5. 不进入 CLI 的逻辑

CLI 不执行：

- 文件搜索；
- 自动匹配；
- 分组；
- session / date；
- 设备判断；
- GUI 警报；
- Master 生成；
- 裁切；
- Overscan；
- CFA；
- 自动切换校准模式；
- 自动接受或拒绝欠采样。

## 6. 硬错误

CLI 必须检查：

- 配置可解析；
- 文件可读；
- 图像为单通道（多通道硬报错）；
- 尺寸兼容；
- 必需 Master 存在；
- Master 数据有限；
- Flat 可除；
- NSIDE 合法（2 的幂，范围 `[16, 4194304]`）；
- pixfrac 合法（`(0, 1]`）；
- WCS / PlateSolve 可用；
- 路径 B / C 有 `EXPTIME`；
- HISS 可原子写入。

CLI 返回：

- 稳定错误码；
- 机器可读错误字段；
- 简短人类说明；
- **不静默降级**。

## 7. 事件输出

CLI 输出 JSONL 事件流到 stdout：

```jsonl
{"event":"job_started","frame":"light.fts","timestamp":"..."}
{"event":"stage_started","stage":"CALIBRATE","timestamp":"..."}
{"event":"stage_progress","stage":"CALIBRATE","percent":50,"timestamp":"..."}
{"event":"stage_completed","stage":"CALIBRATE","elapsed_ms":1234,"timestamp":"..."}
{"event":"warning","stage":"CALIBRATE","message":"...","timestamp":"..."}
{"event":"error","stage":"CALIBRATE","code":12,"message":"...","timestamp":"..."}
{"event":"job_completed","status":"PASS","elapsed_ms":5678,"timestamp":"..."}
```

事件类型：

| 事件 | 说明 |
|------|------|
| `job_started` | 任务开始 |
| `stage_started` | 某阶段开始 |
| `stage_progress` | 阶段内进度（0-100%） |
| `stage_completed` | 某阶段完成 |
| `warning` | 算法警告（仅算法事实，非用户决策警报） |
| `error` | 错误 |
| `job_completed` | 任务完成 |

像素和 Tile 数据不通过 JSON 输出。

## 8. 退出码

- 成功：退出码 `0`；
- 任何硬错误：退出码**非零**；
- 不得用"警告但退出码 0"掩盖硬错误。

详见 [[Stage1-验收与测试]] §1.3。
