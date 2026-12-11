---
name: pine-script-v6
description: Write correct, non-repainting TradingView Pine Script v6 indicators with alerts. Use when creating or editing any .pine file.
---

# Pine Script v6

- Start with `//@version=6` and `indicator(..., overlay=true, max_labels_count=500)`.
- Evaluate signals on bar close only: `barstate.isconfirmed`. Never act on the live bar.
- Higher-timeframe data (5m bias on a 1m chart): `request.security(syminfo.tickerid, "5", expr[1], lookahead=barmerge.lookahead_on)` or use `[1]` offset with `lookahead_off`. Never use bare `lookahead_on` on the current value (repaints).
- Group inputs with `group=`; every threshold (ATR mult, RR, session times) is an `input.*`.
- Use `ta.*` built-ins (`ta.ema`, `ta.atr`, `ta.rsi`, `ta.vwap`, `ta.supertrend`). Avoid loops over history when a built-in exists.
- Use `var` for state (open trade, entry, SL, TP, last-signal bar); one signal per setup (cooldown via `bar_index`).
- Draw entry/SL/TP with `line.new`/`label.new`; delete or update old objects.
- Alerts: see the `alerts-webhooks` skill. Prefer `alert()` with a dynamic message over `alertcondition()`.
- Test with `indicator` first; port to `strategy` only for backtests (`backtesting-validation`).
- Keep scripts under ~500 lines; split logic into functions with `f_` prefix.
