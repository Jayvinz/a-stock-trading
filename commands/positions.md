---
description: 查看最新持仓与账户快照（代码/名称/数量/可用/成本/现价/市值/浮盈/占比）
argument-hint: "[normal|margin] [refresh]"
---

# /a-stock-trading:positions

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）。
2. 用户要求“刷新/看最新”时调用 `trading_snapshot(profile, refresh=true)`，否则先调用 `trading_positions(profile)`；若无快照错误，则调用 `trading_snapshot(profile, refresh=true)`。
3. 在对话中输出持仓表格或要点：代码、名称、数量、可用、成本价、现价、市值、浮动盈亏、占比；缺失字段显示“—”。同时给出总资产、可用资金、仓位比例、今日盈亏（券商字段）、数据截至时间（`data_as_of`）。
4. 若 `preference_hits` 非空，简要列出命中项（偏好、标的、当前值、阈值、严重级）；若 `skipped` 非空，说明原因（如缺少市值字段/无对比基线）。
5. 错误处理：按 SKILL.md 错误表（`verification_required` → `/a-stock-trading:verify`；`cooldown`/`locked` 展示熔断建议；`login_failed` 给下一步提示）。
6. 不预测、不荐股、不给出交易建议；不暴露原始账号/姓名/股东代码。
