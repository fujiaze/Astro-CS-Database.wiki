# 编排器执行模型

## 唯一生产入口

```text
orchestrator.exe <stage1.json>
```

JSON路径是正式运行唯一位置参数。

## 仅允许的非运行参数

`--help`、`--version`、`--print-schema`、`--validate <json>`。

## 禁止

子命令选择Stage1、CLI科学参数、CLI覆盖JSON、request overrides、默认配置叠加、REPL、run/run-batch、Python生产编排器和子模块独立正式CLI。

## 路径

相对路径一律相对于JSON文件所在目录解析；解析后记录规范化绝对路径。不从当前工作目录猜测，不从目录自动猜Master。原始JSON和规范化配置SHA256写入日志及HISS provenance。
