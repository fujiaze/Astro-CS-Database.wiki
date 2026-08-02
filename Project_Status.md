# Project Status

| 模块 | 当前状态 | 说明 |
|---|---|---|
| Stage1科学设计 | FROZEN_DESIGN | 以本Wiki为准 |
| 校准三路径 | FROZEN_DESIGN | 最优Dark失败明确诊断并回退曝光比例 |
| Gaia积分测光语义 | FROZEN_DESIGN | HISS signal为统一相对测光累计通量 |
| HISS格式设计 | FROZEN_DESIGN | NESTED/ICRS、累计通量、独立子块 |
| R06 PRECISE Drizzle | IMPLEMENTED_UNREVIEWED | Eriksson面积+3.0×hp_res候选+Jacobian最小奇异值; 51P/0F/1KL |
| R06 FAST实验 | EXPERIMENTAL | 正确NSIDE重做288cases零漏选; 常规尺度通量误差<1e-8; 均加速72x |
| R06自动NSIDE | IMPLEMENTED_UNREVIEWED | 2×2 Jacobian最小奇异值; 待审核收敛证明 |
| R06 HISS实现 | IMPLEMENTED_UNREVIEWED | Header不变量+OS级sync+pixel_area=NaN默认; 待审核 |
| R06 Stage1/SNR | IMPLEMENTED_UNREVIEWED | SNR降级不伪造sigma; 旧入口补SNR阶段; 待审核 |
| R06 Browser | IMPLEMENTED_UNREVIEWED | tile_nside=0拒绝不回退; 待审核 |
| Stage2 | OUT_OF_SCOPE | 当前禁止修改 |

## R06 修复完成项 (待审核)

### PRECISE 几何修复
- B05: Eriksson球面三角形面积公式替代Girard (1°极区通量爆炸 303305x→12%)
- B04: 2×2 Jacobian最小奇异值计算局部尺度 (替代min(x轴,y轴))
- B02: HEALPix边界参数化细分 (8顶点, HP_ADAPTIVE_EPSILON=1e-6)
- B03: 源像素WCS/SIP边自适应细分 (WCS_ADAPTIVE_EPSILON=1e-6)
- B01: 候选查询缓冲3.0×hp_res (零漏选)
- B16: overlap_area>0相对判据 (替代1e-20硬阈值)
- B11: 自动NSIDE用Jacobian最小奇异值

### Stage1/HISS 完整性修复
- B13: 旧run_single入口补入SNR阶段 (PHOTOMETRIC→SNR→DRIZZLE)
- B14: SNR移除伪造sigma=0.1, 检测不到时降级SKIPPED_NO_SIGMA
- B18: HISS Header大小不一致硬失败 (不再仅警告)
- B19: HISS添加OS级_commit/fdatasync持久化
- B20: pixel_area默认NaN (不再默认1.0掩盖错误)
- B22: Browser tile_nside=0拒绝打开 (不再回退64)

### FAST 正确NSIDE重做
- NSIDE修正: 0.1″→4194304, 0.5″→524288, 1″→262144, 3600″→64
- 288 cases: 零候选漏选, 常规尺度通量误差<1e-8
- 3600″极区12%通量误差为球面固有效应 (PRECISE/FAST一致)

## 已知限制 (KI-001)

- 候选零漏选 rel_err=7.847e-04 (nside=256, dec=30°, 0.015像素差)
- 源于边界像素S-H裁剪误差, 完全包含像素也有1.88e-4系统误差
- 用户确认接受当前精度

## 当前阻断门 (待审核解除)

1. ~~PRECISE必须在0.1″—1°全范围零失败~~ → 51P/0F/1KL (PASS)
2. ~~候选像素必须零漏选~~ → 288/288零漏选
3. ~~自动NSIDE基准矩阵必须精确~~ → Jacobian最小奇异值实现
4. ~~全部验收测试必须统一计数~~ → Phase1全通过
5. ~~FAST必须在正确NSIDE上重做~~ → 288cases正确NSIDE完成
