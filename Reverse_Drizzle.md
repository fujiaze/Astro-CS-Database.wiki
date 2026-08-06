# Sphere → Plane Drizzle

## 定位

用于后续Phase3区域导出，也可作为底层双向重投影能力。本轮只冻结算法库和基础API，不开发完整Phase3产品界面。

## 禁止替代

不得使用：

- 最近邻；
- 双线性；
- Lanczos；
- 只采样HEALPix中心；
- 目标平面2D面积作为球面权重。

## HISS部分覆盖限制

HISS只保存leaf级support比例，不保存覆盖子形状。对partial support的反向导出采用“覆盖在leaf内均匀分布”假设，并必须在文档和输出provenance中说明该近似。

## 正式实现 (2026-08-06 签字修正)

- `healpix_drizzle/reverse_drizzle.{h,cpp}` 已加入正式 DLL (Makefile SRCS)；
- 正式 C ABI: `hp_drizzle_reverse_run` + `hp_drizzle_reverse_capability` (0x3f) +
  `hp_drizzle_reverse_version` (1.0.0)；
- 球面面积语义: HEALPix leaf 边界自适应细分 + pixfrac slerp 球面收缩 +
  target pixel 球面 footprint (WCS/SIP 自适应边细分) + 球面 overlap
  (目标扇形剖分 + S-H 裁剪 + Girard)；
- signal 按球面面积比例分配; support 按均匀覆盖假设影响 coverage
  (HISS signal 已含 sumFlux, 不重复计入)；
- FP32→FP32 真实 float 累计; FP64→FP64 double 累计；
- 输入严格校验 (nside 2次幂/范围, NESTED, pixfrac∈(0,1], WCS 物理范围,
  长度一致, ipix 越界/重复, support∈[0,1], 单 signal)；
- 统计字段: n_source_leaf / n_target_pixel_touched / n_candidates /
  n_overlaps / total_signal_in/out / total_covered_area_in/out /
  invalid / nonfinite / skipped。

## 验收 (2026-08-06)

- 解析球面科学矩阵 30/30: 常数场信号误差 4e-9, 梯度 7.5e-6, 高斯源 6.4e-5,
  负值 1.2e-4; partial_support coverage 减半精确; fp32/fp64 一致 2e-7;
- DLL C ABI 8/8 (含 FP32 真实路径非全零, 非法输入拒绝);
- 独立 edge-cross/sliver Oracle: 124 真相交 (含 1e-8~1e-4 sliver) 0 漏报;
- 正向冻结回归: 候选 9003 / 独立 Oracle 5502 / 冻结 42 / 科学 13 /
  矩阵 180 / L0 16 / L2 5 全部零失败。
