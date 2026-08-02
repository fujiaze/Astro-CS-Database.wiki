# CLI与Browser

CLI是低层确定性计算框架。未来GUI负责文件组织、匹配、警告和编排。CLI接受明确输入、返回稳定错误码、输出结构化日志、不静默改变科学参数；正式Stage1只生成已完成Gaia测光校准的HISS。

Browser用于检查signal、support、稀疏SNR、metadata、no-data、坐标方向、Tile接缝和局部数值。必须按需读取Tile子块，首次打开不得加载整文件；查询数值必须与Reader直接结果一致。
