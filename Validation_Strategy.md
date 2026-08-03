# 分阶段验证策略

## 阶段A：子模块合成数据

每个子模块使用小型、确定性、可解析或有独立参考的合成数据验证：

- Calibration；
- PlateSolve接口与错误处理；
- PSF；
- Gaia测光；
- SNR；
- NSIDE；
- PRECISE Drizzle；
- HISS Writer/Reader；
- Browser查询。

每项分别运行FP32和FP64。

## 阶段B：合成组合链

使用小图、固定WCS、固定星表和确定性噪声，依次验证：

1. Calibration→PlateSolve；
2. PlateSolve→PSF复用；
3. PSF→Gaia→SNR；
4. NSIDE→Drizzle；
5. Drizzle→HISS→Reader；
6. Reader→Browser。

## 阶段C：单帧真实数据

只允许一帧，按阶段逐步扩大：

1. 读取与校准；
2. 加PlateSolve；
3. 加PSF；
4. 加Gaia和SNR；
5. 加Drizzle；
6. 加HISS；
7. Reader/Browser。

前一阶段通过后才能进入下一阶段。

## 当前禁止

- T1–T4批量；
- 银心三片批量；
- 710帧；
- 长时间无人监督回归；
- 为了测试性能扩大真实数据规模。
