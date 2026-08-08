# Phase1 Final Closure V3 状态（2026-08-08）

控制包：`AstroCS_Phase1_Final_Closure_V3_PSF_XPSD_HiPS.zip`（SHA256
`11b57baddcd181129be23f92fc1921c57b9874946607b21bdc8b4b37b7ec869d`）

## 已通过 Gate（有原始日志/产物证据）

| Gate | 结果 |
| --- | --- |
| G1 PSF 坐标契约 | phase scan 0.000px / seed 0.000px / Photutils p95 0.0103 / 椭率 0 / FP32/FP64 0 |
| G2 星点链 | star_measurements=拟合中心；PlateSolve 消费拟合中心；star_id 全链唯一/零丢失 |
| G3 XPSD | 1000/1050 匹配；官方线性解码形状残差 median 0.21%；C++ vs GaiaXPy \|dG\| p95 0.00063 |
| G4 HiPS 直写 | Drizzle→AIO 无 HISS 中转；float support；CFITSIO 4.6.4 唯一 AIO；流式 API |
| G5 HiPS 标准 | hips_version=1.4；3 独立子产品；hierarchy 完整；MOC 匹配；Hipsgen LINT/CHECK/CHECKDATASUM 通过 |
| G6 Reader/Verify | AIO HiPS Reader；HIPS_VERIFY 生产末端；HISS 非生产依赖 |
| G7 Trace | pixel/star/XPSD lineage；DRIZZLE→HIPS_VERIFY 顺序；HISS_VERIFY 不出现 |
| G8 Robustness | WSL ASan/UBSan/LSan 0 错误（发现并修复 gaia_client Linux 枚举缺参）；映射 Oracle mismatch=0 |
| G9 Real | T2(13 tiles)/T3(14)/T4 crop FP32+FP64(24)/T4 全帧 FP32(285 tiles, 1947 SNR) |
| G10 Governance | 逐最小任务 commit；ACR/FAST/Stage2 未触碰；astro_toolkit 保留 |

## 完整 T4 FP32（唯一一次）

- Drizzle core：39.626s（16.2M 源像素 → 61.6M HEALPix 像素，285 Tile）
- HiPS 直写（含 hierarchy/finalize）+ HIPS_VERIFY：0.70s
- Stage1 总计：约 61s（READ 0.08 / CAL 0.59 / PSF 1.91 / PS 2.70 / PM 0.62 / DRIZZLE 54.7 / VERIFY 0.70）

## 未执行项（如实记录）

1. Aladin GUI smoke：环境无 GUI，未执行；
2. Astrometry.net 外部求解器：未安装，未执行；
3. Browser 主后端 HiPS：Qt 改造未完成（仍以 HISS 为后端）；
4. T1 真实数据：testdata 无 T1 帧，占位。

## 判定

核心科学/数据流/性能全部通过。上述 4 项未执行项完成或经审核豁免前，
Phase1 状态为「核心通过、冻结待审核确认」；不得标记为「彻底冻结」。
