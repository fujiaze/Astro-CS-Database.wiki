# Phase1 Drizzle Freeze Spec

## 1. 双向定义

### Plane → Sphere

源像素为平面探测器像素drop，依据WCS/SIP映射到球面，与HEALPix leaf计算真实球面面积重叠，输出HISS signal/support。

### Sphere → Plane

源像素为HEALPix/HISS/HICS球面leaf，目标为给定WCS的平面像素。算法必须：

1. 获取源HEALPix leaf的真实球面footprint；
2. 按输入pixfrac围绕leaf中心收缩源drop；
3. 查找目标平面候选像素；
4. 计算球面源drop与目标平面像素球面footprint的真实重叠面积；
5. 按面积将数据分配到目标平面；
6. 输出signal和coverage/support；
7. 支持FP32和FP64数据面。

`skyToPixel()`只是候选定位工具，不等于反向Drizzle。

## 2. 反向数据语义

对于球面源leaf：

```text
covered_area = support_float × A_healpix
surface_brightness = signal / covered_area
```

当`covered_area>0`时，目标平面像素获得：

```text
output_signal += surface_brightness × overlap_area
output_covered_area += overlap_area
```

输出support由`output_covered_area / target_pixel_area`得到。

正式底层接口应接受浮点coverage area；读取HISS时可由uint8 support恢复近似coverage，读取未来HICS时使用其正式coverage语义。

## 3. 精度

- 所有WCS/SIP、球面边界、候选安全判断和overlap面积：FP64；
- 输入/输出数据面：FP32或FP64；
- 不要求80-bit或更高精度；
- 不要求把内部几何精度写入元数据。

## 4. 支持域

### 核心摄影范围

`0.1″/px ～ 10″/px`

### 节点余量验证范围

`0.0503245″/px ～ 12.883074″/px`

其中：

- 0.0503245″对应NSIDE=2²²；
- 12.883074″对应NSIDE=2¹⁴。

### 视场

主支持单帧对角视场≤15°。

### pixfrac

- 默认0.8；
- 主验证0.6、0.8、1.0；
- 扩展能力(0,1]。
