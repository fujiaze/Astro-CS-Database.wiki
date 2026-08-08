# Project Status

## Phase1状态

**V3 生产链闭合候选：核心 Gate 全部通过，3 项外部/UI 项未执行，待审核确认。**

Phase1 Final Closure V3（控制包 11b57bad）已交付：

- **PSF/星点链**：PSF 坐标契约修复，star_measurements/PlateSolve 消费拟合中心；
- **XPSD 官方解码**：PCL `EncodedStarSPData`（F=byte*fluxMul+fluxMin），
  1000/1050 匹配，形状残差 0.21%；
- **HiPS 直写生产链**：Drizzle→AIO（CFITSIO 4.6.4，无 HISS 中转），
  3 独立子产品 + hierarchy + MOC + SNR Catalogue，HIPS_VERIFY 生产末端；
- **Sanitizer**：WSL ASan/UBSan/LSan 可移植核心 0 错误；
- **Hipsgen**：LINT（1.0 compatible）/CHECK/CHECKDATASUM 通过；
- **映射 Oracle**：astropy-healpix 独立验证 31748 像素 mismatch=0；
- **真实数据矩阵**：T2/T3 全帧、T4 crop FP32/FP64、T4 全帧 FP32（285 tiles，
  1947 SNR）全部 HIPS_VERIFY 通过；
- **Trace**：star_id/dr3sp_id lineage 零丢失，DRIZZLE→HIPS_VERIFY 生产顺序。

**未执行项（如实记录，不冒充通过）**：

- Aladin GUI smoke（环境无 GUI）；
- Astrometry.net 外部求解器（未安装）；
- Browser 主后端迁 HiPS（Qt 改造未完成，仍以 HISS 为后端）；
- T1 真实数据（testdata 无 T1 数据，占位）。

详细证据见 `Phase1_Final_Closure_V3_Status`。在这些项完成或正式豁免前，
Phase1 标记为 **核心科学/数据流通过、冻结待审核确认**；HISS 已正式
deprecated（仅 validation.legacy_hiss_compare=true 时写出）。
