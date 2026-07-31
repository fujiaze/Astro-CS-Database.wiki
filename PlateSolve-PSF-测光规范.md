# PlateSolve、PSF 与测光规范

> 状态：冻结

本页定义 Stage1 中 PlateSolve 星点检测、PSF 复用、Gaia BP/RP 光谱积分与测光校准的硬规则。任何实现与本页冲突时以本页为准。

相关页面：[[Stage1-范围与架构]]、[[Stage1-校准规范]]、[[Stage1-Drizzle规范]]、[[HISS-格式规范]]。

## 1. 星点检测：只检测一次

### 1.1 硬规则

- PlateSolve **只进行一次完整星点检测**；
- 同一批检测结果**必须传给 PSF**，不得重复全图检测；
- 不允许恢复第二次全图星点检测。

### 1.2 检测产物用途

同一批星点检测结果用于：

1. PlateSolve 板解算（向量匹配 + gnomonic 投影 + RANSAC + Umeyama SVD）；
2. PSF 拟合；
3. 测光校准参考星匹配。

不得为 PSF 或测光步骤重新触发完整全图检测。

## 2. Gaia BP/RP 光谱积分

### 2.1 光谱来源

- 使用 Gaia DR3 BP/RP 光谱数据库（本地 `GaiaDR3SP/`）；
- 按当前滤镜 / 系统响应积分得到参考星预期通量。

### 2.2 响应积分要求

- 必须使用当前帧实际滤镜/系统响应，不能使用默认或固定响应；
- 积分在 Gaia BP/RP 光谱波长范围内进行；
- 参考星选择遵循 PlateSolve 已建立的星表匹配关系。

## 3. 测光比例应用

### 3.1 应用时机（硬规则）

- **测光比例必须在 Drizzle 前应用到像素值**；
- 不允许先 Drizzle 再校准；
- 不允许在 HISS 中保存未应用测光比例的原始 ADU signal。

### 3.2 单位语义

- HISS signal 单位语义固定为 `ASTROCS_RELATIVE_FLUX`；
- 表示已进入统一相对测光坐标；
- **不宣称绝对物理通量单位**；
- `BUNIT = ASTROCS_RELATIVE_FLUX`。

### 3.3 元数据标志

HISS 元数据必须明确：

- `PHOTAPPL = TRUE`（测光比例已应用）；
- 实际测光比例值；
- 必要的拟合摘要（参考星数、拟合质量、残差等）。

## 4. 禁止项

正式 Stage1 HISS：

- **不允许输出未校准 ADU signal**；
- 不允许 `PHOTAPPL` 缺失或为 `FALSE`；
- 不允许 `BUNIT` 为 `ADU`、`COUNTS` 或任何未校准单位；
- 不允许测光比例在 Drizzle 之后才应用；
- 不允许跳过测光校准直接写出 signal。

## 5. 元数据记录要求

HISS 必须记录测光相关元数据，至少包含：

- `PHOTAPPL = TRUE`；
- `BUNIT = ASTROCS_RELATIVE_FLUX`；
- 实际测光比例；
- Gaia 参考星数量；
- 拟合摘要（方法、残差、质量指标）；
- 使用的滤镜 / 系统响应标识；
- PlateSolve 质量指标；
- 必要的 HISTORY。

详见 [[HISS-格式规范]] 元数据章节。

## 6. 与其他阶段的关系

- 上游：[[Stage1-校准规范]] 输出的 `I_cal` 进入 PlateSolve；
- 下游：测光校准后的像素值进入 [[Stage1-Drizzle规范]]；
- HISS 元数据：见 [[HISS-格式规范]]。
