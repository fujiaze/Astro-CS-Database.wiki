# 验证策略

当前禁止批量真实数据。

1. 每个模块分别执行FP32/FP64类型与ABI合成测试；类型证据由运行时探针或编译期断言自动生成。
2. 执行Calibration、PSF、Gaia、SNR、NSIDE、PRECISE和HISS科学合成测试。
3. 执行合成组合链，比较中间块。
4. 使用同一张真实单帧逐Gate运行read、calibrate、platesolve、psf、photometric、snr、drizzle、hiss_verify、browser_verify。

每个Gate单独JSON、返回码、日志和产物哈希。上一Gate失败不得继续宣称全链成功。
