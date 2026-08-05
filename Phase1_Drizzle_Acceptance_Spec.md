# Phase1 Drizzle Acceptance Spec

## 1. 总体原则

Drizzle 的严格科学验收必须以**合成真值数据**为主；真实 testdata 只作辅助检查、性能与集成验证。

### 原因

- Phase1 的产物是球面 HISS；
- 投影后很多平面域指标若再回投影，会受到第二次插值污染；
- 因此测光、积分、PSF、coverage 等真值验证必须直接基于合成数据与球面真值完成。

## 2. 分层验收框架

### Layer A：数学正确性（硬门）

全部使用合成场景、单 drop、微小 patch 或穷举 Oracle。

必须验证：

1. 候选像素 **false negative = 0**；
2. 单 drop 原始 overlap 面积闭合；
3. 单 drop 通量闭合；
4. overlap / weight / support 合法，无负值、NaN、Inf；
5. Face 边界、RA=0、极区、Tile 边界场景正确；
6. 高畸变局部 patch 正确；
7. Plane → Sphere 与 Sphere → Plane 的局部几何语义一致。

### Layer B：科学保真（主域）

使用合成星点、背景与解析球面真值。

必须验证：

1. 点源总通量；
2. 若干球面孔径内积分通量；
3. 球面质心偏差；
4. PSF 二阶矩 / FWHM / 椭率在允许范围内；
5. 均匀背景保持均匀；
6. 球面梯度背景不被错误扭曲；
7. 不出现无法解释的接缝突变；
8. 负值校准结果不被擅自裁零。

### Layer C：支持域覆盖

用代表点覆盖主支持域，而不是暴力跑巨型笛卡尔积。

包括：

- 采样率代表点；
- pixfrac 代表点；
- 小/中/宽视场代表点；
- TAN、旋转 CD、剪切 CD、典型 SIP、高畸变边缘 patch；
- Plane → Sphere 主路径；
- Sphere → Plane 局部能力验证。

### Layer D：端到端集成

只做极少量真实单帧运行，用于验证：

- 编排器；
- JSON；
- Drizzle → HISS；
- HISS Reader / Browser；
- 性能；
- 整体工程可运行性。

不得把完整真实单帧反复当调试工具。

## 3. 候选完备性

硬门：

`false negatives = 0`

测试场景必须覆盖：

- 12 个 HEALPix base face 的中心、边、角；
- RA=0 跨界；
- 北极与南极附近；
- Tile 边界；
- 高畸变边缘；
- drop 与边界相切、轻微相交、完全包含等情形。

允许 false positives，但必须统计。

## 4. 空洞 / coverage 规则

### 4.1 合法空洞

以下情形允许存在 hole：

- pixfrac < 1 导致的自然 coverage gap；
- 图像边界导致的 partial coverage；
- mask / 无效像素导致的空洞；
- 真正几何上未覆盖到该输出像素。

### 4.2 非法空洞

以下情形必须为零：

- 候选漏选导致的 hole；
- Face / Tile 边界实现错误导致的 hole；
- support 写入错误导致的 hole；
- coverage 预测与真实实现不一致导致的 hole。

硬门：

- `false hole = 0`
- `false fill = 0`

说明：

- 不要求“完全没有 hole”；
- 要求“实际 hole 与独立几何 Oracle 预测一致”。

## 5. 主支持域代表点

### 5.1 采样率代表点

核心代表点：

- 0.1"/px
- 0.2"/px
- 0.5"/px
- 1"/px
- 2"/px
- 5"/px
- 10"/px

并在两端各加入**最近一个 NSIDE 节点对应采样率**作为余量测试点。

### 5.2 pixfrac 代表点

正式主验证：

- 0.6
- 0.8
- 1.0

扩展基础验证：

- 0.5
- 0.25
- 0.1

### 5.3 视场代表点

建议至少覆盖：

- 小视场；
- 中视场；
- 宽视场（接近 15°）。

## 6. Plane → Sphere 与 Sphere → Plane

### 当前主闭合路径

- Plane → Sphere 为本轮主冻结路径；
- 必须达到完整硬门。

### 反向导出能力

- Sphere → Plane 必须有同一 Drizzle 核心/同一语义下的实现；
- 本轮至少完成局部几何正确性、候选完备性和小型合成 patch 验证；
- 不要求在本轮形成完整产品级导出流程。

## 7. 性能门

以参考机器为准，Drizzle 计算核心（不包含无关阶段）的门槛：

### 冻结硬门

- 完整代表单帧 PRECISE CPU：`≤ 60 s`

### 优化目标

- 目标：`≤ 30 s`

### 持续优化规则

只要仍存在：

- 明确热点；
- 不改变科学语义；
- 预计整体收益 ≥ 10%；

则继续优化。

当进一步优化必须依赖：

- FAST 近似；
- ACR；
- 超大重构；
- 或收益已明显衰减；

即可冻结 PRECISE CPU 路径。
