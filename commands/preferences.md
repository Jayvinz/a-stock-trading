---
description: 查看或修改提醒偏好（仓位上限、总仓位上限、最低现金、最大回撤、委托状态变化、信用维持担保比例下限）
argument-hint: "[get | set <key> <json> | reset] [normal|margin]"
---

# /a-stock-trading:preferences

总是调用 MCP 工具 `trading_preferences`，`profile` 默认 `normal`（信用/两融 `margin`）；`maintenance_ratio_min` 仅 `margin` 可用。

1. **get**（默认）：调用 `trading_preferences(profile, action="get")`，展示每个偏好的 `enabled` 与阈值及默认值。
2. **set**：
   - 键名：`position_weight_max`、`total_position_max`、`cash_min`、`daily_drawdown_max`、`order_status_change`（`margin` 额外 `maintenance_ratio_min`）。
   - 值示例：`{"enabled": true, "max": 0.30}`、`{"enabled": true, "min": 10000}`、`{"enabled": true}`。
   - **先调用 get 拿到当前值，向用户展示变更 diff 并等待明确确认**，然后才调用 `trading_preferences(profile, action="set", key, value)`。
   - 范围非法时引擎会报错，不静默修正；把错误原文转告用户并请重新输入。
3. **reset**：先确认，再调用 `trading_preferences(profile, action="reset")` 恢复默认（全部关闭）。
4. 临时阈值检查不要写入偏好，改用 `/a-stock-trading:risk` 搭配 `trading_risk_check` 的 `overrides`。
5. 偏好只基于券商数据，不含价格类偏好（到价、止损止盈）。
