# Project Status

## Phase1状态

**Phase1 code freeze candidate = PASS；Dataset-domain freeze = WAITING_T1（仅缺 T1 真实数据，外部阻塞）。**

Phase1 Final Signoff V4（控制包 `AstroCS_Phase1_Final_Signoff_V4_SNR_HiPS_Browser.zip`）已交付：

- **共享 HEALPix core**：删除 AIO 私有错误 `ang2ipix_nest`，AIO/Drizzle/Browser 共用
  `lib/common/healpix/`，astropy-healpix 100 万全天随机点 Oracle mismatch=0（12 base face 全覆盖）；
- **SNR Catalogue 空间定位**：每行 RA/Dec 逐行独立验证 Npix，997/1947 行 mismatch=0，
  无重复 stable star_id；
- **stable ID 闭环**：snr_model v3 携带真实 `star_id / quality_flags / photometric_status`，
  禁止 `i+1` 重编号，PSF→Catalogue lineage 证据；
- **Browser HiPS 后端**：默认 HiPS→AIO Reader（非 HISS），headless 2048/4096 查询 mismatch=0；
- **actual-buffer trace**：pixel/star/Drizzle contribution/leaf readback（1e-5）/Browser 同样本全链；
- **Hipsgen 外部检查**：signal/support 五项 LINT/CHECKCODE/CHECK/CHECKFAST/CHECKDATASUM 真实执行
  exit=0；SNR TSV 产品 LINT PASS（CHECK 受 Hipsgen TSV 目录 preview.jpg 工具限制，用独立空间 Oracle 覆盖）；
- **Astrometry.net 外部 Oracle**：synthetic（扰动盲解）与 real T4 crop（剥离 WCS 盲解）均 PASS；
- **Sanitizer**：WSL ASan/UBSan/LSan 覆盖共享 HEALPix core + HiPS writer/reader FP32/FP64 +
  corrupt TSV/metadata + catalogue spatial fuzz（order7 109,976 点 mismatch=0），全部 timeout；
- **真实数据矩阵**：T4 crop FP32/FP64 全过；唯一一次 post-fix T4 完整 FP32 全过
  （285 tiles / 1947 SNR / 59s，HIPS_VERIFY + Browser + SNR Oracle）；
- **T1**：全盘搜索确认 testdata 无 T1 数据（index/device profile/archive 均 no_data），
  如实标记 `BLOCKED_EXTERNAL_DATA`，不伪造、不用 T2 冒充。

**判定**：

```text
Phase1 code freeze candidate = PASS
Dataset-domain freeze = WAITING_T1
HiPS = PRODUCTION
HISS = DEPRECATED
```

T1 代表数据集（Light + masterBias/Dark/Flat + 素材说明）由用户补充后，即可运行
T1 full frame to NSIDE + 1024² crop 并升级为 `Phase1 = FROZEN`。

详细证据见 `Phase1_Final_Signoff_V4_Status`。
