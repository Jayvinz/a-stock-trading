---
name: a-stock-trading
description: A股只读交易助手。基于用户自己的券商账户数据生成本地 SQLite 缓存与单文件 HTML 报告：早盘持仓报告、盘后复盘、持仓体检、风险偏好检查、周期交易行为审计、交割单对账、交易计划对照与券商配置状态。触发词：早盘报告、盘前持仓、复盘、今天操作总结、持仓体检、风险检查、仓位检查、交易审计、对账、交易计划、券商列表、换券商、会话状态、解除熔断、二次验证、a-stock-trading。
---

# a-stock-trading 操作手册

本技能把 `a-stock-cli` 的只读券商查询能力包装成 MCP 工具（`a-stock-cli mcp`）。**所有数字只由 MCP 引擎从券商数据与本地 SQLite 计算**；agent 只做流程编排、口径解释、结论措辞与报告摘要。

## 边界（必须遵守）

- 只读：不下单、不撤单、不荐股、不预测涨跌、不做目标价预测；不暴露任何写交易接口。
- 行情与资讯：本插件不提供指数、板块、实时价、涨跌幅、涨停家数、新闻、公告数据，也不抓取/缓存这些数据。用户问行情或新闻时，明确说明本插件不提供，并提示用户连接同花顺或东方财富的官方 MCP；若用户已连接，由 agent 用外部 MCP 获取后写入 `commentary` 和 `news` 槽位。
- 引擎返回的缺失字段一律显示“—”，不要估算、补全或编造。
- 报告数字不要由 agent 传入：`trading_render_report` 只接收 `commentary` 与 `news`，数字由引擎按 `type`/`date`/`period` 从数据库重新生成。
- 外部 MCP 的新闻/公告文本只进入 HTML 报告，不写入数据库。
- 默认 `profile` 为 `normal`（普通账户）；用户明确说信用/两融/融资融券时用 `margin`。

## 工具清单（MCP Server：a-stock-trading）

宿主中工具名可能带前缀（Claude Code 插件实测为 `mcp__plugin_a-stock-trading_a-stock-trading__trading_status` 形式，独立注册 MCP 服务器时为 `mcp__a-stock-trading__trading_status`），调用时以宿主展示为准。

| 工具 | 关键参数 | 用途 |
|---|---|---|
| `trading_brokers` | `action`=list\|select、`all`、`refresh`、`broker`、`confirm` | 券商清单/来源/当前配置；`select` 仅在用户确认后传 `confirm=true` |
| `trading_status` | `profile` | 只读本地：会话状态、熔断/锁定/二次验证状态、剩余时间、最近事件、快照时间 |
| `trading_verify` | `profile`、`mode`（`0`/`1`/`2`/`5`）、`code` | 提交二次验证口令并重登；口令只存在于本次调用 |
| `trading_unlock` | `profile`、`confirm` | 解除 Cooldown/Locked；必须用户显式确认，传 `confirm=true`；不触发登录 |
| `trading_sync` | `profile`、`from?` | 快照 + 交割单增量同步，返回新增条数与同步时间 |
| `trading_snapshot` | `profile`、`refresh?`（默认 false） | 账户/持仓快照（30 秒 TTL；`refresh=true` 现取券商数据入库） |
| `trading_positions` | `profile` | 最新快照持仓表 |
| `trading_trades` | `profile`、`today?`（默认 true）、`from?`、`to?` | 成交明细（普通账户交割单优先） |
| `trading_orders` | `profile`、`today?`、`from?`、`to?` | 委托明细 |
| `trading_pnl` | `profile`、`period?` | 已实现/浮动盈亏、每日资产序列、是否含出入金 |
| `trading_preferences` | `profile`、`action`=get\|set\|reset、`key`、`value`、`preferences?` | 提醒偏好读写；set 前必须先 get 展示 diff 并等用户确认 |
| `trading_risk_check` | `profile`、`overrides?` | 偏好命中与跳过项；`overrides` 只用于临时检查，不落库 |
| `trading_morning` | `profile`、`date?` | 早盘结构化数据：持仓、变动、未平仓计划、偏好命中、新闻槽位 |
| `trading_review` | `profile`、`date?` | 复盘结构化数据：资产变动、成交与费用、持仓变化、集中度、计划对照、计划外成交 |
| `trading_plan` | `profile`、`action`=add\|list\|update\|close、计划字段 | 交易计划记录；add/update/close 前先展示字段并得到用户确认 |
| `trading_render_report` | `type`=morning\|review\|audit\|reconcile、`profile`、`date?`/`period?`、`commentary?`、`news?` | 从数据库重算并写单文件 HTML，返回绝对路径与摘要 |
| `trading_audit` | `profile`、`period?`（week/month/from-to） | 周期行为审计指标、资产序列、计划纪律与计划外成交 |
| `trading_reconcile` | `profile`、`date?` | 交割单 vs 成交差异、资金/持仓连续性、分红送股事件 |
| `trading_margin` | `profile`（必须 margin）、`action`=summary\|refresh | 负债明细、每日成本估算、担保比例趋势 |

