---
name: literature-data-cleaning-standardization
description: 文献数据清洗与标准化：先读单位/数字规则与行身份，编号化规则库做字段映射、单位与格式换算、同义词归一与重复检测；区分“重复记录”与“重复实验”，字面换算不替代科学冲突裁决，每个改动值可沿规则编号回到输入行与原文献出处。
---

# 文献数据清洗与标准化

## 用途与适用条件
把一批**真实文献抽取记录**（不同论文把同一指标写成多种列名、单位和数字格式，且含重复抽取、缺值、未知单位）端到端清洗成可直接统计的数据表，同时交出**行级变更记录**与**待人工确认清单**。
**不适用（明确边界）**：不做统计建模与假设检验；不改写原作者原始实验数据；不把「单位对齐」当作「实验条件相同」；不编造缺失值。

## 输入契约（运行时固定，先读文件再动手）
- `/input/case.json`：`case_id`、`output_contract`（保留其全部字段）、任务元信息。
- `/input/task.md`：任务说明与边界。
- 材料目录中通常有：
  1. **抽取记录表**：来自多篇论文的提取数据（可能含组织方注入的格式差异、重复抽取、缺值、未知单位）；
  2. **单位/数字区域规则**：明确每个指标的单位约定、数字区域/区间规范、允许值；
  3. **行身份（row identity）**：标识每条记录出自哪篇文献、哪个表/段落、哪个实验条件。

## 七条硬规则（违反即失败）
1. **先读规则与行身份**：处理前必须先读取「单位/数字区域规则」与「行身份」定义并建立 `rule_library` 与 `source_schema`；否则不碰数据。
2. **保留原值与出处**：任何改动保留 `original_value + original_unit + source_ref`；原始数值记录不改动（清洗表保留原值列与出处列）。
3. **字面换算 ≠ 科学冲突裁决**：单位对齐**不**表明两条实验条件相同。同一指标（归一后）来自不同来源/条件的值**疑似冲突时**：不合并、不取平均、不擅自选值，列 `conflicts` 并进 `pending_confirmation`。
4. **区分「重复记录」与「重复实验」**：只有「同一 `source_ref` + 同一归一化指标 + 换算后同值」才是重复抽取，可合并；不同来源或不同条件的同名指标是**独立数据点**，一律保留，不合并。
5. **缺失/未知保持空缺**：缺值与未知单位保持空缺并标记，**禁止**编造、禁止用均值/邻居/默认值填补。
6. **追得回**：每个输出值必须能沿「输入行 + 规则编号 + 原文献出处」回到原始材料；工具不敢确认的值单独列入 `pending_confirmation`。
7. **零静默修改**：所有改动写入 `change_records`（`row, before, after, rule_id, reason`）；未留痕的改动不允许出现在输出。

## 六阶段工作流（按序执行）

### Phase 0：材料盘点
1. 读 `case.json` 与 `task.md`，列出抽取记录表、单位/数字区域规则、行身份定义的文件路径。
2. 记录 `input_manifest`：`file, kind, sha256, encoding`；缺材料 → `uncertainty` 说明，不臆造。

### Phase 1：读规则与行身份 → 建规则库
1. 从「单位/数字区域规则」提取每条规则，编入 `rule_library`（见下），每条规则含：`rule_id, name, scope, priority, applies_when, action, fails_when, conflict_with, on_conflict`。
2. 解析「行身份」为 `source_schema`：`source_ref`（文献标识 + 表/段落/行定位）、`condition`（实验条件/组别/时间点）、`metric`、`value`、`unit`。
3. 规则冲突时按 `priority` 与 `on_conflict` 处理；规则库可增删、可追溯。

### Phase 2：字段映射（规得齐）
1. 对抽取记录的列名/指标名做**同义归一**：大小写、中英文、全半角、单位写法、缩写展开（`T/Temp/温度/Temperature` → `temperature`；`Hg/mercury/水银` → `mercury`），归一依据写入 `mapping.evidence`。
2. 处理**拆分字段**（`value_range_low/high`）、**字段缺省**与**版本变化**；无法映射的字段进 `unmapped_fields`，不强行套用。
3. 输出 `field_mapping`：`source_field, canonical_field, evidence, confidence`，附 `unmapped_fields[]`。

### Phase 3：值解析与标准化（换得准）
1. 按 `resources/value_grammar.md` 解析：区间 `5–10 / 5 to 10`、`12.3 ± 1.2`、科学计数法 `1.2e-3 / 1.2×10⁻³`、数量级前缀 `n/μ/m/k/M/G`、复合单位 `mg/L / μg/m³ / kJ/mol`、数值文本混排 `12.3 mg/L`。
2. 用 `resources/unit_conversions.md` 换算到规则规定的标准单位；**记录公式**：`original_value + original_unit → converted_value + target_unit + factor + formula`；精度按原始有效位保留，不擅自四舍五入。
3. 复合单位逐因子换算；前缀按 10 的幂展开；区间值只平移单位、不改变区间语义；`±` 的不确定度随主值同乘因子。
4. 换算失败的字段保留原值 + `uncertainty`，不静默丢弃。

