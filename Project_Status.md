# Project Status

## 状态表

| 模块 | 当前状态 | 说明 |
|---|---|---|
| Stage1科学设计 | FROZEN_DESIGN | 以本Wiki为准 |
| 校准三路径 | FROZEN_DESIGN | 最优Dark失败明确诊断并回退曝光比例 |
| Gaia积分测光语义 | FROZEN_DESIGN | HISS signal必须已进入统一相对测光坐标 |
| HISS格式设计 | FROZEN_DESIGN | NESTED/ICRS、累计通量、独立子块 |
| R04 HISS实现 | REVIEW_REJECTED | 科学元数据、长度、端序、正式契约仍需修复 |
| R04 PRECISE Drizzle | REVIEW_REJECTED | 基准通量误差不可接受 |
| R04自动NSIDE正式链路 | REVIEW_REJECTED | Orchestrator未使用完整WCS/SIP自适应函数 |
| R04 Browser | IMPLEMENTED_UNREVIEWED | 需内存所有权和真实文件测试 |
| R04 FAST实验 | REVIEW_REJECTED | 基线无效且实验源码不完整 |
| Stage2 | OUT_OF_SCOPE | 本轮禁止修改 |

## R05目标

1. 清理冲突源码、旧测试和旧报告；
2. 修复PRECISE几何、候选查询、通量守恒及独立参考；
3. 将完整WCS/SIP自动NSIDE接入正式Orchestrator；
4. 修复HISS正式测光、TLV科学语义、子块长度和端序；
5. 建立完整Stage1测试清单并真正零失败；
6. PRECISE过门后重做FAST C++实验；
7. 本轮仍禁止合并main。
