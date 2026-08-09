# Project Status

## Phase1状态

**PHASE1_CODE_FREEZE = PASS；PHASE1_DATASET_DOMAIN = WAITING_T1（仅缺 T1 真实数据，外部阻塞）。**

Phase1 Final Signoff V5（控制包 `AstroCS_Phase1_Final_Signoff_V5_HiPS_Layout_Precision.zip`，
SHA256 `d7b4d0e716fa48c801d17daec15e757920a7d8671eac37299bc8e8db43b26441`）已交付：

- **HiPS 标准 tile 排列**：共享 HEALPix core（AIO/Drizzle/Browser 统一），删除
  NESTED local=row-major 私有约定；由 CDS Hipsgen `MAPTILES` 外部 Oracle 逐像素冻结
  （order12 768 tile、201,326,592 像素 mismatch=0）；
- **SNR Catalogue 精度**：FP32/FP64 文本 bitwise round-trip（20014 点 mismatch=0），
  `metadata.xml` datatype 与精度一致，star_id/quality_flags/photometric_status 保留；
- **生产配置**：pixfrac 省略默认 0.8、`output.hips` 唯一正式输出、HISS 仅 DEPRECATED
  legacy、运行日志与 completion 统一 HiPS 术语（orchestrator CLI 233/233）；
- **Metadata 真实性**：实际 UTC 日期、真实 obs_filter/obs_date，不伪造波长范围；
- **互操作验证**：Hipsgen MAPTILES + signal/support 五项（LINT/CHECKCODE/CHECK/
  CHECKFAST/CHECKDATASUM）与 SNR LINT/CHECKFAST 真实逐日志执行；
- **Browser**：HiPS AIO Reader + 共享映射，crop FP32/FP64 与 full 各 2048 查询
  mismatch=0、outside_ok=64/64、SNR id unique；
- **Sanitizer**：WSL ASan/UBSan/LSan 全过（1M 全天 Oracle、writer/reader、corrupt
  输入、DR3SP 219M 源、order7 空间 fuzz、tile 映射 262,144 全量）；
- **真实数据矩阵**：T4 crop FP32/FP64 全过；**唯一一次** post-fix T4 完整 FP32 全过
  （285 tiles / 1947 SNR / DRIZZLE 28.5s / 总墙钟约 52s）；V5 full FP64=0 次；
- **T1**：testdata index 仍 not_available，如实标记 `BLOCKED_EXTERNAL_DATA`。

**判定**：

```text
PHASE1_CODE_FREEZE = PASS
HIPS_PRODUCTION = PASS
PHASE1_DATASET_DOMAIN = WAITING_T1
HISS = DEPRECATED
```

T1 代表数据集（Light + masterBias/Dark/Flat + 素材说明）由用户补充后，即可运行
T1 full frame to NSIDE + 1024² crop 并升级为 PHASE1 全量冻结（FROZEN）状态。

详细证据见 `Phase1_Final_Signoff_V5_Status`。
