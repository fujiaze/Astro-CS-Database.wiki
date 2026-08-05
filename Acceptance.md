# 本轮验收门禁

> **2026-08-05 冻结取代**：Drizzle Phase1 最终验收清单见
> [Phase1_Drizzle_Acceptance_Spec](Phase1_Drizzle_Acceptance_Spec) 与
> 控制包 ACCEPTANCE_CHECKLIST；本文保留为 PRECISE 收尾历史门禁参考。

## A：非Drizzle短闭合

- FP32/FP64到NSIDE全部合成测试通过；
- FP32 NSIDE不再丢WCS；
- 上游真正双精度；
- SNR逐点对账；
- HISS SNR/metadata双dtype；
- Browser tiny HISS双dtype；
- 不运行完整Drizzle。

## B：Drizzle科学门

- L0固定矩阵通过；
-候选false negatives=0；
-raw overlap不被归一化掩盖；
-FP64严格参考门；
-FP32误差分布和ULP报告；
-无NaN/Inf；
-不改变累计通量、support、pixfrac、NSIDE和NESTED语义。

## C：Drizzle性能门

在同一机器、同一编译器、同一输入下：

- 1024×1024 FP32相对当前实现至少8倍加速；
- 1024×1024 FP64至少5倍加速；
- 预计完整FP32 Drizzle计算不超过60秒为目标；
- 未达到60秒但已至少5倍加速时不得宣称最终完成，只能提交继续优化；
- 峰值RSS必须实测并显著低于当前多hash结构；
- 只有通过小图门后允许一次完整FP32。

## D：最终一次完整FP32

- 仅运行一次；
- 输出科学摘要与旧PRECISE参考一致；
- Drizzle计算硬上限90秒；
- 目标60秒；
- HISS完整验证通过；
- 不运行完整FP64。

## E：治理

- ACR SHA不变；
- FAST和Stage2不动；
- astro_toolkit使用；
- main单线；
- 所有外部进程有timeout。
