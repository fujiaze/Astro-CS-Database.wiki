# HISS

HISS语义保持不变。

本轮补齐：

- signal_dtype；
- snr_dtype；
- metadata_float_dtype；
- numeric_schema_version；
- FP32/FP64对称Reader；
- Browser实际dtype路径；
- 写前/写后科学摘要。

无SNR子块的Tile是合法NOT_PRESENT，不应记录成读取失败。存在但损坏的SNR子块必须硬失败。

PRECISE重构后Writer应接受已完成的Tile累加块直接流式写入，避免全局leaf map。
