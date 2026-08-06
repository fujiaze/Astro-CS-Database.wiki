# Project Status

## 当前冻结主题

**Drizzle Phase1 基础算法最终冻结**。

## 已冻结的大方向

- CLI 是底层运算框架；GUI 后续用脚本/编排器驱动 CLI。
- 编排器正式入口：`orchestrator.exe <stage1.json>`。
- Stage1/Phase1 当前以单帧真实运行闭合；批量真实数据与 Stage2 不在本轮。
- HISS 为 Phase1 单帧球面数据库格式。
- HICS 为 Phase2 多帧积分/马赛克数据库格式。
- 内部关键几何计算统一使用 FP64。
- 输入/输出数据面同时支持 FP32 和 FP64。
- 默认 pixfrac = 0.8。
- 主支持域聚焦常见天文成像设备，不以 HST 等极端高采样设备为主要目标。
- 未来可支持球面导出到平面，但本轮生产路径只闭合平面到球面。

## 本轮交付要求

- Wiki 必须同步更新，并作为本地交付包的一部分；
- 交付包必须包含最新源码快照（仅最新版本，不要历史），以及完整审计/验证证据；
- Agent 不得阶段性停下等待确认，除非触发本包定义的停止条件；
- 所有外部进程、网络、构建、长耗时操作必须设置明确超时；
- 必须保留并优先使用 `source/tools/astro_toolkit.py` 及其相关本地工具链，不得遗忘或删除。

## 2026-08-05 Drizzle Phase1 冻结闭合（最终）

- 冻结控制包: `AstroCS_Drizzle_Phase1_Final_Freeze_Pack_2026-08-05`
  （SHA256 2496db457f1bb73404155851a5436f6d419d7ba59155943ae75d71cc44a1567b）
- 执行于 main（不开分支），未触碰 ACR / FAST / Stage2
- 合成验收（代表点，避免暴力矩阵）：
  - 候选 false negative = 0（9003/9003）
  - coverage/hole Oracle: false hole=0, false fill=0
  - 采样率 0.1~10"/px 代表点（含对应 NSIDE）FP64 闭合 <1e-6
  - pixfrac 主域 0.6/0.8/1.0 + 扩展 0.5/0.25/0.1 闭合 <1e-6
  - 视场代表点（小/中/宽 15° 边缘 patch）
  - Sphere→Plane 双向底层：TAN 坐标往返 3.9e-11 px，leaf 覆盖一致
  - HISS Writer/Reader 往返 63320 leaf signal 全一致
- 性能：完整真实单帧（4500×3600 @ NSIDE=65536, pixfrac=0.8）
  Drizzle PRECISE CPU = **28.6s**（硬门 ≤60s，目标 ≤30s）
- 真实单帧集成：Stage1 一次运行 exit=0，HISS_VERIFY 285/285 Tile 通过
  （完整真实帧历史 3 次 + 本轮 1 次 = 4 次，如实计数）
- 补充闭合（checklist 补齐）：
  - Browser 路径：healpix_browser_qt 构建成功并加载 HISS（nside=65536,
    pixfrac=0.8）通过
  - 科学保真（Layer B）：均匀背景表面亮度 rel_std 2.4e-6、点源总通量
    rel 2.8e-10、梯度背景闭合 7e-11（冻结验收 42/42）
- 结论：**Phase1 基础算法（Drizzle/HISS 单帧球面投影）闭合**，
  可进入下一阶段；Phase2/Phase3 不在本轮范围
