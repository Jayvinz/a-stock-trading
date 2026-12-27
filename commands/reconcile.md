---
description: 对账：交割单 vs 今日成交差异、资金连续性、持仓连续性、分红送股事件
argument-hint: "[normal|margin] [date=YYYYMMDD]"
---

# /a-stock-trading:reconcile

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）与日期（默认今天）。
2. 调用 `trading_reconcile(profile, date?)`。
3. 向用户逐项解释：
   - `statement_vs_deal`：`statement_only` / `deal_only` / `field_mismatch` 差异列表；
   - `cash_continuity`：期初可用 + 当日净现金流 ≈ 期末可用，展示差异与 `ok`；
   - `position_continuity`：昨日持仓 + 买入 − 卖出 = 今日持仓 的逐代码差异；
   - `dividend_events`：业务名称含分红/送股/红股/股息/利息等的单列事件；
   - `data_gaps`（无昨日快照等）与 `data_as_of`。
4. 需要报告时调用 `trading_render_report(type="reconcile", profile, date, commentary)` 并返回绝对路径。
5. 差异只陈述事实，不自动修改数据库或券商数据；无昨日快照时说明“无对比基线”。