### Phase 4：重复检测与同义词归一（合得对）
1. 先按 `source_ref` + 归一化指标 + 归一化物质分组；
2. **重复记录**：组内 `换算后同值`（或仅大小写/单位写法差异）→ 判定为重复抽取，保留信息最全的一条，其余进 `duplicates[merged]`（记录 `kept_row, merged_rows, reason`）；
3. **重复实验**：`source_ref` 不同或 `condition` 不同 → 独立数据点，**保留全部**，不合并；
4. 输出合并建议与 `pending_confirmation`（疑似重复但证据不足的，交人工）。

### Phase 5：冲突与异常裁决
1. **科学冲突**：同一归一化指标、不同来源/条件、换算后数值不一致（或来源/条件不同而值“恰好一致”）→ 列 `conflicts`（两边 `source_ref + value + unit + rule`），进 `pending_confirmation`，**不裁决**。
2. **异常**：缺失、越界（超规则数字区域）、未知单位、编码错乱 → 逐条进 `anomalies`，附 `location + rule_id + 原值`。
3. 报告缺失率、越界条数、冲突组数、未知单位条数、来源覆盖（每篇文献贡献的记录数）。

### Phase 6：可追溯导出
写入 `/app/output/`：
- `standardized_table.csv`（可直接统计，含 `original_value/original_unit/source_ref/rule_id` 列）
- `rule_library.yaml`（编号化规则库）
- `field_mapping.yaml`（字段映射 + 未映射清单）
- `change_records.json`（行级：`row, before, after, rule_id, reason`）
- `duplicates.json` / `conflicts.json` / `anomalies.json` / `pending_confirmation.json`
- `quality_report.md`（字段级 + 来源覆盖 + 数字与表一致自检）
- `result.json`（见下）

## 规则库模板（编号、优先级、可增删、可追溯）
每条规则至少含：
```yaml
- rule_id: R01
  name: unit_normalize_mass
  scope: unit_conversion   # field_mapping|unit_conversion|missing|outlier|dedup|conflict
  priority: 10             # 数字小者先执行
  applies_when: "unit ∈ {mg, μg, g, kg}"
  action: "convert to g with factor from unit_conversions.md"
  fails_when: "unit unknown or composite with mismatched dimension"
  conflict_with: ""
  on_conflict: "keep original value, add to pending_confirmation"
```
规则来源：材料中的「单位/数字区域规则」+ 本 Skill 的资源表；每条规则编号后**不变**，使任何输出值可引用 `rule_id` 回溯。

## 输出契约（`/app/output/result.json`）
```json
{
  "case_id": "<原样保留>",
  "output_contract": { "<case.json 中原样保留的全部字段>": "" },
  "status": "success|partial|failed",
  "task_type": "literature-data-cleaning-standardization",
  "deliverables": ["standardized_table.csv", "rule_library.yaml", "field_mapping.yaml", "change_records.json", "duplicates.json", "conflicts.json", "anomalies.json", "pending_confirmation.json", "quality_report.md"],
  "result": {
    "input_manifest": [{"file": "", "kind": "", "sha256": "", "encoding": ""}],
    "source_schema": {"source_ref": "", "condition": "", "metric": "", "value": "", "unit": ""},
    "rule_library": [{"rule_id": "", "name": "", "scope": "", "priority": 0, "applies_when": "", "action": "", "fails_when": "", "conflict_with": "", "on_conflict": ""}],
    "field_mapping": [{"source_field": "", "canonical_field": "", "evidence": "", "confidence": "high|medium|low"}],
    "unmapped_fields": [],
    "standardized_table": "standardized_table.csv",
    "conversion_records": [{"row": "", "original_value": "", "original_unit": "", "converted_value": "", "target_unit": "", "factor": null, "formula": "", "rule_id": ""}],
    "duplicates": [{"kept_row": "", "merged_rows": [], "reason": "", "rule_id": ""}],
    "conflicts": [{"metric": "", "a": {"source_ref": "", "value": "", "unit": ""}, "b": {"source_ref": "", "value": "", "unit": ""}, "reason": ""}],
    "anomalies": [{"row": "", "field": "", "issue": "missing|out_of_range|unknown_unit|encoding", "original_value": "", "rule_id": ""}],
    "pending_confirmation": [{"row": "", "issue": "", "why": ""}],
    "quality_report": {"fields": [], "source_coverage": [{"source_ref": "", "records": 0}], "self_consistent": true}
  },
  "sources": [{"location": "<文件/行/列 + 原文献出处>", "quote": "<原值/规则片段>", "confidence": "high|medium|low"}],
  "uncertainty": ["<未映射字段/未知单位/证据不足/需人工裁决项>"],
  "change_records": [{"row": "", "before": "", "after": "", "rule_id": "", "reason": ""}],
  "checks": {"rules_read": true, "original_preserved": true, "duplicate_vs_experiment_distinct": true, "conflicts_flagged_not_resolved": true, "traceable": true, "self_consistent": true}
}
```
`case_id` 原样复制自输入；`output_contract` 字段全部原样保留，不新增冲突字段；`deliverables` 列出本案例实际产出的文件路径（须与 `/app/output` 实存文件一致），供完整性直接核对。

