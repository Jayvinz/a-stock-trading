# 行为审计指标定义

`trading_audit(profile, period)` 基于本地 `trades`（同一天有 `statement` 交割单时优先，缺失用 `deal`）、`snapshots`、`plans` 统计。`period` 支持：空/all、today/day、week（周一起）、month（月初起）、`YYYYMMDD-YYYYMMDD`（`from-to`/`from..to`/`from to` 或 16 位 `YYYYMMDDYYYYMMDD`）。数据不足的指标返回 `null` 并在 `data_gaps` 注明，不估算。

## 指标口径

| 指标字段 | 定义 |
|---|---|
| `trades` / `trade_count` | 期间成交笔数 |
| `buy_amount` / `sell_amount` | 买入/卖出成交金额（不含费用） |
| `commission` / `stamp_tax` / `transfer_fee` / `total_fee` | 费用分项与合计 |
| `realized_pnl` | 已实现盈亏：移动加权成本法（买入成本含费用，卖出净额优先取发生金额）；卖出无对应买入时记 `null` 并列入 `data_gaps` |
| `win_rate` | 平仓卖出中已实现盈亏 > 0 的比例 |
| `profit_loss_ratio` | 盈利平仓总盈利 / 亏损平仓总亏损；无亏损时标注数据不足 |
| `avg_holding_days` | 买入到卖出的自然日（FIFO 配对） |
| `turnover_rate` | (买入金额 + 卖出金额) / 期间平均总资产（快照总资产均值） |
| `trade_frequency` | 期间成交笔数 / 自然日数 |
| `plan_execution_rate` | 已执行计划数 / 到期计划数（期间创建的计划；到期=非 open 或创建日早于期间结束日） |
| `off_plan_trade_ratio` | 无对应计划的成交笔数/金额占比（`off_plan_trades` 单列，按代码+方向+创建日≤成交日匹配最近计划） |
| `stop_loss_execution_rate` | 近似值：触发止损的计划中按计划卖出的比例（用成交价 ≤ 止损价判断，未成交标“需行情核对”） |

## 报告

`trading_render_report(type="audit", profile, period, commentary)` 会从数据库重算同样的指标与资产曲线、每日盈亏；`commentary` 只写结论与提醒，不传数字。指标定义也会写入报告页脚 `definitions`。

## 禁止事项

- 不把“胜率/盈亏比”当成未来收益保证或推荐依据。
- `period` 非法或期间无成交时如实说明无数据，不补造。
