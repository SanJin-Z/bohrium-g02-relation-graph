# 来源与修改说明

本提交以公开作品 `pinellia-ai/bohriumai` 中 G02 v2 的确定性关系图实现为基线：

- 仓库：[pinellia-ai/bohriumai](https://github.com/pinellia-ai/bohriumai)
- 基线路径：`edition2026-12/graphics/challenge-1233bebf/v2`
- 基线历史包含公开 attempt 147462（89 分）及随后针对产物落盘路径的 v2 修复；平台公开记录中的 attempt 147579 为 100 分。本文件只说明代码来源，不把他人分数记作本提交成绩。[v2 修复提交](https://github.com/pinellia-ai/bohriumai/commit/8dc3f6116f0b05e68f2b86bd2b8a4522485f1dae) [attempt 147579](https://play.bohrium.com/api/attempts/147579)

保留其核心设计：关系清单作为科学真值、零参数输入发现、确定性布局与渲染、几何自检、独立审计和包外测试。

本提交作出的主要修改：

1. 按图中实际字符选择 Matplotlib/Pillow 字体，检查字形覆盖并报告缺字，避免 CJK 方框。
2. 对同层边、回边和跨层边使用外侧通道路由，减少穿越中间节点。
3. 增加边标签候选位置避让和标签框记录，避免汇聚关系标签叠字。
4. 增加 `font_glyph_coverage`、`edge_labels_clear` 自检及对应问题记录。
5. 将 `result.json` 的契约字段统一为路径字符串，并保留 `changes_detail` 与绝对路径。
6. 重写入口与提交说明，明确验证范围和未覆盖的原图资产。

另参考了 `quetzal-china/bohr-g02-arrow-layout` 公开的跨层边侧通道与汇聚标签防遮挡思路：

- [quetzal-china/bohr-g02-arrow-layout](https://github.com/quetzal-china/bohr-g02-arrow-layout)

本提交未复制其脚本实现。
