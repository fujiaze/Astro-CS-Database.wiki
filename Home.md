# AstroCS Wiki

本 Wiki 是 AstroCS 当前全部权威设计、冻结约定和工程状态的唯一来源。工程包中的控制文档只规定本轮执行方法，不另立科学规范。

## 当前阶段

**Stage1 历史归并与 Phase1 闭合。**

当前优先级：将旧 Stage1/PRECISE/FAST 分支的 commit 历史安全归入 `main`；删除旧分支恢复单一主线；暂停 FAST；在 `main` 完成可靠 Phase1；完成后再单独研究 FAST。

## 当前长期分支

- `main`
- ACR 独立分支

不得再保留编号化 Stage1、PRECISE、FAST 或 integration 分支。

## Phase1目标链

单色 Light → 选定校准路径 → PlateSolve → 复用同一星点检测结果进行 PSF → Gaia 光谱积分测光校准 → 稀疏 SNR 控制点 → 自动或显式 NSIDE → PRECISE HEALPix Drizzle → HISS → Reader/Browser 验证。

Stage2不在本阶段范围。
