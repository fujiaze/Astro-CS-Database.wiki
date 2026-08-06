# AstroCS Wiki

本Wiki是项目唯一权威标准。

## 阶段边界

- Phase1：单帧平面图像通过Drizzle投影到HEALPix，输出HISS。
- Phase2：多帧HISS积分到HICS并形成球面马赛克。
- Phase3：从球面数据库选区并导出到平面或其他产品。

Phase1生产主线是Plane → Sphere；Drizzle核心必须同时支持Sphere → Plane，但Phase1不负责完整Phase3产品界面。

## 当前状态

Phase1尚未闭合。PRECISE几何核心已经达到可用性能，但反向Drizzle、科学验收和HISS I/O仍有最终BLOCKER。

本轮通过审核后，才可宣布Phase1基础算法闭合并准备下一阶段。
