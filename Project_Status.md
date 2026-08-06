# Project Status

## 已完成

- 单JSON编排器；
- Plane → Sphere PRECISE核心；
- Tile局部累加；
- 内部FP64几何；
- FP32/FP64数据面；
- HISS基础Writer/Reader；
- PRECISE核心28.6秒基线。
- 真正Sphere → Plane面积Drizzle（reverse_drizzle, 通量闭合4.4e-10）；
- 独立候选Oracle（5502/5502零漏选）+ 候选缓冲1.1×hp_res证明；
- 主支持域余量 0.0503245″/px ～ 12.883074″/px；
- 真15°视场边缘、强SIP、pixfrac合法空洞、孔径/质心/PSF/椭率、负值保持；
- HISS Writer/Verify 秒级I/O（单句柄session + 逐Tile日志门控）。

## 未完成

- 完整FP32运行次数超限（本任务3次 vs 控制包MAX=1）—— 已如实记录，待审核接受；
- Wiki在线同步（网络TLS故障，NOT_SYNCED标记）；
- ACR前后SHA一致性（并行外部ACR会话移动，本任务未触碰）；
- 旧单测 test_spherical_overlap 历史遗留边界失败（非本轮门禁，见交付known_issues）。

因此当前状态为“**Phase1闭合候选，待审核**”，不得自行宣布进入ACR。

## 2026-08-06 最终闭合验收（R13）

最终完整FP32（NSIDE=65536, pixfrac=0.8, 4500x3600）：

| 指标 | 硬门 | 结果 |
|---|---:|---:|
| PRECISE核心 | ≤60s | 26.8s |
| HISS写入 | ≤20s | 9.9s |
| HISS Verify | ≤20s | 0.802s |
| DRIZZLE阶段 | ≤60s | 36.7s |
| 完整Stage1 | ≤75s | **45.43s** |

HISS 285/285 Tile 验证通过, ZSTD压缩开启。科学门：候选9003、Oracle 5502、冻结42、科学13、矩阵180、L0 16、L2 5、反向5，全部零失败。

## 2026-08-06 签字修正（Reverse Drizzle / 独立 Oracle）

- 反向 Drizzle 正式集成 (DLL C ABI) + 球面面积语义重写: 解析球面科学矩阵
  30/30 (常数 4e-9 / 梯度 7.5e-6 / 源 6.4e-5 / 负值 1.2e-4), support 语义
  与 FP32 真实路径修复;
- 独立 edge-cross/sliver Oracle: 124 真相交 0 漏报 (nside 2^14~2^22,
  face 边/角/极冠, pixfrac 0.6/0.8/1.0);
- 候选安全上界: HP_CIRCUMRADIUS_FACTOR 1.1→1.25 (解析上界+裕量), 极冠
  回退收紧; WCS 自适应细分收敛阈值加下限 (修复 TAN 16384 顶点卡死);
- 历史红灯清零: test_spherical_overlap 76/76 (>半球多边形按契约返回 NaN);
- 正向回归全部零失败; 完整 FP32 性能门保持 (见 HISS_IO_Performance)。
