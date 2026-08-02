# ACR隔离

ACR是独立底层计算分支。禁止checkout、merge、rebase、cherry-pick、读取、复制或依赖ACR源码、Wiki、测试、benchmark和构建产物；禁止删除或移动ACR分支/worktree；禁止用ACR结论改变Stage1规范。

执行前后记录ACR ref、main ref、worktree和Git状态。验收要求：`ACR_REF_BEFORE == ACR_REF_AFTER`。
