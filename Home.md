# AstroCS Wiki

本Wiki是唯一权威设计与状态来源。

## 当前阶段

Phase1继续闭合，但执行方式改为：

合成数据逐模块  
→ 合成数据组合链  
→ 单帧真实数据  
→ HISS Reader/Browser  
→ 性能剖析

当前不运行批量真实数据，不运行710帧回归。

## 唯一生产入口

所有正式Stage1运行只能通过编排器入口完成。子模块不再提供生产Python封装或独立Python CLI。

## 精度模式

- 默认：IEEE 754 binary32，全链路FP32；
- 高精度：IEEE 754 binary64，全链路FP64。

FAST暂停；ACR独立。
