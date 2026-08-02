# PlateSolve and PSF

PlateSolve 内部只执行一次星点检测。解算和 PSF 必须复用同一批检测结果，不允许重复全图检测。输出需要稳定的检测结果接口和无回归测试。
