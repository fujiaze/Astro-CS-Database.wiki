# Stage1 校准规范

> 状态：冻结

本页定义 Stage1 三种 Dark 校准路径、Master Flat 输入契约、HISS 校准元数据记录要求。任何实现与本页冲突时以本页为准。

相关页面：[[Stage1-范围与架构]]、[[PlateSolve-PSF-测光规范]]、[[HISS-格式规范]]、[[Stage1-CLI接口]]。

## 1. 输入定义

记：

- `L(x,y)`：单色 Light；
- `B(x,y)`：Master Bias；
- `D(x,y)`：Master Dark，已包含 Bias/Offset 成分；
- `F(x,y)`：已校准并归一化的 Master Flat；
- `k_t`：曝光时间比例系数；
- `k`：最优 Dark 系数（拟合得到）。

Master Dark 定义为 `D(x,y) = B(x,y) + D_thermal(x,y)`。

Master Flat 必须在进入 Stage1 前完成校准和归一化。Stage1 不制作、不校准、不重新归一化 Flat。

## 2. 三种 Dark 校准路径

Stage1 提供三种校准路径，由用户/配置显式选择或按规则自动回退。**回退不得静默发生。**

### 2.1 路径 A：标准匹配 Dark

适用条件：曝光时间、温度、Gain、Offset、读出模式等正确匹配的 Master Dark。

```
I_cal(x,y) = (L(x,y) - D(x,y)) / F(x,y)
```

规则：

- Master Dark 已包含 Bias/Offset，**不再单独减 Bias**；
- Master Bias 在此路径中不是必需输入；
- 不裁切负值；
- 不自动增加 Pedestal；
- 不自动把负值夹紧到零；
- 不执行 Overscan 或裁切。

### 2.2 路径 B：曝光时间比例缩放

适用条件：Light 与 Master Dark 曝光时间不同，但可从 FITS 头读取 `EXPTIME`。

```
I_cal(x,y) = (L(x,y) - B(x,y) - k_t * (D(x,y) - B(x,y))) / F(x,y)
k_t = t_L / t_D
```

规则：

- `t_L` 为 Light 帧曝光时间，`t_D` 为 Master Dark 帧曝光时间，均从 FITS 头 `EXPTIME` 读取；
- **Bias 不缩放且只减一次**；
- 只有 `D - B` 乘以 `k_t`；
- 必须同时提供 Light、Master Bias、Master Dark、Master Flat；
- 不允许同时拟合额外二维背景；
- 不允许在校准阶段修改测光尺度；
- 不允许把梯度校正混入暗场缩放。

### 2.3 路径 C：最优 Dark 系数

适用条件：用户请求最优 Dark 系数拟合。

拟合模型：

```
L(x,y) - B(x,y) = c + k * (D(x,y) - B(x,y))
```

最终校准公式：

```
I_cal(x,y) = (L(x,y) - B(x,y) - k * (D(x,y) - B(x,y))) / F(x,y)
```

硬规则：

- 使用鲁棒估计、分区抽样和离群抑制；
- **不得为了该步骤重复执行完整星点检测**；
- Bias 不缩放且只减一次；
- 只有 `D - B` 乘以 `k`；
- 不允许同时拟合额外二维背景；
- 不允许把梯度校正混入拟合。

#### 2.3.1 失败回退

- 最优估计失败时**必须输出结构化诊断**，并**自动回退到曝光时间比例缩放（路径 B）**；
- 回退**不得静默发生**：HISS 元数据必须记录请求模式、实际模式和最终使用的 `k`；
- 曝光时间缺失，或比例回退也无法执行时，**整帧硬失败**。

## 3. Master Flat 输入契约

CLI 对 Master Flat **只做格式层契约校验，不做内容质量修复**。

### 3.1 CLI 验证项（必须）

- 文件可读；
- 属于允许的输入格式；
- 单色（通道数 = 1）；
- 尺寸与通道兼容；
- 样本类型受支持。

### 3.2 CLI 不做项（禁止）

CLI **不对 Flat 像素数据做**以下任何操作：

- 专项质量扫描；
- 重新归一化；
- 阈值判断；
- 修复；
- 替换；
- 钳制。

Flat 的内容正确性由**外部 Master 制作工具和 GUI** 负责。CLI 不替代 GUI 做内容质量保证。

## 4. 数值与错误规则

- 输入科学数据统一转为 float32 内存图像；
- 校准计算不得降低到整数；
- Flat 非有限或绝对值低于冻结阈值时，该像素不可参与正常除法；
- 尺寸不一致、通道数不为 1、必需 Master 缺失时返回硬错误；
- CLI 不负责曝光、温度、Gain、Offset 匹配警报，这些由 GUI 负责；
- CLI 仍需返回稳定错误码和机器可读错误信息；
- 不静默降级。

## 5. HISS 校准元数据记录要求

HISS 必须记录校准相关元数据，至少包含：

- 请求的 Dark 模式（A / B / C）；
- 实际执行的 Dark 模式；
- 最终使用的系数 `k`（路径 B 为 `k_t`，路径 C 为拟合 `k` 或回退后的 `k_t`）；
- 路径 C 的拟合摘要（含是否回退、回退原因诊断）；
- Master Bias / Dark / Flat 标识与哈希；
- Light 标识与哈希；
- `EXPTIME` / `DATE-OBS` / `FILTER` 等传统 FITS 字段；
- 必要的 HISTORY。

详见 [[HISS-格式规范]] 元数据章节。

## 6. WBPP 吸收边界

AstroCS 只参考 WBPP / PixInsight 中以下语义：

- 使用现成 Master 校准 Light；
- 标准匹配 Master Dark 的校准路径；
- Dark Optimization 对纯暗信号分量进行缩放的原则。

不吸收：

- 文件分组、session/date、自动匹配；
- Overscan、裁切、Master 生成；
- CFA、Cosmetic Correction 工作流；
- 注册、Local Normalization、Integration、Subframe Weighting。