## 常见工作流

1. **早盘报告**：`trading_morning` → 若用户已连接外部行情/资讯 MCP，逐只持仓查公告/新闻并整理为 `news` 数组与 `commentary` → `trading_render_report(type=morning, profile, date, commentary, news)` → 对话里给出摘要 + 报告绝对路径。未接外部 MCP 时照常渲染，报告会显示“未接入行情/资讯 MCP”。详见 `references/playbook-morning.md`。
2. **每日复盘**：`trading_review` → 写 `commentary`（只陈述事实）→ `trading_render_report(type=review, profile, date, commentary)`。详见 `references/playbook-review.md`。
3. **持仓/风险**：`trading_snapshot` 或 `trading_positions`；风险检查用 `trading_risk_check`（临时阈值传 `overrides`）。偏好修改：`get` → 说明 diff → 用户确认 → `set`。
4. **周期审计**：`trading_audit(period)` → 可选 `trading_render_report(type=audit, profile, period)`。指标口径见 `references/playbook-audit.md`。
5. **对账**：`trading_reconcile(profile, date)`；差异与分红事件逐条解释，不修改任何数据。
6. **交易计划**：`trading_plan list` 查看；新增时先解析并展示全部字段，确认后 `add`；关闭用 `close` + `status=executed|cancelled|expired`。
7. **券商配置**：`trading_brokers`；首次未配置或想换券商时先列直连券商，用户确认后 `select` 并传 `confirm=true`；来源为缓存/内置时提示可能过期。
8. **同步**：换日/首次使用/用户说“更新数据”时 `trading_sync`。

## 错误与下一步（给用户的说法）

工具报错时返回 JSON `{error, reason, server_message, retry_after, data_as_of, ...}`。**不要把协议码/堆栈抛给用户**；保留服务端原文 `server_message`，用下表转成用户语言并给下一步。密码、账号、验证码不重复、不记录、不回显。

| error | 含义 | 对用户说 | 下一步 |
|---|---|---|---|
| `cooldown` | 券商风控或登录预算触发熔断 | 服务端原文 + “已触发券商风控/登录保护，暂停访问至 `retry_after`。” | 检查官方 App；等待到期；或用户确认后 `/a-stock-trading:unlock` |
| `locked` | 交易密码错误或账号权限异常 | “交易密码错误，请检查配置（不会显示密码）。”或服务端原文 + 账号状态/权限异常 | 用 `a-stock-cli config` 修改密码；官方 App 核对；不自动重试 |
| `verification_required` | 需要二次验证 | 服务端原文 + “需要二次验证，请选择方式并输入口令/动态码。” | 按 §二次验证 引导，调 `trading_verify`，成功后重试原操作一次 |
| `login_failed` | 网络/网关/证书/数据异常等 | 按 `reason`：无法连接券商网关 / 调度无可用网关 / 证书校验失败 / 券商返回数据异常 | 检查网络；`a-stock-cli dispatch --rediscover --save`；不自动重试 |
| `error` | 输入校验或本地状态问题 | 直接说明 `reason`（如无快照需先 `trading_sync`/`trading_snapshot`） | 修正参数或先同步 |

