# 治理

当前直接在main推进Phase1，不创建编号或实验分支。ACR独立分支严格隔离。

每轮开始必须检查并优先使用`source/tools/astro_toolkit.py`。所有外部进程必须有明确`timeout_sec`。

任一BLOCKER存在时不得宣称Phase1完成；局部HISS测试不得称为全链路精度闭合；手写CSV不得作为dtype证明；未执行测试标记NOT_RUN；不能把WARN降级为通过。
