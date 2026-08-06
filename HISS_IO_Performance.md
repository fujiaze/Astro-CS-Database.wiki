# HISS I/O与Phase1性能

## 1. 性能必须分项

分别报告：

- PRECISE几何核心；
- HISS组织/编码；
- HISS写入；
- HISS Verify；
- 完整Stage1。

不能用核心28.6秒代替Phase1产物耗时。

## 2. Writer要求

- 单次打开临时文件；
- 大缓冲顺序写；
- 正常模式禁止逐子块海量日志；
- 不得每Tile fsync；
- 最终完成后执行一次必要的flush/OS sync；
- 原子替换最终文件；
- 不进行无意义的重复拷贝或二次全文件重写；
- codec/transform/checksum策略按HISS冻结规范执行。

## 3. Reader/Verify要求

- Reader打开文件一次；
- Header和Tile目录解析一次；
- 在同一Reader实例中遍历全部Tile和子块；
- 禁止每读取signal/support/SNR重新打开文件；
- Verify输出汇总，详细Tile日志只在debug模式启用。

## 4. 参考机性能门

针对当前约316MB、285 Tile的真实输出：

- PRECISE核心：硬门≤60s，目标≤30s；
- HISS写入：硬门≤20s，目标≤10s；
- HISS Verify：硬门≤20s，目标≤10s；
- DRIZZLE stage（计算+输出）：硬门≤60s，目标≤45s；
- 完整Stage1：硬门≤75s，目标≤60s。

所有数字取同配置连续3次中位数；完整真实帧最终只运行一次时，其他次数使用固定合成等规模数据完成。
