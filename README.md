# a-stock-trading · A 股只读交易助手（Agent 插件）

把只读券商查询 CLI `a-stock-cli` 包装成 agent 插件（Claude Code / WorkBuddy 优先）。用户在对话或斜杠命令里完成：早盘持仓报告、盘后复盘、持仓体检、风险检查、交易计划、周期审计（周/月报）、对账、券商配置。

- **只读边界**：不下单、不撤单、不荐股、不预测；不抓取行情与新闻（行情/资讯由用户自行连接同花顺或东方财富官方 MCP）；数据只落本地。
- **本仓库只含插件**：`skill` / `command` / MCP 配置。MCP 引擎 `a-stock-cli mcp` 与加密凭据存储由独立分发的 `a-stock-cli` 可执行文件提供（核心 CLI 源码不在此仓库）。
- **所有数字由引擎计算**：agent 只填 `commentary` 与新闻槽位，报告数字一律由 `a-stock-cli` 从本地 SQLite 重算。

## 目录

```
.claude-plugin/plugin.json      # Claude Code 插件清单（含 mcpServers）
.mcp.json                       # MCP: a-stock-cli mcp
commands/                       # 13 个斜杠命令
skills/a-stock-trading/
  SKILL.md                      # 操作手册（工具选择、口径、隐私规则、外部 MCP 协作）
  references/                   # 早盘/复盘/审计口径、报告字段约定、脱敏规则
```

## 前置：安装 a-stock-cli

需要 `a-stock-cli` 0.4.0+（可执行文件另行分发，不在本仓库）。先确认可用：

```bash
a-stock-cli --version
```

不在 `PATH` 时用 `A_STOCK_CLI_BIN` 指定绝对路径（插件清单读取该环境变量）：

```bash
export A_STOCK_CLI_BIN=/path/to/a-stock-cli
```

首次使用在交互终端运行 `a-stock-cli config` 配置资金账号、交易密码与券商（密码存入系统加密凭据存储，不写明文环境变量或数据库）；也可从 stdin 导入：`printf 'DZH_ACCOUNT=...\nDZH_PASSWORD=...\nDZH_TRADE_NAME=大同证券\n' | a-stock-cli config --import`。

本地数据目录：`A_STOCK_TRADING_DATA_DIR` 可覆盖；默认 Windows `%LOCALAPPDATA%\a-stock-trading\`，Unix `$XDG_DATA_HOME/a-stock-trading/` 或 `~/.local/share/a-stock-trading/`。内含 `trading.db`（SQLite WAL）与 `reports/`（单文件 HTML，离线可开、无脚本/外链，深色模式与 A4 打印，账号/姓名默认脱敏）。

## 下载二进制

预编译的 `a-stock-cli` 发布在本仓库 [Releases](https://github.com/Jayvinz/a-stock-trading/releases/latest)：Windows x64 zip、Linux x86_64 tar.gz、macOS arm64 tar.gz，以及 `SHA256SUMS.txt`。

```bash
# Windows (PowerShell)
Expand-Archive a-stock-cli-v*-windows-x86_64.zip -DestinationPath "$env:LOCALAPPDATA\a-stock-cli"
# 将 a-stock-cli.exe 所在目录加入 PATH

# Linux / macOS
tar -xzf a-stock-cli-v*-linux-x86_64.tar.gz
chmod +x a-stock-cli
sudo mv a-stock-cli /usr/local/bin   # 或 ~/.local/bin
```

校验下载文件（与压缩包放在同一目录）：

```bash
sha256sum -c SHA256SUMS.txt
```

Windows PowerShell 用 `Get-FileHash .\a-stock-cli-v*-windows-x86_64.zip -Algorithm SHA256`，与 `SHA256SUMS.txt` 中的值比对。

> `a-stock-cli` 源码为闭源，本仓库仅分发可执行文件；插件文件（`skills/`、`commands/`、`.mcp.json` 等）采用 MIT 许可。

## 安装

### Claude Code

```bash
# 以本地插件加载（不改用户配置）
claude --plugin-dir /path/to/a-stock-trading
```

在 Claude Code 中也可将本目录作为本地插件安装。

斜杠命令命名空间为 `/a-stock-trading:*`：`brokers`、`status`、`verify`、`unlock`、`sync`、`morning`、`review`、`positions`、`risk`、`audit`、`reconcile`、`plan`、`preferences`。

### WorkBuddy

- 复制 `skills/a-stock-trading/` 到 `~/.workbuddy/skills/a-stock-trading/`；
- 在 `~/.workbuddy/mcp.json` 的 `mcpServers` 注册：

```json
{
  "mcpServers": {
    "a-stock-trading": {
      "command": "a-stock-cli",
      "args": ["mcp"],
      "env": { "DZH_LOG": "warn" }
    }
  }
}
```

`command` 可写绝对路径。若宿主不支持 `commands/`，由 `SKILL.md` 触发词兜底（早盘报告、复盘、风险检查、交易审计、对账、交易计划等）。

## 工具（MCP Server）

19 个工具：`trading_brokers`、`trading_status`、`trading_verify`、`trading_unlock`、`trading_sync`、`trading_snapshot`、`trading_positions`、`trading_trades`、`trading_orders`、`trading_pnl`、`trading_preferences`、`trading_risk_check`、`trading_morning`、`trading_review`、`trading_plan`、`trading_render_report`、`trading_audit`、`trading_reconcile`、`trading_margin`。

参数与口径见 [`skills/a-stock-trading/SKILL.md`](skills/a-stock-trading/SKILL.md)。

## 报告

`trading_render_report` 只接受 `type`（`morning`/`review`/`audit`/`reconcile`/`risk`）、`profile`、`date`/`period`、`commentary`、`news`，返回 HTML 绝对路径与对话摘要。同一引擎也可通过 headless 子命令由系统计划任务/cron 调用（`a-stock-cli morning|review|audit|reconcile|risk --profile normal --out <html>`）。

- 无昨日快照、数据不足或缺少字段时显示“—”并标注数据缺口，不估算、不编造。
- 早报/复盘的公告与新闻依赖用户连接的外部官方 MCP（同花顺/东方财富）；未连接时报告仍生成，新闻区块标注“未接入行情/资讯 MCP”。
- 券商风控/会话失效时进入熔断（状态持久化到本地数据库），报告仍可用缓存生成并标注“数据截至 X，券商访问已熔断”。

## 隐私与安全

- 不下单、不撤单、不荐股、不预测、不云同步、无遥测。
- 券商账号、姓名、股东代码默认遮罩；报告只落本地数据目录并登记在 `reports` 表。
- 二次验证口令只存在于当次调用内存，用后清零，不落库、不写日志、不回显。
- 外部 MCP 的新闻/公告文本只进入 HTML 报告，不写数据库。
- 详见 [`skills/a-stock-trading/references/privacy.md`](skills/a-stock-trading/references/privacy.md)。

## 许可

[MIT](LICENSE)
