# Stage1 范围与架构

> 状态：冻结

本页定义 AstroCS Stage1 的处理边界、固定流程、CLI 职责与输入契约。任何实现与本页冲突时以本页为准。

## 1. 定位

Stage1 CLI 是面向高级用户和未来 GUI 的**低层、确定性计算框架**。

CLI 负责：

- 确定性执行单帧运算；
- 返回稳定结果、状态和硬错误；
- 生成 HISS；
- 提供机器可调用接口。

## 2. 固定流程

Stage1 主线为固定流程，任何阶段不得被"成功但跳过"替代。缺少必需输入或算法失败时返回硬错误。

```text
Monochrome Light
  → 选择的校准路径（见 Stage1-校准规范）
  → PlateSolve（只做一次完整星点检测）
  → 复用同一批星点检测结果给 PSF
  → Gaia BP/RP 光谱按当前滤镜/系统响应积分
  → 完成测光校准
  → 稀疏 SNR 控制点
  → 显式或自动 NSIDE
  → 高精度球面 HEALPix Drizzle
  → HISS
```

相关页面：

- 校准：[[Stage1-校准规范]]
- PlateSolve / PSF / 测光：[[PlateSolve-PSF-测光规范]]
- Drizzle / NSIDE：[[Stage1-Drizzle规范]]
- HISS 输出：[[HISS-格式规范]]
- CLI 入口：[[Stage1-CLI接口]]

## 3. CLI 职责边界

### 3.1 CLI 负责

- 单帧确定性运算；
- 接收显式参数，执行固定流程；
- 返回稳定结果、状态码、硬错误；
- 生成 HISS 文件。

### 3.2 CLI 不负责

以下职责不属于 CLI，由外部 Master 制作工具、GUI 或高级用户承担：

- 文件分组；
- session / date 管理；
- 设备 / 滤镜归类；
- 自动匹配或制作 Master Bias / Dark / Flat；
- GUI 警告和交互确认；
- CFA / Bayer / Debayer / 多通道处理；
- overscan / 裁剪 / 坏点工作流；
- Stage2 及后续多帧叠加。

## 4. 单色输入要求

AstroCS 1.0 Stage1 **只接受单色输入**。

- 输入 Light 必须为单通道；
- 已制作完成的 Master Bias / Master Dark / Master Flat；
- Master Dark 已包含 Bias/Offset；
- Master Flat 已校准并归一化。

**多通道输入必须硬报错，不能静默取第一通道。** 这是不可妥协的硬规则。

不支持：

- CFA / Bayer 数据；
- Debayer；
- RGB / 多通道输入；
- 原始 Bias / Dark / Flat 子帧；
- Master 制作；
- Overscan；
- 裁切；
- session / date；
- 自动分组与匹配；
- Flat Dark 工作流；
- 图像注册；
- 图像叠加。

## 5. Stage2 隔离

当前只开发 Stage1。Stage2、HCSD、全局梯度、多帧排异与叠加、710 帧回归、发布网站实现均**明确停止**，除非用户在本次对话中明确授权。

Stage1 HISS 不保存 Stage2 所需的多帧叠加状态。HISS 是单帧 Stage1 的正式球面数据库，不是调试缓存，也不是 PipelineFrame 快照。

允许并行的唯一旁线：HISS 浏览器适配，因为它用于检查 Stage1 输出。详见 [[Stage1-浏览器检查]]。

## 6. 发布前版本语义

发布前不维护 HISS v1 / v2 等产品版本分支。

- 软件目标统一为 AstroCS 1.0；
- HISS 只有一份正在冻结的正式格式；
- 旧文件和 Python 原型只作为迁移来源；
- 文件内部允许保存 schema fingerprint、feature flags 和布局识别信息，以防错误读取，但不形成面向用户的 v1/v2 路线。
