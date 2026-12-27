---
description: 早盘持仓报告：持仓概览、变动、公告/新闻槽位、偏好命中与未平仓计划，生成 HTML 报告
argument-hint: "[normal|margin] [date=YYYYMMDD]"
---

# /a-stock-trading:morning

按 `skills/a-stock-trading/references/playbook-morning.md` 执行。

1. 确认 `profile`（默认 `normal`；信用/两融 `margin`）与日期（默认今天）。
2. 调用 `trading_morning(profile, date?)`，读取持仓、变动、未平仓计划、偏好命中、`news_slots`、`data_gaps`、`data_status`。
   - 若 `data_status.note` 含熔断/锁定/二次验证，先按 SKILL.md 说明数据截至时间与状态；验证状态引导 `/a-stock-trading:verify`，成功后重试一次。
3. 若用户已连接同花顺/东方财富官方 MCP：对 `news_slots` 中每只持仓查询最近公告与新闻，按 playbook 结构整理为 `news`（只陈述事实、注明来源），并写 `commentary`（3–6 条事实要点）。未连接外部 MCP 时不要伪造新闻，直接进入下一步（报告会显示“未接入行情/资讯 MCP”）。
4. 调用 `trading_render_report(type="morning", profile, date, commentary, news)`。
5. 回复：要点摘要（只引用引擎返回的数字）+ 报告绝对路径 `path` + 数据截至时间 + 是否有熔断/无基线提示。

禁止：预测涨跌、荐股、编造缺失字段、把 agent 数字传给报告。
