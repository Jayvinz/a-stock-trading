---
description: 检查当前持仓是否触发提醒偏好（仓位占比、总仓位、最低现金、回撤、委托状态变化、信用维持担保比例）
argument-hint: "[normal|margin] [--temp key=value]"
---

# /a-stock-trading:risk

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）。
2. 调用 `trading_risk_check(profile)`；若用户想临时试用某个阈值（如“假设单只上限 20% 查一下”），构造 `overrides` 传入（JSON 对象，例如 `{"position_weight_max": {"enabled": true, "max": 0.2}}`），**overrides 不落库**。
   - 若用户想永久修改偏好，转到 `/a-stock-trading:preferences`（先 get 展示 diff，再确认 set）。
3. 向用户展示：
   - `hits`：偏好项、标的、当前值、阈值、严重级、说明；逐条陈述事实。
   - `skipped`：未计算的偏好及原因（如“缺少市值字段”“无对比基线”“偏好未启用”）。
   - `snapshot`（数据截至时间）与 `data_status`；熔断/锁定/验证状态按 SKILL.md 说明。
4. 不预测行情、不给出买卖建议；阈值只是用户设定的提醒规则。
5. 错误处理（`verification_required` / `cooldown` / `locked` / `login_failed`）按 `skills/a-stock-trading/SKILL.md` 的错误表转述并给下一步。
