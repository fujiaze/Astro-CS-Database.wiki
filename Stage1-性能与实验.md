# Stage1性能与实验

## 原则

实验必须使用C++和生产接口，保留原始数据。Agent只能推荐，不能冻结。

## R05实验状态

R05 FAST数据不可用于决策：

- 0.1″、0.5″、1″均错误使用NSIDE=32768；
- 图像仅16—64像素、无SIP；
- PRECISE基准在1°极区失败；
- FAST仍有候选漏选；
- support指标使用未归一化面积。

因此R05的12.37×和0.02%仅作为无效预实验记录，不进入默认值决策。

## R06要求

- 正确NSIDE；
- 强SIP、极区、face边界、RA跨界；
- 候选漏选严格为0；
- 最终signal、归一化support、uint8 support、质心/FWHM；
- wall/CPU/RSS和代表性大图/Tile；
- 原始JSONL/CSV与差分图。
