# SNR

SNR是Stage1必需阶段。

## 精度

FP32模式全部SNR科学值为float32；FP64模式全部为float64。local_ipix保持uint32。

## 对账

FP32与FP64每个输入星点必须使用稳定ID，记录：

- PSF状态；
- WCS状态；
- Tile/local_ipix；
- 最终状态；
- 唯一丢弃原因。

总数差异不能简单归为“数值差异”。
