# PlateSolve、PSF与Gaia测光规范

## 1. 星点检测复用

PlateSolve内部只进行一次全图星点检测。

同一批检测结果必须：

- 用于PlateSolve；
- 传递给PSF；
- 供后续测光步骤复用。

禁止PSF再次运行一套完整全图检测。

## 2. Gaia光谱积分测光

Stage1正式包含Gaia BP/RP光谱积分校准：

```text
Gaia光谱
→ 按当前bandpass响应积分
→ 目录预测通量
→ 与图像恒星测量值拟合
→ 得到光度比例
→ 在Drizzle前应用到图像信号
```

HISS signal必须是：

> 已应用Gaia积分校准的统一相对测光坐标中的累计通量。

它不是ADU，也暂不宣称为绝对物理通量。

正式Stage1 HISS必须满足：

- `PHOTAPPL = TRUE`；
- `BUNIT = ASTROCS_RELATIVE_FLUX`；
- `PHOTSCAL`有限且大于0；
- 同一比例只应用一次。

推荐唯一接口契约：

> Gaia比例由测光模块在进入Drizzle前应用；Drizzle只接收已经校准的signal，并要求`photometry_applied_upstream=true`。

不得同时保留“上游已应用”和“Drizzle内部可选应用”两套含糊路径。

## 3. SNR控制点

每个控制点只保存：

```text
local_ipix : uint32
snr        : float32
```

SNR子块级头部保存一次：

- estimator_id；
- sampling_scale；
- control_count。

SNR控制点不改变signal和support。超出有效覆盖区域、重复local_ipix或无法映射到Tile的控制点必须采用明确错误或确定性处理，不得静默丢失。
