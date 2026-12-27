---
description: 周期交易行为审计：成交/费用、已实现盈亏、胜率、盈亏比、换手率、计划执行率、计划外交易、止损执行率
argument-hint: "[normal|margin] [period=week|month|from-to]"
---

# /a-stock-trading:audit

按 `skills/a-stock-trading/references/playbook-audit.md` 执行。

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）与 `period`（默认由用户指定；支持 `all`/`today`/`week`/`month`/`YYYYMMDD-YYYYMMDD`）。
2. 调用 `trading_audit(profile, period?)`，读取指标、计划纪律、`plans`、`off_plan_trades`、`asset_series`、`trades`、`data_gaps`、`definitions`。
3. 写 `commentary`：引用引擎指标与口径（如移动加权成本法、近似止损执行率），明确“数据不足”的项目，不把胜率/盈亏比说成未来收益保证。
4. 若用户需要报告，调用 `trading_render_report(type="audit", profile, period, commentary)`，返回报告绝对路径与摘要。
5. 对话摘要：期间范围、成交与费用、已实现/浮动盈亏、计划执行率与计划外占比、数据缺口。不荐股、不预测。
