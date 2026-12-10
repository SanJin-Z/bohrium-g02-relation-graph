# G02 关系图箭头校正与版面重排

按权威 `relations.json` 确定性校正箭头并重排科研关系图，不依赖生图模型猜测科学文本或连接方向。

## 快速运行

```bash
python3 fix_relations.py /input/relations.json /input/original.png /app/output
python3 audit_relations.py /input/relations.json /app/output --json /app/output/audit.json
```

在 Harbor 中优先使用零参数入口：

```bash
python3 /skills/weekly-skill/fix_relations.py
```

可选参数 `--orientation portrait|landscape`。Python 依赖见 `requirements.txt`；SVG 写出仅使用标准库，PNG 优先使用 Matplotlib，Pillow 为兜底。

## 输入

- `relations.json`：节点和正确有向关系，兼容常见键名、列表、映射和字符串边写法。
- `original.png`：原始关系图，用于主色统计；不做 OCR。
- `task.md`：目标横竖版要求。
- `case.json`：`case_id`、`output_root` 和 `output_contract`。
- `capability_scope.json`：由执行代理读取，用于确认允许修改范围。

## 输出

`figure.png`、`figure.svg`、`changes.md`、`layout.json`、`relations_check.json`、`issues.json`、`result.json`。`result.json` 同时给出契约相对路径与产物绝对路径。

## 验证

```bash
python3 selftest/selftest.py
```

测试在包外临时目录生成 18 个场景，覆盖批量运行、内容不变量、跨哈希种子复现和独立篡改审计。需要保留测试产物时：

```bash
python3 selftest/selftest.py --work /tmp/g02-selftest
```

退出码：0 全通过，1 有未通过项，2 输入或渲染阻断。

## 边界

不自行发现科学关系，不补造清单外文本，不声称外部绘图软件兼容性。未由关系清单声明的原图插图、图例和注释不会被 OCR 或生成模型重建。来源和本次修改见 `NOTICE.md`。
