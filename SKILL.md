---
name: relation-graph-arrow-fix
description: 按输入给定的正确关系清单，确定性校正科研流程图、框架图和机制图的箭头端点与方向，并完成横竖版重排；保留全部节点、标签和关系，避免叠字、遮挡、穿框与裁切。产出 figure.png、figure.svg、changes.md、layout.json、relations_check.json 和符合案例契约的 result.json。任务涉及箭头画反、连错对象、横版改竖版、竖版改横版、节点拥挤或关系图重排时使用。
---

# 关系图箭头校正与版面重排

## 必须执行的入口

先读 `/input/case.json`、`/input/task.md`、`/input/relations.json` 和 `/input/capability_scope.json`。`case.json` 中的 `case_id`、`output_root`、`output_contract` 是交付契约；不得凭经验更换必需文件名。

定位 Skill 根目录后直接零参数运行：

```bash
SKILL_DIR=/skills/weekly-skill
python3 "$SKILL_DIR/fix_relations.py"
python3 "$SKILL_DIR/audit_relations.py" /input/relations.json /app/output \
  --json /app/output/audit.json
```

若挂载路径不同，从本文件所在目录调用。也可显式运行：

```bash
python3 "$SKILL_DIR/fix_relations.py" /input/relations.json /input/original.png /app/output
```

零参数模式按 JSON 内容和 PNG 文件头发现输入，优先使用环境变量或 `case.json.output_root`，默认写入 `/app/output`。必须检查命令退出码与真实文件，不能只转述建议。

## 权威顺序与科学边界

1. 正确节点、连接端点、方向和关系含义以 `relations.json` 为准；不从原图视觉位置推断新机制。
2. 目标版面以结构化配置和任务书为准；可选 `--orientation portrait|landscape` 仅在需要明确覆盖时使用。
3. 原图用于提取配色参考，不做 OCR 猜标签，不让生成模型重写科学文本。
4. 不删除、合并、缩写或虚构节点、标签和边。无法解析任一边端点时退出码为 2，并写明阻断原因。
5. 不把自检计划当作视觉实测；PNG 必须重新打开读取尺寸和像素，独立审计必须零发现。

## 确定性工作流

1. **规范化输入**：兼容 `nodes/vertices/objects/entities` 与 `edges/relations/links/arrows/connections`；边支持 `from/to`、`source/target`、数组和字符串箭头；节点支持列表与映射。记录别名、补入节点和默认朝向等问题。
2. **分层与排序**：拓扑分层；有环时保留回边并登记 `cycle_detected`；层内重心排序降低交叉。
3. **无损布局**：按标签长度定框和换行，拼回后与原文逐字对账；宽层拆子行或子列；扩展画布而不是缩删内容。竖版真实 PNG 必须 `height > width`，横版必须 `width > height`。
4. **路由与标签避让**：箭头端点用射线与矩形边交点计算；同层边、回边和跨层边经外侧通道绕行；边标签逐个选择无叠字、无节点遮挡的位置，几何写入 `layout.json`。
5. **字体与渲染**：根据图中实际字符选择具有相应字形的 CJK/Latin 字体；优先生成 Matplotlib PNG，失败后用 Pillow TrueType。同步写出标准 SVG。缺字形或渲染失败必须报告，不能用方框字或占位图冒充完成。
6. **交付与复核**：读取 `output_contract`，将所有必需字段写成路径字符串，同时保留绝对路径和来源哈希；运行独立审计器。

## 自动检查

`relations_check.json` 对每项给出 `required`、`measured`、`pass` 和测量来源。检查包括：

- 节点数、边数与输入一致；
- 标签换行拼回完整；
- 每条边的起点在 source 框边、终点在 target 框边，方向未反转；
- 节点零重叠、边标签不叠字且不遮挡节点；
- 内容位于画布内，横竖版与真实 PNG 尺寸一致；
- PNG 可重开、非空白；
- 实际文本的字体字形覆盖完整。

`all_pass` 只对可核验项求与；N/A 不伪记为通过。成功退出码为 0，有未通过项为 1，输入或渲染不可用为 2。

## 必须交付

| 文件 | 内容 |
|---|---|
| `figure.png` | 实际重排后的关系图 |
| `figure.svg` | 可编辑矢量版本 |
| `changes.md` | 输入来源、逐边对账、自检结果和限制 |
| `layout.json` | 节点框、端点折线、边标签框、画布与字体信息 |
| `relations_check.json` | 可复算检查及诚实性声明 |
| `issues.json` | 警告、错误和默认处理记录 |
| `result.json` | `case_id`、契约路径字段、绝对路径、来源和验证摘要 |

最后确认：契约必需文件均存在且非空；`result.json.case_id` 与输入一致；`figure` 和 `changes` 为契约规定的相对路径；独立审计输出 `AUDIT PASS (0 findings)`。

## 适用限制

本 Skill 不发现新的科学关系，不补造清单中缺失的科学文本，也不承诺保留未在关系清单中声明的原图插图、图例或注释。未在 Illustrator 或 Inkscape 中做外部兼容性验证。节点极多或标签极长时，画布会增大以保持完整性。
