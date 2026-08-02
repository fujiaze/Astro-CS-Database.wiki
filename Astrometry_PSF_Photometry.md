# PlateSolve、PSF与测光

PlateSolve内部完成一次星点检测，相同结果必须直接传递给PSF和后续需要星点的位置，不允许重复全图检测。

Stage1根据Gaia光谱与当前滤镜/系统响应进行积分，求出本帧测光比例并在Drizzle前应用。

HISS signal表示：**已完成Gaia积分测光校准的统一相对测光累计通量。** 不再称为原始ADU，也不宣称为绝对物理通量。

完整输入图像WCS/SIP只用于源像素到球面的内部映射。HISS空间位置由ICRS、NSIDE、NESTED ipix及Tile父像素确定，不保存完整输入WCS/SIP。
