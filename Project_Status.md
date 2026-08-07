# Project Status

## Phase1状态

**重新打开：等待数据流最终验证。**

Drizzle科学核心、HISS I/O和完整Stage1性能已有通过证据，但本次独立数据流审核发现：

- PipelineFrame cache畸形输入可触发约16 GiB异常分配；
- cache失败加载会破坏原Frame；
- block move接口类型验证不一致；
- FP64星点数据被缩窄并丢失饱和列；
- FP64 SNR来源仍为float；
- RAW SNR模型存在未对齐读取；
- 活动配置目录仍混有旧Schema配置。

在这些BLOCKER修复并完成本Wiki规定的合成/真实数据矩阵前，不得将Phase1标记为彻底冻结。
