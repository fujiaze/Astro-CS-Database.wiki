# AstroCS Wiki

本 Wiki 是 AstroCS 的唯一权威设计来源。

## 当前阶段

当前只完成和验收 **Stage1**：

```text
单色 Light
→ 三选一校准
→ PlateSolve
→ 复用同一批星点做 PSF
→ Gaia BP/RP 光谱积分测光校准
→ 稀疏 SNR 控制点
→ 确定 NSIDE
→ HEALPix Drizzle
→ HISS
```

Stage2 当前不参与设计约束，后续必须适配最终 Stage1/HISS，而不是反向限制 Stage1。

## 当前实现状态

- 当前上传修复交付未通过审核。
- PRECISE Drizzle 仍存在几何、候选像素、NSIDE、测光契约等阻断问题。
- HISS Reader/Writer 仍存在容器、occupancy、RAW 回退和严格校验问题。
- FAST Drizzle 尚未进入正式代码，只允许在独立实验分支开发。
- 在下一次审核通过前，任何 Agent 不得把上述模块标记为已完成或可合并。

## Wiki治理

- 已冻结设计只写在 Wiki。
- 控制包、审计报告和实验报告不得形成并列规范。
- 每次交付必须包含完整、最新、无历史副本的本地 Wiki。
- 本地 Wiki 与在线 Wiki 必须保持同步；无法同步时必须明确标记。
