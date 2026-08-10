# Project Status

## Phase1

```text
PHASE1_CODE_FREEZE = PASS
HIPS_PRODUCTION = PASS
PHASE1_DATASET_DOMAIN = WAITING_T1
HISS = DEPRECATED
```

Phase1代码与HiPS生产链冻结。T1仅属于外部真实数据覆盖缺项。

## ACR

ACR 已合并回 `main`。

Phase2允许调用ACR，但规则仍是：

- 科学语义先由CPU/reference实现冻结；
- 只接入高负载规则计算；
- CPU/GPU后端必须通过同语义数值Gate；
- 不让ACR反向决定科学算法。

## Phase2

状态：

```text
PHASE2 = IMPLEMENTATION
```

正式任务不是HICS，而是：

> 多个Phase1 HiPS的最大覆盖并集上建立一个统一光度模型，
> 之后动态分块把所有覆盖帧校准到统一模型，执行迭代排异和SNR加权叠加，
> 最终直接输出标准HiPS马赛克。

Phase2主要新工作量：

1. coverage union / sparse control sampler；
2. UnifiedPhotometricModel 联合求解；
3. sparse/dense model persistence/evaluator；
4. memory-aware block planner；
5. calibrated sample stack；
6. rejection framework；
7. SNR/support/quality weighted integration；
8. AIO HiPS mosaic output；
9. ACR热点接入；
10. 合成真值 + 成品算法Oracle + 真实马赛克验收。
