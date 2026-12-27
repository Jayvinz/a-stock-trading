---
description: 同步账户快照与交割单增量数据到本地数据库
argument-hint: "[normal|margin] [from=YYYYMMDD]"
---

# /a-stock-trading:sync

1. `profile`：信用/两融用 `margin`，否则 `normal`；可选 `from`（`YYYYMMDD` 或 `YYYY-MM-DD`，只补历史交割单起始日）。
2. 调用 `trading_sync(profile, from?)`。该工具会触发一次快照（受 30 秒 TTL 约束）并增量拉取交割单写入 SQLite。
3. 成功时向用户摘要：
   - 快照：`data_as_of`、`last_snapshot_at`（是否命中 30 秒缓存）；
   - 交割单：`statement_range`、`new_trades_statement`；今日成交 `today_deals`、今日委托 `today_orders`、`orders_changed`；`new_trades_total`。
   - `last_sync_at`。
4. 若工具返回错误，按 SKILL.md 错误表处理：
   - `verification_required` → 引导用户使用 `/a-stock-trading:verify`，成功后重试同步一次；
   - `cooldown` / `locked` → 展示服务端原文与建议，不自动重试；
   - `login_failed` → 解释网络/网关/证书/数据异常并给下一步。
5. 同步是只读取数，不会修改券商账户。
