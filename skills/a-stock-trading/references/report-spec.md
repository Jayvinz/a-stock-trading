# HTML 报告字段约定

## 生成入口

`trading_render_report` 参数：

| 字段 | 必填 | 说明 |
|---|---|---|
| `type` | 是 | `morning` / `review` / `audit` / `reconcile`（风险简报用 CLI `a-stock-cli risk`） |
| `profile` | 是 | `normal` / `margin` |
| `date` | 视类型 | 早盘/复盘/对账日期，默认今天；`YYYYMMDD` 或 `YYYY-MM-DD` |
| `period` | 视类型 | 审计周期（同 `trading_audit`） |
| `commentary` | 否 | agent 结论文本或对象（只进 HTML，不落库） |
| `news` | 否 | 外部 MCP 提供的新闻/公告槽位（只进 HTML，不落库） |
| 输出路径 | — | 默认 `<数据目录>/reports/<type>-<profile>-<日期>.html`（headless CLI 可用 `--out` 指定） |

返回值：`{path, kind, profile, date, period_start, period_end, generated_at, data_as_of, summary}`。`path` 为绝对路径；`summary` 为对话摘要文本。`reports` 表登记路径与引擎数据 JSON（不含 commentary/news）。

**数字只来自引擎**：工具不接受整份数据或数字覆盖；多余字段忽略。数字按同一 `date`/`period` 从 SQLite 重算。

## 单文件约束

- 单个 HTML 文件，离线可打开；无 `<script>`、无 `<link>`、无外部字体/CDN/图片 URL（`http://`/`https://`）。
- CSS 内联；`prefers-color-scheme: dark` 深色跟随；`@media print` A4；响应式布局；长表格放 `<details>` 折叠。
- 资产曲线、每日盈亏用内联 `<svg>`；持仓占比用 CSS 横向条；A 股红涨绿跌（`.up`/`.down`，`body.green-up` 可切换）。
- 金额千分位两位小数，百分比两位小数；缺失字段显示“—”。
- 所有用户文本（commentary、新闻标题/摘要、名称等）HTML 转义。

## 内容块

- 公共页头：报告名、日期、脱敏账户（如 `9900****`）、脱敏客户名、生成时间、数据截至时间。
- 公共页脚：口径脚注、数据来源（券商数据 / 外部 MCP 资讯）、`data_gaps`。
- **morning**：KPI（总资产/可用/仓位/今日盈亏）、持仓表与占比条、持仓变动（无基线说明）、个股卡片（公告/新闻，未接入外部 MCP 时显示“未接入行情/资讯 MCP”横幅）、偏好命中、未平仓计划、今日关注。
- **review**：KPI、资产变动（含出入金口径）、资产曲线与每日盈亏 SVG、今日成交与费用、集中度、持仓变化、计划对照、计划外成交、偏好命中、明细折叠表。
- **audit**：KPI、指标表（含口径说明）、资产曲线、计划纪律、期间成交明细折叠表。
- **reconcile**：交割单 vs 今日成交差异、资金连续性、持仓连续性、分红送股事件。
- **risk**：偏好命中与偏好阈值。
- 数据状态横幅：券商熔断/锁定/验证时标注“数据截至 X，券商访问已熔断（或锁定/需要二次验证）”。

## 隐私

- 报告只写本地；账号、姓名、股东代码默认遮罩；不写原始账号/密码/验证码。
- 外部 MCP 新闻/公告只进报告，不写入数据库。
