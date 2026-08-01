# Project Status

## 状态表

| 模块 | 当前状态 | 说明 |
|---|---|---|
| Stage1科学设计 | FROZEN_DESIGN | 以本Wiki为准 |
| 校准三路径 | FROZEN_DESIGN | 最优Dark失败明确诊断并回退曝光比例 |
| Gaia积分测光语义 | FROZEN_DESIGN | HISS signal必须已进入统一相对测光坐标 |
| HISS格式设计 | FROZEN_DESIGN | NESTED/ICRS、累计通量、独立子块 |
| R05 HISS实现 | IMPLEMENTED_UNREVIEWED | SCIENCE_METADATA TLV + 三长度 + LE + 测光契约已修复 |
| R05 PRECISE Drizzle | IMPLEMENTED_UNREVIEWED | 通量守恒 rel_err=2.11e-13, 52/52 Gate B验收通过 |
| R05自动NSIDE正式链路 | IMPLEMENTED_UNREVIEWED | Orchestrator使用hp_drizzle_compute_auto_nside完整WCS/SIP |
| R05 Browser | IMPLEMENTED_UNREVIEWED | 内存所有权和真实文件测试通过 |
| R05 FAST实验 | EXPERIMENTAL | 288 cases, 加速比12.37x, 通量误差0.02%, 不合并main |
| Stage2 | OUT_OF_SCOPE | 本轮禁止修改 |

## R05完成项

1. 清理冲突源码、旧测试和旧报告 — Phase1测试清单31项零失败;
2. 修复PRECISE几何、候选查询、通量守恒 — 双路径球面面积(切平面鞋带+Girard), rel_err从3324%降至2.11e-13;
3. 完整WCS/SIP自动NSIDE接入正式Orchestrator — hp_drizzle_compute_auto_nside, 钳位[16, 2^22];
4. 修复HISS正式测光、TLV科学语义、子块长度和端序 — SCIENCE_METADATA required TLV + 三长度字段 + 显式LE + PHOTAPPL/PHOTSCAL/BUNIT硬校验;
5. 完整Stage1测试清单零失败 — 31项测试全部PASS;
6. PRECISE过门后重做FAST C++实验 — 288 cases JSONL, 平均加速比12.37x;
7. 未合并main.
