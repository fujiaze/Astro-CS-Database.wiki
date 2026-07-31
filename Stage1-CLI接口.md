# Stage1 CLI接口

## 1. 原则

CLI是面向高级用户和未来GUI的低层确定性计算框架。

- 输入文件与参数必须显式提供；
- 不自动猜测分组和Master匹配；
- 合法显式NSIDE直接采用；
- 稳定错误码和机器可读诊断；
- 任何生产入口均不得绕过单色、测光或HISS契约。

## 2. 必需硬错误

至少包括：

- 输入不可读；
- 输入格式不允许；
- 多通道输入；
- 尺寸/通道不匹配；
- 必需Master缺失；
- WCS/PlateSolve失败；
- Gaia测光失败或比例非法；
- NSIDE/pixfrac非法；
- PRECISE几何不收敛；
- HISS写入、校验或原子替换失败。

## 3. Dark回退诊断

最优Dark失败但曝光比例回退成功时：

- 命令整体可成功；
- stderr和机器可读结果必须明确记录回退；
- HISS写入请求模式、实际模式和最终系数。

## 4. Drizzle模式

正式main在FAST审核前只允许PRECISE。

FAST实验分支可以提供：

```text
--drizzle-mode precise|fast
```

但不得将FAST设为正式默认，也不得在本轮合并main。
