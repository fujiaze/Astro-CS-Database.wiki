# Stage1 Pipeline

固定流程：

`Monochrome Light → 选择的校准路径 → PlateSolve → 复用星点做 PSF → Gaia 光谱积分/测光校准 → 稀疏 SNR 控制点 → NSIDE → Drizzle → HISS`

CLI 只做确定性运算，不负责分组、自动匹配 Master、Master 制作、CFA、Debayer、overscan、裁切、Session/日期/设备管理和交互警告。输入只允许单色。
