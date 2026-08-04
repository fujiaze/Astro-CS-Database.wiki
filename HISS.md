# HISS

模式相关字段至少包括signal dtype、SNR value dtype、precision_mode和numeric_schema_version。support仍为uint8，occupancy与索引仍为整数。

Reader必须提供FP32/FP64对称的tile读取和pixel查询。Browser读取文件dtype并调用对应API，不得把FP64静默转换成FP32。

HISS_VERIFY必须遍历全部Tile，校验Header、目录、required子块、offset/size、checksum、occupancy、signal/support/SNR长度、dtype、metadata、Reader结果和写前参考摘要。只找到一个非零Tile不得判定完整。
