# Phase1 Final Signoff V4 状态（2026-08-09）

控制包：`AstroCS_Phase1_Final_Signoff_V4_SNR_HiPS_Browser.zip`
（SHA256 `5ba1f0b1fcdedf047e09846435883bf11fa9c1821baa8ca730357274ab2c1892`）
启动提示词：在 main 执行本包；V3 主科学链已通过，不重写已验收算法；修 SNR
Catalogue HEALPix 定位/稳定 ID、Browser HiPS 后端，补 Astrometry.net、HiPS 完整
外部检查、T1 和真实同样本 trace；完成后仅重跑一次最终 T4 FP32 并冻结 Phase1。
严禁触碰 ACR、FAST 和 Stage2。

## Gate 结果

| Gate | 结果 | 证据要点 |
| --- | --- | --- |
| G1 SNR HEALPix | PASS | 共享 core；AIO 私有 ang2ipix 删除；astropy-healpix 1,000,000 点 mismatch=0；12 face 全覆盖；Catalogue 997/1947 行逐行 mismatch=0 |
| G2 stable ID | PASS | snr_model v3 携带 star_id/qf/ps；无 i+1；PSF(1111)→SNR(997) subset 证据；Browser snr_id_unique=1 |
| G3 Browser | PASS | HiPS→AIO Reader 后端；headless 2048（crop）/4096（full）查询 mismatch=0；outside_ok 64/64；FP32/FP64 |
| G4 trace | PASS | pixel 链 1024/1024；drizzle 贡献 1024/1024 守恒；leaf 20k readback ≤1e-5；Browser 同样本 mismatch=0 |
| G5 Hipsgen | PASS | signal/support LINT/CHECKCODE/CHECK/CHECKFAST/CHECKDATASUM 真实执行 exit=0；SNR TSV LINT PASS（CHECK 受工具限制，独立空间 Oracle 覆盖） |
| G5 Astrometry.net | PASS | synthetic 扰动盲解 + real T4 crop 剥离 WCS 盲解（31 星，log-odds 179.7） |
| G6 Robustness | PASS | WSL ASan/UBSan/LSan：HEALPix core 1M Oracle、HiPS writer/reader FP32/FP64、corrupt TSV/properties/Moc、catalogue spatial fuzz order7 109,976 点 mismatch=0；全部 timeout |
| G7 Real | PARTIAL(仅 T1) | T4 crop FP32/FP64 PASS；唯一一次 post-fix T4 full FP32 PASS；T1=BLOCKED_EXTERNAL_DATA（详见 inventory） |
| G8 Governance | PASS | README/Wiki 同步；HISS deprecated；ACR/FAST/Stage2 未触碰；astro_toolkit 保留；证据归档 P13-003 |

## 最终唯一一次 T4 完整 FP32（post-fix）

- 输入：Galaxy_Center_T4 Red（4500x3600，180s，pixfrac=1.0，NSIDE auto）
- 结果：exit_code=0；HIPS_VERIFY tiles=285 order=7 snr_points=1947 dtype=float32
- Browser core verify：4096 查询 mismatch=0 outside_ok=64/64 snr_rows=1947 id_unique=1
- SNR 空间 Oracle：1947 行 wrong=0 dup=0 tiles 253/253
- 耗时：DRIZZLE 49.7s / HIPS_VERIFY 0.48s / 总墙钟 58.974s（16 线程）
- post-fix 完整 FP64：0 次（符合限制）

## T1 状态

全盘搜索 `testdata/`、`run/`、证据目录与素材说明：T1 仅占位符，
index.json `not_available`、device profile `no_data`、P11-003 archive `no_data`，
testdata 710 帧全部属于 T2/T3/T4。结论：

```text
BLOCKED_EXTERNAL_DATA: T1 representative dataset unavailable
```

搜索清单：`工程控制/evidence/P13-003/t1_data_inventory.json`。
用户补数据后即可运行 T1 full frame to NSIDE + 1024² crop。

## 判定

```text
Phase1 code freeze candidate = PASS
Dataset-domain freeze = WAITING_T1
HiPS = PRODUCTION
HISS = DEPRECATED
```

未触碰：ACR（SHA 未变）、FAST、Stage2。astro_toolkit.py 保留。
