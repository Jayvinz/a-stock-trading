---
description: 二次验证引导：选择验证方式并输入口令/动态码后重新登录
argument-hint: "[normal|margin]"
---

# /a-stock-trading:verify

1. `profile`：信用/两融用 `margin`，否则 `normal`。
2. 先调用 `trading_status(profile)`；若当前并非 `verification` 状态，告知用户当前不需要二次验证（或先触发一次需要验证的操作，如 `/a-stock-trading:sync`）。
3. 若状态为 `verification`，向用户展示可用方式：
   - `0` 通讯密码
   - `1` 校验柜台通讯密码
   - `2` 动态口令
   - `5` 动态口令（玖天卫士）
   - 若服务端提示的是官方 App 本地图形验证码，说明 CLI 不模拟，请用户用官方 App 完成并在网络/环境处理后重试。
4. 请用户在会话中选择方式并提供口令/动态码；**不要**把口令回显在摘要中，也不要写入文件/日志。
5. 调用 `trading_verify(profile, mode, code)`：
   - 成功（`ok=true`）：告知验证成功，建议用户重新执行刚才的操作（如 `/a-stock-trading:sync` 或 `/a-stock-trading:morning`），重试一次即可。
   - 失败返回 `verification_required`：告知“口令错误，还剩 `remaining_attempts` 次机会”，可让用户重新输入。
   - 返回 `locked`：告知已锁定，不再自动尝试；请用户检查配置或官方 App。
   - 返回 `cooldown`：告知登录预算/风控暂停及 `retry_after`。
6. 每次登录都需重新输入口令；不缓存、不落库。
