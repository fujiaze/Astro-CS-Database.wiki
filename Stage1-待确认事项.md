# Stage1待确认事项

以下仍未冻结：

- HISS各子块默认codec、transform和checksum；
- attachment对齐与缓存策略；
- FAST具体算法、细分/网格参数和允许误差；
- FAST是否作为正式默认模式。

R05实验不足以做上述决定。Agent必须重做C++实验并汇报，不能自行写入冻结设计。

已不再需要“固定5% BITMAP/SPARSE阈值”决策：Writer应比较实际编码体积自动选择。
