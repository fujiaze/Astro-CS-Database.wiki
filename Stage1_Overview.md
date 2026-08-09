# Stage1总览

## 输入

只接受单色数据；Light、Master Bias/Dark/Flat及参数由调用方明确提供。CLI不负责分组、Session、设备分类、Master制作、overscan、裁剪、CFA或Debayer。

## 固定流程

1. 校准；
2. 星点检测并交给 PSF 拟合（PSF 中心进入 PlateSolve）；
3. PlateSolve（消费 PSF 拟合中心）；
4. Gaia 光谱积分与当前波段响应，完成统一相对测光校准；
5. 生成稀疏 SNR 控制点（携带 stable star_id / quality_flags / photometric_status）；
6. 选择 NSIDE；
7. PRECISE Drizzle 到 NESTED HEALPix；
8. **HiPS 1.4 直写**（Drizzle→AIO，signal/support + SNR Catalogue 三子产品，无 HISS 中转）；
9. HIPS_VERIFY + Browser（HiPS→AIO Reader）验证。

## 硬错误

文件不可读、非单色、维度/通道不匹配、必需Master缺失、WCS失败、NSIDE非法、pixfrac不在 `(0,1]`、Gaia测光未完成却生成正式 HiPS、输出写入或完整性验证失败。
