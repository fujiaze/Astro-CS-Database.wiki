# AstroCS Wiki

本Wiki是项目设计、接口、科学语义、状态和验收门禁的唯一权威来源。

## 当前阶段

Phase1进入：

**非Drizzle短闭合 + PRECISE性能重构。**

先以廉价测试闭合JSON、双精度上游、SNR、NSIDE、HISS和Browser；随后优化PRECISE数据结构与内环。

当前禁止：

- 批量真实数据；
- 反复完整单帧Drizzle；
- FAST；
- ACR接入；
- Stage2。

## 唯一生产入口

```text
orchestrator.exe <stage1.json>
```
