# PRECISE Drizzle

PRECISE是唯一生产几何路径，FAST暂停。

FP32模式的WCS/SIP、边界、球面裁剪、面积和累计均为binary32；FP64对应全部为binary64。不得共享固定double内核后只改变输出类型。

固定几何矩阵分别运行两种模式，报告raw overlap、drop area、candidate false negatives、flux closure、ULP、绝对/相对误差和NaN/Inf。FP64执行既定严格门；FP32门限基于binary32实验分布提交审核，不得自行冻结。
