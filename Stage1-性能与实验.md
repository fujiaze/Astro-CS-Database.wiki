# Stage1性能与实验

## 1. 先正确后性能

PRECISE功能和数据契约必须先正确。性能优化不能改变数学语义。

## 2. 必须实测

最终提交前提供：

- 各Stage wall time、CPU time、峰值RSS和I/O；
- Drizzle候选查询、边界生成、相交、累加和归并耗时；
- HISS压缩、写入、读取和随机Tile延迟；
- Browser打开、首Tile、首帧和连续读取；
- 测试机器、编译器、构建类型、线程数和数据哈希。

估算值不能冒充实测值。

## 3. 未决工程实验

以下只能实验并汇报：

- codec；
- transform；
- 压缩级别；
- checksum；
- 对齐；
- occupancy候选布局性能；
- 内存池和线程数；
- FAST算法、网格和误差预算。

实验必须使用C++和生产路径，保存原始CSV/JSON和完整命令。

## 4. FAST/PRECISE对比

必须报告：

- 加速比；
- 每drop和整帧通量误差；
- signal绝对/相对误差分布；
- support差异；
- 质心、FWHM和PSF差异；
- 候选漏选数；
- 极区、强畸变、大像素和小pixfrac结果；
- CPU、RSS和线程扩展；
- PRECISE收敛基线。

Agent只能提出推荐，不能冻结或合并。
