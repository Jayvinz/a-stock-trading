---
description: 查看支持的券商清单、当前券商配置状态，或在用户确认后切换券商
argument-hint: "[list | select <券商名称>] [--all]"
---

# /a-stock-trading:brokers

使用 MCP 工具 `trading_brokers`。

1. 解析参数：省略或 `list` → `action="list"`；`select <名称>` → 先列出券商供用户确认；`--all` → `all=true`。
2. 默认调用 `trading_brokers(action="list", refresh=true)`（`all` 按需）。
3. 回复要点：
   - 数据来源：`source`/`source_label`、`updated_at`；`stale=true` 时明确提示“可能不是最新”。
   - 当前配置：`current.trade_name`、`configured`、`supported`、`gateway_configured`。
   - 直连可用券商（`brokers`）与不可用券商（`unsupported` 及原因）；不可用券商直接说明原因，不尝试连接。
4. 用户要切换券商（`select`）时：
   - 先展示目标券商名称与调度地址，明确询问“确认将用户环境变量切换到该券商？”，得到确认后才调用 `trading_brokers(action="select", broker="<名称>", confirm=true)`。
   - 失败时按 SKILL.md 错误表解释（调度无可用网关/仅国密等），不要重试未确认的切换。
   - 成功后说明当前进程立即生效，无需重启。

不要输出任何密码或原始账号。
