# Gaia Photometry

Stage1 使用 Gaia BP/RP 光谱按当前响应曲线积分，拟合本帧比例并在 Drizzle 前应用：

`Iphoto = kphoto * Ical`

HISS signal 保存已进入统一相对测光坐标系的累计通量，单位标识为 `ASTROCS_RELATIVE_FLUX`，不宣称绝对物理通量。HISS 记录 `PHOTSCAL` 且 `PHOTAPPL=true`。正式 Stage1 不得输出 ADU HISS。
