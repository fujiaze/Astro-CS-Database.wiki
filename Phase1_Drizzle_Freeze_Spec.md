# Phase1 Drizzle Freeze Spec

## 双向能力

### Plane → Sphere

平面源像素drop经WCS/SIP映射到球面，与HEALPix leaf按真实球面面积重叠分配，输出HISS signal/support。

### Sphere → Plane

HEALPix/HISS/HICS leaf作为球面源drop，与目标WCS平面像素对应的球面footprint按真实球面面积重叠分配。

`skyToPixel()`只用于候选定位，不等于反向Drizzle。

## 反向partial support

唯一正式语义：

```text
output_signal += signal × overlap_area / source_drop_area
output_covered_area += support × overlap_area
```

依据是leaf内均匀覆盖的期望值假设。完整说明见`Reverse_Drizzle.md`。

## 精度

- WCS/SIP、球面边界、候选安全判断、面积和overlap：FP64；
- 输入、累计和输出数据面：可选FP32或FP64；
- 不要求80-bit；
- 不要求在HISS中记录内部几何精度。

## 支持域

- 核心采样：0.1″/px～10″/px；
- 节点余量：0.0503245″/px～12.883074″/px；
- 主支持视场：对角≤15°；
- pixfrac默认0.8；
- 主验证pixfrac：0.6、0.8、1.0。
