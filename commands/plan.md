---
description: 交易计划：查看、新增、修改或关闭计划（复盘时用于对照成交）
argument-hint: "[list | add | update | close] [字段...]"
---

# /a-stock-trading:plan

总是调用 MCP 工具 `trading_plan`，`profile` 默认 `normal`（信用/两融 `margin`）。

- **list**（默认）：`trading_plan(profile, action="list", status?)`；以表格展示 id、状态、方向、代码/名称、价格区间、数量、止损、止盈、理由、失效条件、创建时间。
- **add**：从对话解析字段：`side`（buy/sell）、`code`、`name?`、`price_min?`、`price_max?`、`quantity`（必填 >0）、`stop_loss?`、`take_profit?`、`thesis?`、`invalidation?`、`notes?`。**先向用户展示解析后的全部字段并得到确认**，再调用 `trading_plan(profile, action="add", ...)`。
- **update**：`id` 必填，仅更新用户要改的字段；先展示改动前后并确认，再调用 `trading_plan(profile, action="update", id, ...)`。
- **close**：`id` 必填，`status` 为 `executed`/`cancelled`/`expired`；先确认再调用 `trading_plan(profile, action="close", id, status)`。
- 价格区间与止损止盈只是记录字段，插件不拿行情判断触发；复盘时只与成交价对比。计划匹配按代码+方向+成交日期≥创建日期取最近未关闭计划。
- 不预测、不荐股；不把计划写成交易指令。