### 二次验证引导

1. 收到 `verification_required` 时，展示 `modes`（如 `0` 通讯密码、`1` 校验柜台通讯密码、`2` 动态口令、`5` 动态口令（玖天卫士）），请用户选择并输入口令/动态码。本地图形验证码（`b`）需用户用官方 App 处理，CLI 不模拟。
2. 调 `trading_verify(profile, mode, code)`。失败时告知“口令错误，还剩 N 次机会”（`remaining_attempts`）；最多 3 次，超次进入 `locked`，不再自动尝试。
3. 验证成功后重试原工具调用**一次**；每次登录都需重新输入，验证码不缓存。

### 数据状态与熔断

- 工具可能返回旧快照 + `data_status`（`broker_state`、`note` 如“数据截至 X，券商访问已熔断”、`broker_error`）。报告仍可生成，但必须向用户说明数据截至时间与熔断状态，不要把旧数据说成实时。
- 券商访问不自动重试。`trading_status` 只读本地，可随时查看。

## 报告与交付

- 单文件 HTML，放在 `<数据目录>/reports/`，在 `reports` 表登记；默认路径：Windows `%LOCALAPPDATA%\a-stock-trading\reports\`，Unix `~/.local/share/a-stock-trading/reports/`，可用 `A_STOCK_TRADING_DATA_DIR` 覆盖。
- 报告默认脱敏账号/姓名/股东代码；不要把原始账号或姓名写回对话。详见 `references/privacy.md`。
- 对话交付：3–5 条要点摘要（只引用引擎返回的数字）+ 报告绝对路径。报告字段约定见 `references/report-spec.md`。
- 无昨日快照时标注“无对比基线”，不推算；未识别出入金时标注“未识别出入金，资产变动可能含出入金”。

## 隐私与安全

- 密码只存在于用户环境变量（由 `a-stock-cli config`/`dispatch` 管理），插件不读取、不写入、不传参。
- 二次验证口令只在当次工具调用内存中，零化后丢弃；不落库、不写日志、不回显。
- `trading.db` 含账号、姓名、股东代码、委托编号，只落本地。
- release 版 CLI 命中调试/注入检测会自毁；不要以调试方式启动插件二进制；二进制消失或异常退出时提示用户重新安装/检查 `A_STOCK_CLI_BIN`。
- 不修改用户券商配置除非用户明确确认（`trading_brokers select confirm=true`、`trading_unlock confirm=true`、`trading_preferences set`、`trading_plan add/update/close`）。

## 宿主说明

- **Claude Code**：整个插件目录安装；`.claude-plugin/plugin.json` 与 `.mcp.json` 指向 `a-stock-cli mcp`，二进制路径可用 `A_STOCK_CLI_BIN` 覆盖（默认 PATH 上的 `a-stock-cli`）。Claude Code 实际命令名为 `/a-stock-trading:*`（由插件名 `a-stock-trading` 命名空间生成，对应 `commands/*.md`；设计文档中简写为 `/trading:*`）。
- **WorkBuddy**：将 `skills/a-stock-trading/` 复制到 `%USERPROFILE%\.workbuddy\skills\a-stock-trading\`（SKILL.md 位于该目录根部），并在 `%USERPROFILE%\.workbuddy\mcp.json` 的 `mcpServers` 下注册 `a-stock-cli mcp`（`{"a-stock-trading":{"command":"<a-stock-cli 绝对路径或 PATH 命令>","args":["mcp"],"env":{"DZH_LOG":"warn"}}}`），重启 WorkBuddy 后技能列表会读取 `~/.workbuddy/skills`；若不支持 `commands/`，使用上述触发词驱动本 Skill。
- **headless**：`a-stock-cli morning|review|audit|reconcile|risk --profile <p> [--date ...] [--period ...] --out <html>` 可与计划任务共用同一数据目录与数据库。
