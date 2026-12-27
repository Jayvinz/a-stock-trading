# 隐私与禁写规则

## 凭证与验证码

- 交易密码只保存在用户环境变量/用户配置（Windows `HKCU\Environment`；Unix `~/.config/a-stock-cli/env`，权限 0600），插件不读取、不写回、不放进工具参数、不打印。
- 二次验证口令/动态码只存在于当次 `trading_verify` 调用内存，调用结束零化；不落库、不写日志、不写报告、不回显。对用户只反馈“成功/口令错误，还剩 N 次机会/锁定”。
- 服务端 21009 原文可以展示给用户；协议码/堆栈不展示。技术细节只写本地脱敏 `broker_events`。

## 本地数据

- SQLite `trading.db` 与 `reports/` 只落本地数据目录：
  - Windows：`%LOCALAPPDATA%\a-stock-trading\`
  - Unix：`$XDG_DATA_HOME/a-stock-trading/` 或 `~/.local/share/a-stock-trading/`
  - 覆盖：`A_STOCK_TRADING_DATA_DIR`
- 数据库含账号、姓名、股东代码、委托/成交编号、账户资产与持仓；不云同步、不上传、不粘贴到公开位置。
- 报告默认脱敏：账号显示 `9900****` 形式、姓名遮罩、股东代码遮罩；不要把原始账号/姓名写进对话或文件名。
- 外部 MCP 的新闻/公告只写入 HTML 报告，不写入 `trading.db`。
- 日志默认 `warn`；`trading` 模块日志与错误不得包含密码、验证码、完整账号/姓名/股东代码。

## 需要用户明确确认的写操作

- `trading_brokers action=select`：必须 `confirm=true`（会改用户环境变量 `DZH_TRADE_NAME`/`DZH_HOST`/`DZH_PORT`）。
- `trading_unlock`：必须 `confirm=true`（解除 Cooldown/Locked；不触发登录）。
- `trading_preferences action=set/reset`：先 `get` 展示 diff，用户确认后写入。
- `trading_plan add/update/close`：先展示解析好的字段，用户确认后写入。
- `trading_margin action=refresh` 与 `trading_sync`/`trading_snapshot(refresh=true)` 会访问券商并写本地缓存，属于只读取数，不修改券商状态。

## 只读边界

- 不下单、不撤单、不修改券商账户；插件不提供也不暴露任何交易写接口。
- 不荐股、不预测价格、不提供行情/新闻数据；不估算缺失字段（显示“—”）。
- 不自动重试登录/风控失败；不绕过熔断或锁定。

## 宿主与二进制

- release 版 `a-stock-cli` 命中调试/注入检测会自毁并清理凭据环境；不要以调试器/调试方式启动 MCP 服务器；测试与本地开发使用 debug 二进制并配置测试数据目录。
- 通过 `A_STOCK_CLI_BIN` 指定二进制路径；不要把密码写入 MCP 配置或命令行参数。