## 执行优先级与交付清单

**文献清洗核心纪律（贯穿全程）**：先读单位/数字规则与行身份再碰数据；缺失不当 0、不静默删除、不编造；字面换算不替代科学冲突裁决；区分「重复记录」与「重复实验」；零静默修改；行级 `change_records`；每个改动追得回（输入行 + `rule_id` + 原文献出处）。

1. **先读实际输入（铁律）**：先 `ls /input`、`ls /app`；读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`；定位并实际读取全部材料文件——抽取记录表、单位/数字区域规则、行身份定义。不依据文件名标签臆测内容，不依据错误领域标签补造数据。
2. **三案例都要闭环**：预算 64 请求 / 900s / 16384 tokens 内，优先保证**每个案例都产出可用的基础交付物**（哪怕 `status=partial` 并写明 uncertainty），再回头增强单个案例；禁止在一个案例上耗尽预算导致其他案例空白。
3. **真实执行**：数据→真实读入并计算（字段映射/换算/去重/冲突/异常报告均由程序从数据表重算）；代码→真实运行并记录命令、退出码、日志；禁止只给文字建议或示例占位。
4. **每案例交付文件清单**（全部落在 `/app/output`）：
   ① 清洗/标准化表：`standardized_table.csv`（可直接统计，含 `original_value/original_unit/source_ref/rule_id` 列）
   ② 变更记录：`change_records.json`（行级 `row/before/after/rule_id/reason`）
   ③ 来源映射：`rule_library.yaml` + `field_mapping.yaml`（字段/规则/出处映射 + `unmapped_fields`）
   ④ 重复/冲突/异常：`duplicates.json` / `conflicts.json` / `anomalies.json` / `pending_confirmation.json`
   ⑤ 处理代码与日志：清洗脚本（真实运行）+ `run.log`（命令 + 版本 + 退出码 + 分步哈希）
   ⑥ 质量报告：`quality_report.md`（字段级 + 来源覆盖，数字与表一致自检）
   ⑦ `result.json`（见下，含 `deliverables`）
5. **交付前自查**：逐项勾选 `resources/execution_checklist.md`；未满足项如实写进 `uncertainty`/`change_records`/`pending_confirmation`，不静默、不掩盖。

## 异常处理（识别并明确说明，不静默）
- **单位无法识别**：保留原值 + 原单位，进 `pending_confirmation`，**不猜换算系数**。
- **同义冲突 / 疑似重复证据不足**：进 `pending_confirmation`，不强行合并。
- **缺失 / 越界**：保持空缺或标记，不编造；越界值保留原值并 `out_of_range` 标记。
- **编码乱码**：转 UTF-8，记录原编码，`anomalies` 留痕；无法恢复字符标 `replacement`。
- **空表 / 全列缺失 / 文件损坏 / 权限不足**：`status=failed` 或 `partial`，写明原因与受影响范围，不覆盖原文件。
- **预算不足（64 次模型请求 / 900s）**：按 Phase 顺序先交付（规则库 + 字段映射 + 换算 + 去重），再增量补冲突报告与导出，`status=partial` 并说明已交付边界。

## 最小调用示例（示例，非正式案例结果）
```text
输入：case_id="demo"，材料为 extraction_records.csv + unit_numeric_rules.yaml + row_identity.csv + task.md。
执行：读规则与行身份 → 建规则库 → 字段映射 → 换算 → 去重（重复记录 vs 重复实验）→ 冲突/异常 → 可追溯导出。
示意输出：T/Temp/温度 归一为 temperature（evidence=单位规则）；5 mg/L 与 5000 μg/L 换算为 5 mg/L（公式 ×1）并留 original_value；
同一文献同一行抽取两次 → 合并为重复记录；两篇文献同一指标不同值 → 列 conflicts + pending_confirmation，不合并；
standardized_table.csv 每行可经 rule_id 与 source_ref 回到输入行与原文。
```
