# 本轮验收

## JSON入口

运行命令只有`orchestrator.exe <json>`；无REPL、run/run-batch、复杂科学子命令或CLI覆盖；有正式Schema，未知字段和错误组合拒绝；路径相对JSON目录；模板可直接复制。

## Python

生产Python wrapper/adapter/CLI为0；保留Python都有非生产标记；无Python环境仍可运行生产编排器。

## 真双精度

FP32各阶段真实binary32，FP64各阶段真实binary64；类型证据自动生成；FP64日志不得再出现data float32；FP32 Drizzle不得用double累计；HISS/Reader/Browser/SNR对称支持两种dtype。

## 验证

模块合成、组合链和一张单帧逐Gate通过；不运行第二张真实帧或批量。HISS执行全Tile验证。所有结果来自同一main HEAD，无BLOCKER才提交审核，但不得自行宣称整个Phase1完成。
