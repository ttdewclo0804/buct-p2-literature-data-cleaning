# 文献数据清洗与标准化 · 执行自查表（逐项勾选）

提交前逐项勾选；勾不上或无法满足的，如实写进 `result.json` 的 `uncertainty`/`change_records`/`pending_confirmation`，不静默。

## 一、读输入
- [ ] 已 `ls /input` 与 `ls /app`，确认实际文件与路径
- [ ] 已读 `/input/case.json`（取 `case_id`、`output_contract`）与 `/input/task.md`
- [ ] 已定位并实际读取：抽取记录表、单位/数字区域规则、行身份定义（缺任一项已写 uncertainty）

## 二、三案例闭环与真实执行
- [ ] 三个案例都产出了可用基础交付物，未在单一案例耗尽预算
- [ ] 字段映射/换算/去重/冲突/异常报告均由程序从数据表重算，非文字自述
- [ ] 清洗脚本真实运行过，`run.log` 记录命令、版本、退出码、分步哈希

## 三、主结果与映射
- [ ] `standardized_table.csv` 已生成（含 original_value/original_unit/source_ref/rule_id 列）
- [ ] `rule_library.yaml`（编号化规则）+ `field_mapping.yaml`（映射 + unmapped_fields）齐全
- [ ] `change_records.json` 行级留痕：row/before/after/rule_id/reason
- [ ] `duplicates.json` / `conflicts.json` / `anomalies.json` / `pending_confirmation.json` 已生成
- [ ] `quality_report.md` 字段级 + 来源覆盖，数字与表一致（self_consistent=true）
- [ ] 原始抽取记录未被覆盖（原值 + 出处均保留）

## 四、result.json 字段齐全
- [ ] `case_id` 原样复制自输入；`output_contract` 全部字段原样保留
- [ ] `deliverables` 列出本案例实际产出的文件路径（与 /app/output 实存一致）
- [ ] `status` 诚实（success/partial/failed）；`sources`/`uncertainty`/`change_records` 已填
- [ ] `checks` 逐项真实：rules_read/original_preserved/duplicate_vs_experiment_distinct/conflicts_flagged_not_resolved/traceable/self_consistent

## 五、异常如实记录
- [ ] 单位无法识别/同义冲突/疑似重复证据不足/缺失越界/编码乱码/空表/预算不足，已按异常处理并写进 uncertainty
- [ ] 缺失未当 0、未编造；重复记录与重复实验已区分；冲突只标记不裁决；每个改动可沿 rule_id+source_ref 回溯

---

## 最小可交付结果片段（示例）
> 以下为骨架示例，供照抄结构、避免字段漏填；值为示意，非正式案例结果。

```json
{
  "case_id": "<原样保留>",
  "output_contract": { "<case.json 原样保留的全部字段>": "" },
  "status": "partial",
  "task_type": "literature-data-cleaning-standardization",
  "deliverables": ["standardized_table.csv", "rule_library.yaml", "field_mapping.yaml", "change_records.json", "pending_confirmation.json", "quality_report.md"],
  "result": { "standardized_table": "standardized_table.csv", "quality_report": { "fields": [], "source_coverage": [], "self_consistent": true } },
  "sources": [{"location": "/input/extraction_records.csv#L5", "quote": "5 mg/L", "confidence": "high"}],
  "uncertainty": ["<未满足项说明>"],
  "change_records": [{"row": "extraction_records.csv#L5", "before": "5 mg/L", "after": "5 mg/L", "rule_id": "R01", "reason": "单位规范为 mg/L，factor=1，原值保留"}],
  "checks": {"rules_read": true, "original_preserved": true, "duplicate_vs_experiment_distinct": true, "conflicts_flagged_not_resolved": true, "traceable": true, "self_consistent": true}
}
```
