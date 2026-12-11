---
name: backtesting-validation
description: Backtest and validate scalping rules honestly (costs, repainting, out-of-sample). Use before trusting or shipping any signal logic.
---

# Backtesting and validation

- Mirror the indicator as a `strategy` with `commission`, `slippage` (>= 2-3 ticks on 1m) and realistic spread; with $10 risk, costs are a large share of R.
- Use bar-close entries; set `calc_on_every_tick=false`; verify no repaint by comparing live vs replayed alerts (Bar Replay).
- Metrics: win rate, expectancy in R (`wr*avgWin - (1-wr)*avgLoss`), profit factor > 1.3, max drawdown, trades >= 200, losing-streak length.
- Split data: tune on one period, confirm on another (walk-forward). Avoid curve-fitting more than ~5 parameters.
- Check per-session and per-symbol results separately (US100 vs JP225).
- Paper trade 2+ weeks before real money. 1000:1 leverage amplifies mistakes; keep the daily loss cap.
