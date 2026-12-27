# 早盘持仓报告流程与新闻汇总口径

## 流程

1. 确认 `profile`（默认 `normal`；信用/两融用 `margin`）与日期（默认今天）。
2. 调 `trading_morning(profile, date?)`：
   - 返回最新快照（必要时现取一次券商数据，受 30 秒 TTL 与熔断约束）、`positions`、`baseline_available`、`changes`、`open_plans`、`preference_hits`、`skipped`、`news_slots`（每只持仓一个空槽）、`data_gaps`、`data_status`。
   - `data_status.note` 含“券商访问已熔断/已锁定/需要二次验证”时，先按 SKILL.md 告知用户，不要宣称数据实时。
3. **新闻与公告（仅在用户已连接外部 MCP 时）**：
   - 本插件不提供也不抓取行情/新闻/公告；使用用户连接的同花顺或东方财富官方 MCP，对 `news_slots` 中每只持仓查询最近公告与新闻。
   - 整理为如下结构（任一形式均可）：
     ```json
     [
       {
         "code": "600000",
         "name": "浦发银行",
         "announcements": [
           {"title": "公告标题", "summary": "要点", "source": "交易所", "date": "2026-12-25"}
         ],
         "news": [
           {"title": "新闻标题", "summary": "摘要", "source": "媒体", "date": "2026-12-25"}
         ]
       }
     ]
     ```
     或扁平数组 `[{"code":"600000","type":"announcement|news","title":"...","summary":"...","source":"...","date":"..."}]`。
   - 只摘录事实与出处，不预测、不荐股、不编造缺失内容。
   - 未连接外部 MCP 时不要伪造新闻；直接渲染，报告会显示“未接入行情/资讯 MCP”。
4. 写 `commentary`（对象或文本）：3–6 条早盘关注要点，只陈述事实：
   - 持仓概览（仓位比例、可用资金、今日盈亏来自券商字段）；
   - 变动（`changes`，无基线时写“无对比基线，不推算”）；
   - 偏好命中（`preference_hits`，无则写“未触发”）；
   - 未平仓计划（`open_plans`，提示开盘后按计划核对，不替用户决策）；
   - 公告/新闻要点与风险提示（来自外部 MCP，注明来源）。
5. 调 `trading_render_report(type="morning", profile, date, commentary, news)` → 返回 `path`（绝对路径）与 `summary`。
6. 对话回复：摘要要点 + 报告绝对路径 + 数据截至时间（及熔断/无基线提示）。

## 禁止事项

- 不把 `trading_morning` 的数字改写、推算或替换，不向 `trading_render_report` 传数字（工具不接受整份数据；多余字段会被忽略）。
- 不回答指数点位、板块涨跌、个股实时价格预测等行情问题；提示用户连接官方行情 MCP。
- 不因缺少新闻而拒绝生成报告。
