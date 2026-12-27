---
description: 查看会话状态、熔断/锁定/二次验证状态、最近事件与快照时间（只读本地）
argument-hint: "[normal|margin]"
---

# /a-stock-trading:status

1. `profile`：用户说信用/两融用 `margin`，否则 `normal`。
2. 调用 `trading_status(profile)`。该工具只读本地数据库，不访问券商。
3. 向用户说明：
   - `broker_state.state`：`normal` / `cooldown` / `locked` / `verification`；`reason_text`、服务端原文、`retry_after`（剩余暂停时间）。
   - 会话：`session_open`、`logged_in`、`last_rx`、`last_activity`（会话 5 分钟无券商读取自动回收，30 秒空闲心跳）。
   - 缓存时间：`last_snapshot_at`、`last_sync_at`、`data_as_of`。
   - 最近事件（已脱敏）：只摘要关键事件，不展示验证码/密码。
4. 若状态为 `cooldown`：提示可等待到期，或在用户明确确认后使用 `/a-stock-trading:unlock`。
5. 若状态为 `locked`：提示检查 `a-stock-cli config` 或官方 App，不自动重试。
6. 若状态为 `verification`：提示使用 `/a-stock-trading:verify` 按引导输入口令/动态码。
