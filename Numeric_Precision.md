# 数值精度

## 模式定义

正式模式只有两种：

### FP32默认模式

- IEEE 754 binary32；
- 所有浮点科学输入转换、计算、中间缓冲、累计量和signal输出使用float32；
- 不允许子模块内部自动升级到float64；
- 不允许使用混合精度累计；
- 编排器未指定时默认此模式。

### FP64高精度模式

- IEEE 754 binary64；
- 所有对应浮点科学输入转换、计算、中间缓冲、累计量和signal输出使用float64；
- 不允许子模块局部降级到float32。

## 不受模式影响的字段

以下继续使用冻结类型：

- HEALPix/Tile/ipix等整数索引；
- occupancy位图或索引；
- support最终存储 `uint8`；
- 校验和、offset、size；
- 枚举和布尔元数据。

如果算法需要临时整数或布尔结构，不属于浮点精度切换范围。

## 统一选择

精度只能由编排器顶层参数选择，例如：

- `--precision fp32`
- `--precision fp64`

内部统一映射到正式枚举。子模块不得接受第二套独立精度参数。

## HISS

HISS必须记录：

- `precision_mode`；
- `signal_dtype`；
- 必要的计算模式版本。

FP32文件signal子块为float32；FP64文件signal子块为float64。

Reader和Browser必须同时支持两种dtype，禁止静默转换后冒充原始类型。

## 构建和优化

- 禁止以fast-math破坏IEEE语义；
- 两种模式都必须有独立测试；
- 不以FP64结果作为FP32通过的替代；
- FP32允许符合binary32能力范围的误差，但必须有独立门限；
- FP64使用更严格门限。
