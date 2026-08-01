# Stage1性能与实验

## 原则

先正确后性能。PRECISE必须是可信科学基线；错误PRECISE上的FAST速度/误差数据无决策价值。

## 构建

PRECISE/reference/test禁止`-ffast-math`。FAST可把相关编译优化作为独立候选变量实验，但必须与标准IEEE构建分别报告，不能混淆。

## C++实验

必须交付完整源码和构建脚本，保存原始JSON/CSV、命令、返回码、wall/CPU/RSS、线程、数据哈希。报告包括通量、signal/support、质心/PSF、候选漏选、极区/畸变/大像素、小pixfrac和线程扩展。

## R04

R04数据仅作为失败诊断：PRECISE基线严重失真、FAST无净加速，禁止用于冻结。
