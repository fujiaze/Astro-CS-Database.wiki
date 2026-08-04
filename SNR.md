# SNR

控制点不得无解释大量丢失。必须报告输入点数、WCS有效点、落入signal覆盖点、落入无signal Tile点、非法坐标点、重复点、最终写入点及每种丢弃原因。任何非零未分类丢失为硬错误。

FP32模式SNR科学值使用float32，FP64模式使用float64，local_ipix保持uint32；HISS记录snr_dtype。
