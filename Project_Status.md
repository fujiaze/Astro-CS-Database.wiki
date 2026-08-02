# Project Status

| 模块 | 状态 | 说明 |
|---|---|---|
| Stage1 科学设计 | FROZEN_DESIGN | 以本 Wiki 为准 |
| 校准三路径 | FROZEN_DESIGN | 最优 Dark 失败明确诊断并自动回退曝光比例 |
| PlateSolve/PSF 复用 | FROZEN_DESIGN | 星点检测只执行一次并复用 |
| Gaia 测光 | FROZEN_DESIGN | 比例在 Drizzle 前应用，HISS 保存统一相对测光累计通量 |
| NSIDE/NESTED | FROZEN_DESIGN | 自动 1–2 倍线性过采样；显式合法 NSIDE 原样采用；NESTED |
| PRECISE Drizzle | R07_FIXED_PENDING_REVIEW | R07 修复极区通量闭合(三角形扇剖分+3D切平面drop)、自动NSIDE(3D切向量Jacobian)、候选漏选(独立验证零漏选)；待用户审核 |
| FAST Drizzle | EXPERIMENT_COMPLETED_NOT_FROZEN | R07 实验完成(288 cases)：高NSIDE无性能优势(慢5-17%)，低NSIDE有2×加速但面积闭合9.35%不可接受；参数未冻结，不接入生产默认 |
| HISS 容器设计 | FROZEN_DESIGN | 前置 Header + 独立 attachment 子块；子块级 codec/transform |
| HISS 实现 | R07_FIXED_PENDING_REVIEW | R07 修复临时池 flush/close 错误处理、失败清理和长度溢出检查；待用户审核 |
| HISS Browser | IMPLEMENTED_UNREVIEWED | 后续用正式 HISS 验证按 Tile 读取 |
| Stage2 | OUT_OF_SCOPE | 后续按最终 Stage1/HISS 标准修改 |
| ACR | INDEPENDENT_BRANCH | 底层计算独立工作线；本 Wiki 不定义其内部设计，本轮禁止接触 |

## R07 修复结论

### PRECISE 通量闭合
- 1°极区(3600″)通量闭合误差从 5–12% 降至 1e-5 量级（独立参考验证）。
- 三角形扇剖分 + 逐三角形 S-H 裁剪消除数值误差累积。
- 极区 drop 用 3D 切平面投影构造，避免 cos(dec)→0 导致的 RA 范围爆炸。
- 候选查询独立验证（NSIDE=64, 48 cases）：independent_misses = 0，证明 3.0×hp_res 缓冲无漏选。
- 自动 NSIDE 用 3D 切向量 Jacobian 替代 RA 差分，解决极区和 RA wrap 数值稳定性。

### FAST 实验
- 288 case 完整矩阵（6 像素尺度 × 4 pixfrac × 6 天区 × 2 图案）。
- PRECISE max flux_rel_error = 2.92e-05；FAST max flux_rel_error = 1.21e-01（NSIDE=64 极区）。
- 性能：仅 NSIDE=64 有 1.5×–2.1× 加速；NSIDE≥4096 反而慢 5–17%。
- 结论：FAST 不适合作为生产默认路径。参数未冻结，留待用户决策。

### HISS I/O
- 临时池 fflush/fclose 失败路径统一清理 .partial/.tmppool。
- Header/tile/subblock 长度转换前检查溢出（safe_size_to_u32/u16）。

## R06 审核结论（历史）

- “12% 是球面固有效应”结论错误：若完整 drop 未截断，目标 HEALPix 像素构成球面分区，则重叠面积之和必须回到 drop 面积。
- `KI-001` 未经用户确认，不能写成“用户已接受”。
- 同一候选查询同时供 PRECISE 和 FAST 使用，不能证明候选查询无漏选。
- R06 测试通过放宽极区容差、跳过极点和把失败改为 `KNOWN_LIMITATION`，不满足硬验收。
