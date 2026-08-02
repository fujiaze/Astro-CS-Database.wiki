# Stage1总览

## 输入

只接受单色数据；Light、Master Bias/Dark/Flat及参数由调用方明确提供。CLI不负责分组、Session、设备分类、Master制作、overscan、裁剪、CFA或Debayer。

## 固定流程

1. 校准；
2. PlateSolve并检测星点一次；
3. 同一检测结果交给PSF；
4. Gaia光谱积分与当前波段响应，完成统一相对测光校准；
5. 生成稀疏SNR控制点；
6. 选择NSIDE；
7. PRECISE Drizzle到NESTED HEALPix；
8. 写HISS；
9. Reader和Browser验证。

## 硬错误

文件不可读、非单色、维度/通道不匹配、必需Master缺失、WCS失败、NSIDE非法、pixfrac不在 `(0,1]`、Gaia测光未完成却生成正式HISS、输出写入或完整性验证失败。
