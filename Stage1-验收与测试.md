# Stage1验收与测试

## 1. 完整测试清单

Agent必须扫描并列出全部Phase1正式测试：测试源码、是否构建、是否运行、命令、返回码、通过/失败/跳过。不得只选择10个测试后宣称Stage1零失败。冲突旧测试必须按Wiki更新或从有效源码移除，并记录原因。

## 2. PRECISE强制门

在FAST运行前，PRECISE必须同时满足：

- 每drop面积分割和通量守恒通过；
- 整帧输入/输出通量在冻结容差内；
- 独立C++参考比较通过；
- 自适应细分在连续加密时收敛；
- 候选查询与穷举/独立参考零漏选；
- 不使用`-ffast-math`；
- RA跨界、极区、face边界、强SIP、0.1″到1°和小pixfrac通过；
- 单线程/多线程重复性通过。

R04中PRECISE通量误差中位33.239的结果为失败证据，不得解释为可接受。

## 3. HISS必测

完整科学元数据TLV、FULL/BITMAP/SPARSE往返、实际压缩尺寸选择、三长度字段、显式小端序、未知必需记录拒绝、support严重超限、RAW回退、SNR正式写入、64位offset、安全原子替换和Reader查询一致性。

## 4. 正式Stage1链路

必须直接调用生产Orchestrator：单色、三校准、Dark回退、PlateSolve星点复用、Gaia比例正且只应用一次、完整WCS/SIP自动NSIDE、PRECISE Drizzle、HISS写入和Browser读取。无真实数据E2E时不得声明Stage1完成。

## 5. FAST

只有PRECISE门全部通过后才运行。完整交付benchmark源码、FAST源码、构建脚本、原始JSON/CSV、差分和性能。FAST/PRECISE使用相同输入、编译器基线和参数；任何缺源文件的实验无效。
