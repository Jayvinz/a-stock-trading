---
description: 解除券商访问熔断或锁定状态（需用户明确确认，不触发登录）
argument-hint: "[normal|margin]"
---

# /a-stock-trading:unlock

1. `profile`：信用/两融用 `margin`，否则 `normal`。
2. 先调用 `trading_status(profile)`，向用户展示当前 `broker_state`（`cooldown`/`locked`）、原因与 `retry_after`。
3. 明确告知：解锁会清除本地熔断/锁定状态，**不会**立即登录；下一次访问券商时仍可能再次触发券商风控或锁定；请确认已检查官方 App 状态。
4. 只有用户明确回复确认（如“确认解锁”）后，才调用 `trading_unlock(profile, confirm=true)`。
5. 返回结果：展示 `unlocked`、新 `state`；提醒用户下一次 `/a-stock-trading:sync` 或 `/a-stock-trading:snapshot` 才会重新尝试登录。
6. 若用户未确认，不要调用带 `confirm=true` 的工具。
