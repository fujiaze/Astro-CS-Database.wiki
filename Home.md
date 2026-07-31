# AstroCS 项目 Wiki — 唯一权威

> **状态：冻结**
> 本 Wiki 是 AstroCS 项目 Stage1/HISS 开发的唯一权威规范。所有实现必须以本 Wiki 为依据。
> 旧版页面已重写或归档，不得同时存在两套互相矛盾的定义。

## 当前开发主线

**Stage1**：单色 Light → 校准 → PlateSolve → PSF → Gaia 测光 → SNR 控制点 → NSIDE → 球面 HEALPix Drizzle → HISS。

Stage2、710 帧全量回归均不在当前范围，除非用户在本次对话中明确授权。

## 唯一权威页面

| 页面 | 状态 | 内容 |
|------|------|------|
| [[Stage1-范围与架构]] | 冻结 | Stage1 边界、固定流程、CLI 职责 |
| [[Stage1-校准规范]] | 冻结 | 三种 Dark 校准路径、Master Flat 输入契约 |
| [[PlateSolve-PSF-测光规范]] | 冻结 | 星点检测复用、Gaia 测光比例应用 |
| [[Stage1-Drizzle规范]] | 冻结 | pixfrac、球面边界、signal/support 公式 |
| [[HISS-格式规范]] | 冻结 | 容器布局、Tile、Occupancy、子块、元数据 |
| [[Stage1-浏览器检查]] | 冻结 | HISS Browser 按需读取、查询 |
| [[Stage1-验收与测试]] | 冻结 | 测试矩阵、软通过禁令、验收门槛 |
| [[Stage1-性能与实验]] | 实验待决 | C++ 实验边界、性能剖析要求 |
| [[Stage1-待确认事项]] | 实验待决 | 未决工程参数、Decision Queue |
| [[Stage1-CLI接口]] | 冻结 | CLI 子命令、参数、多通道拒绝 |
| [[Stage1-开发治理]] | 冻结 | Agent 行为规则、连续执行、停止条件 |

## 权威规则

1. 本 Wiki 是唯一实现依据，旧文档与本 Wiki 冲突时以本 Wiki 为准。
2. 标记为"冻结"的内容不得自行修改；新意见先写入[[Stage1-待确认事项]]。
3. 标记为"实验待决"的参数只能用 C++ 实验并汇报，不得自行冻结为默认值。
4. 不得把 Agent 推荐写成"已决定"。
5. "代码存在""原型完成"不等同于正式流水线完成。

## 关键科学约束（红线）

- **signal** = Gaia 校准后累计相对通量（不除面积、不乘质量权重），单位 `ASTROCS_RELATIVE_FLUX`
- **support** = 单帧有效 drop 几何覆盖比例 [0,1]，编码为 `uint8 round(255*S)`
- **Tile 叶像素数** = `4^d`，`d = min(9, log2(NSIDE/16))`
- **球面重叠**用 Girard 定理 + 真实 HEALPix 边界，禁止四角大圆弧近似
- **pixfrac** ∈ (0, 1]，非法值报错
- **自动 NSIDE** 上限 `2^22=4194304`，不得设固定下限
- **PlateSolve** 只检测一次星点，PSF 复用同一批检测结果
- **多通道输入**必须硬报错，禁止静默取 channel 0
