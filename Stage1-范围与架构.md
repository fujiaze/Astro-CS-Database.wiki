# Stage1 范围与架构

## 1. 固定流水线

```text
Monochrome Light
→ Calibration
→ PlateSolve
→ Reuse detections for PSF
→ Gaia spectral integration / photometric calibration
→ Sparse SNR controls
→ Explicit or automatic NSIDE
→ HEALPix Drizzle
→ HISS
```

各步骤的科学语义必须保持确定性。未明确授权时，不得调整步骤顺序或增加隐式处理。

## 2. CLI与GUI边界

### CLI负责

- 读取用户明确给出的单色 Light 和 Master；
- 按明确模式执行校准；
- PlateSolve、PSF、Gaia测光、SNR控制点；
- NSIDE确定；
- Drizzle与HISS写入；
- 硬错误检查与稳定错误码。

### CLI不负责

- 文件分组；
- Master自动匹配；
- Session、日期、设备、滤镜组织；
- 主校准帧制作；
- Overscan、裁剪、坏点工作流；
- CFA/Bayer、Debayer、多通道处理；
- GUI警告和交互确认；
- Stage2调度。

上述职责属于未来GUI或外部工具。

## 3. 输入限制

Stage1只接受单色数据。

- 任一生产入口检测到通道数不等于1时必须硬报错。
- 不允许低层接口静默选择第一个通道。
- 不允许把彩色或CFA输入伪装成单色继续处理。

## 4. 数值精度

- 校准数据至少 float32；
- WCS/SIP、球面几何、面积、权重与累加器使用 float64；
- HISS主signal写入 float32；
- support内部float64，写入uint8；
- 不允许半精度、整数近似或有损压缩改变科学数据。
