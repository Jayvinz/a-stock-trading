---
description: 每日复盘：资产变动、成交与费用、持仓变化、集中度、计划对照，生成 HTML 报告
argument-hint: "[normal|margin] [date=YYYYMMDD]"
---

# /a-stock-trading:review

按 `skills/a-stock-trading/references/playbook-review.md` 执行。

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）与日期（默认今天）。
2. 调用 `trading_review(profile, date?)`，获取结构化数据（总资产/可用/仓位、`asset_change`、`trades`、`position_changes`、`concentration`、`preference_hits`、`skipped`、`plans`、`off_plan_trades`、`data_gaps`、`data_status`）。
   - 若返回 `verification_required` 等错误，按 SKILL.md 处理；成功后重试一次。
   - 若 `data_status.note` 含熔断/锁定，照常生成报告但向用户说明数据截至时间。
3. 依据 playbook 结论模板写 `commentary`：引用引擎数字，标注是否含出入金、是否无对比基线、计划对照结论（符合计划/偏离计划/未执行/计划外）。不预测、不荐股、不评价对错。
4. 调用 `trading_render_report(type="review", profile, date, commentary)`。
5. 回复：3–5 条复盘要点 + 报告绝对路径 `path` + 数据截至时间与数据缺口。

禁止：把数字覆盖或改写后传给报告；把旧快照说成实时数据。
