# Stage1待确认事项

以下项目未冻结，Agent只能实验和汇报：

## HISS工程参数 (DQ-001 ~ DQ-006)

- DQ-001: signal/support/occupancy/SNR各子块默认codec (当前: RAW, 实验有 LZ4/ZSTD 候选)
- DQ-002: transform及其参数 (当前: NONE, 实验有 DELTA_VARINT 候选)
- DQ-003: 压缩级别 (当前: 默认级别, 待真实数据测试后决定)
- DQ-004: checksum算法 (当前: NONE, 实验有 CRC32C 候选, INTERIM_BASELINE)
- DQ-005: occupancy自动选择的tie-break固定优先级 (当前: 等大小时选BITMAP)
- DQ-006: 线程数和内存池配置化 (当前: 固定16线程, 需配置化)

## PRECISE实现参数 (DQ-007 ~ DQ-008)

- DQ-007: 自适应边界细分的最终数值容差 (当前: samples_per_edge 按 60"/600" 阈值选 1/4/8)
- DQ-008: 独立高精度参考实现和收敛门槛 (待建立)

科学目标和"误差受控、候选不漏选"已经冻结，具体数值门槛由实验后审核。

## FAST Drizzle (DQ-009 ~ DQ-012)

- DQ-009: 快速算法选择 (当前: 切平面 gnomonic + 2D 裁剪 + 鞋带公式)
- DQ-010: 边界/积分近似方式 (当前: HEALPix 4角, 源像素自适应采样)
- DQ-011: 误差上限 (实验显示高NSIDE小像素误差可忽略, 大像素/极区误差显著)
- DQ-012: 可接受加速比与正式默认参数 (当前实验: ~1.0x, FAST 复用 PRECISE 多边形构建未实现净加速)

### FAST 实验结果摘要 (2026-08-01)

- 实验分支: experiment/fast-drizzle-r01 (commit e05eb24)
- 用例数: 288 (6 像素尺度 × 4 pixfrac × 6 天区 × 2 图案)
- 候选召回率: 100% (零漏选)
- 加速比: 中位 0.975x (FAST 未实现净加速, 因复用 PRECISE 球面多边形构建后投影)
- 精度: support MAE 中位 3.6e-10 (高NSIDE), signal MAE 在大像素/极区显著
- Agent推荐: FAST 需直接平面实现(跳过球面多边形构建)才能实现加速; 高NSIDE场景精度可接受; 不合并main

方向上计划未来默认FAST并允许关闭，但在实验和审核通过前不得进入main或成为正式默认。

## 需要确认者

用户与ChatGPT审核助手。Agent不得自行冻结上述参数。
