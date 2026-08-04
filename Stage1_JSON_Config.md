# Stage1 JSON配置

必需顶层字段：`schema_version`、`pipeline`、`precision`、`input`、`calibration`、`platesolve`、`psf`、`photometric`、`snr`、`drizzle`、`output`、`execution`。

`pipeline`当前只允许`stage1`。Light、Bias、Dark、Flat路径全部在JSON中明确给出；未使用的Master写null。HISS、日志、诊断目录和覆盖策略全部写入JSON。

Schema必须拒绝未知字段、错误类型、缺字段、非法组合、缺文件和输出冲突。CLI不得补字段。
