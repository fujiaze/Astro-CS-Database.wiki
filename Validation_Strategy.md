# 验证策略

> **2026-08-05 冻结取代**：严格科学验收以合成真值数据为主（分层框架
> A/B/C/D、候选 FN=0、coverage/false hole Oracle、主支持域代表点），
> 见 [Phase1_Drizzle_Acceptance_Spec](Phase1_Drizzle_Acceptance_Spec)。
> 真实 testdata 仅作辅助/性能/集成验证，不得作为严格真值来源。

## 非Drizzle模块

只使用：

- 确定性合成数据；
- `stop_after=read...nside`；
- tiny synthetic HISS；
- Browser核心或无头测试。

禁止为了验证上游模块运行完整Drizzle。

## Drizzle开发测试层级

### L0：几何单元

16×16到128×128合成图，覆盖精度、候选零漏选和通量闭合。

### L1：性能微基准

256×256、512×512和1024×1024，固定代表性TAN-SIP与NSIDE。每个版本最多运行三次，报告中位数。

### L2：真实单帧裁剪

从同一张已授权单帧选取1024×1024固定裁剪，FP32与FP64各一次科学比较。

### L3：完整单帧

只有当L1投影和L2结果通过性能门后，允许一次完整4500×3600 FP32运行。

本轮不得进行完整FP64单帧，也不得重复完整FP32。
