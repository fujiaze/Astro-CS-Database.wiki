# Phase1 Drizzle Acceptance Spec

## A. 候选完备性

生产候选集合对独立真相集合：

```text
false_negative = 0
```

高NSIDE测试必须覆盖：

- 12 base face中心、边、角；
- NSIDE 2¹⁴～2²²代表节点；
- 采样0.0503245～12.883074″；
- pixfrac 0.6、0.8、1.0；
- RA=0、两极、Tile边界；
- TAN、旋转/剪切CD、SIP边缘。

不得以未经证明的`1.0×resolution`外接半径作为冻结依据。可以：

- 使用严格保守上界；
- 删除不安全中心距离过滤；
- 或用face局部包围盒+guard并在边界回退。

## B. 独立Oracle

Oracle不得调用生产候选函数，也不得完全复用生产overlap函数。

允许使用：

- 独立FP64参考裁剪实现；
- 高密度自适应边界+独立局部投影裁剪；
- 小NSIDE全像素穷举；
- 两种独立方法交叉验证。

## C. 面积、通量和coverage

硬门：

- 单drop raw overlap面积闭合；
- 单drop通量闭合；
- false hole=0；
- false fill=0；
- 合法pixfrac空洞与Oracle完全一致；
- overlap、weight、support无NaN/Inf和非法负值；
- 负输入信号必须保持符号，不得钳零。

## D. 科学保真

全部使用合成真值，在球面域直接评价。

### 点源

- 总通量：FP32数据面相对误差≤1e-4；FP64≤1e-6；
- 2～4 FWHM球面孔径通量误差≤0.1%；
- 质心偏差≤0.01个目标像素；
- FWHM相对偏差≤1%；
- encircled energy偏差≤0.5%；
- 人工椭率增量≤0.005。

### 扩展源

- 均匀表面亮度相对标准差≤1e-4；
- 梯度幅度/方向偏差≤0.1%；
- face/Tile接缝两侧匹配区域均值差≤0.1%；
- 负背景和正负混合场保持符号与总积分。

## E. 真15°视场

保持同一个CRVAL和投影中心，在视场：

- 中心；
- 四边；
- 四角；
- SIP位移最大处；

分别抽取局部patch。

不得通过移动CRVAL把每个patch重新放到切点中心来代替边缘测试。

至少在pixfrac 0.6/0.8/1.0验证coverage和科学指标。

## F. 双向Drizzle

Sphere → Plane必须使用解析球面真值验证：

1. 解析常量球面场；
2. 球面梯度/低阶球谐场；
3. 点源或紧致源；
4. 跨HEALPix face区域；
5. 不同输出WCS、旋转和SIP；
6. FP32/FP64输出；
7. pixfrac 0.6/0.8/1.0。

主要真值是解析场直接积分到目标平面像素。Plane→Sphere→Plane往返只作辅助，不作为唯一正确性证明。
