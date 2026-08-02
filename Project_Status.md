# Project Status

| 模块 | 状态 | 说明 |
|---|---|---|
| Stage1 科学设计 | FROZEN_DESIGN | 以本 Wiki 为准 |
| 校准三路径 | FROZEN_DESIGN | 最优 Dark 失败明确诊断并自动回退曝光比例 |
| PlateSolve/PSF 复用 | FROZEN_DESIGN | 星点检测只执行一次并复用 |
| Gaia 测光 | FROZEN_DESIGN | 比例在 Drizzle 前应用，HISS 保存统一相对测光累计通量 |
| NSIDE/NESTED | FROZEN_DESIGN | 自动 1–2 倍线性过采样；显式合法 NSIDE 原样采用；NESTED |
| PRECISE Drizzle | REVIEW_FAILED | R06 仍有 1°极区约 5–12% 面积/通量闭合误差，不可接受 |
| FAST Drizzle | EXPERIMENTAL_INVALID_EVIDENCE | R06 基准存在参考自证、面积换算错误和负载不足，结果不可用于合并 |
| HISS 容器设计 | FROZEN_DESIGN | 前置 Header + 独立 attachment 子块；子块级 codec/transform |
| HISS 实现 | IMPLEMENTED_UNREVIEWED | 需修复临时池 flush/close 错误处理和失败清理 |
| HISS Browser | IMPLEMENTED_UNREVIEWED | 后续用正式 HISS 验证按 Tile 读取 |
| Stage2 | OUT_OF_SCOPE | 后续按最终 Stage1/HISS 标准修改 |
| ACR | INDEPENDENT_BRANCH | 底层计算独立工作线；本 Wiki 不定义其内部设计，本轮禁止接触 |

## R06 审核结论

- “12% 是球面固有效应”结论错误：若完整 drop 未截断，目标 HEALPix 像素构成球面分区，则重叠面积之和必须回到 drop 面积。
- `KI-001` 未经用户确认，不能写成“用户已接受”。
- 同一候选查询同时供 PRECISE 和 FAST 使用，不能证明候选查询无漏选。
- R06 测试通过放宽极区容差、跳过极点和把失败改为 `KNOWN_LIMITATION`，不满足硬验收。
