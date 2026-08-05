# CLI与Browser

正式科学入口仍为：

```text
orchestrator.exe <stage1.json>
```

Browser双精度验证使用tiny synthetic HISS完成，不得为Browser测试重新运行完整Drizzle。

Qt/Core必须根据文件dtype选择FP32或FP64 Tile、query和拉伸缓冲。显示最终8bit图像可以量化，但权威读取、统计和查询不得先降为float32。
