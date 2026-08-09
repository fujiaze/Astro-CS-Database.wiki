# AstroCS Wiki

本Wiki是项目唯一权威标准。

## 阶段边界

- Phase1：单帧平面图像通过Drizzle投影到HEALPix，输出 IVOA HiPS（signal/support + SNR Catalogue 三子产品；HISS 已 DEPRECATED，仅 legacy 对照）。
- Phase2：多帧球面帧积分到 HICS 并形成球面马赛克（Stage2 未完成，本轮未触碰）。
- Phase3：从球面数据库选区并导出到平面或其他产品。

Phase1生产主线是Plane → Sphere；Drizzle核心必须同时支持Sphere → Plane，但Phase1不负责完整Phase3产品界面。

## 当前状态

Phase1 最终签字 V5/V6 归档后：

```text
PHASE1_CODE_FREEZE = PASS
HIPS_PRODUCTION = PASS
PHASE1_DATASET_DOMAIN = WAITING_T1（仅缺 T1 真实数据，外部阻塞）
HISS = DEPRECATED
```

不宣称 PHASE1 全量冻结（FROZEN）；T1 数据补齐并补测后才升级。详细状态见 Project_Status。
