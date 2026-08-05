# 数值精度

正式模式：

- FP32：全部浮点科学计算、中间缓冲、累计和权威浮点存储使用IEEE binary32；
- FP64：对应全部使用IEEE binary64。

## 本轮顺序

先在不进入Drizzle的模块完成：

- Calibration；
- Star detection/PlateSolve；
- PSF；
- Photometric；
- SNR；
- NSIDE；
- HISS metadata/SNR；
- Browser。

随后在PRECISE重构中实现统一`template<class Scalar>`的WCS、球面几何、候选、重叠和Tile累计。

禁止用固定double内核加float输出冒充FP32。
