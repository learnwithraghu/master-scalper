# Master Scalper

Goal: one TradingView Pine Script v6 indicator that alerts BUY/SELL on **US100** and **JP225** with stop-loss and target. Execute on 1m, 5m for trend bias. Risk is $10 per trade (see `risk-position-sizing`).

## Skills (agent-agnostic)

Canonical skills live in `.agents/skills/<name>/SKILL.md` (open Agent Skills format). `.claude/skills` and `.github/skills` are symlinks to it, so Claude Code, Copilot, Codex, Cursor, Gemini and others can all read the same files. Edit only `.agents/skills`.

| Skill | Use for |
|---|---|
| pine-script-v6 | Writing non-repainting Pine code |
| scalping-strategy | Entry/exit signal logic |
| risk-position-sizing | SL/TP, lot size, daily limits |
| price-action-liquidity | Structure, sweeps, FVG, levels |
| sessions-filters | Session and news filters |
| alerts-webhooks | Alert messages and webhooks |
| backtesting-validation | Honest testing |

Read the relevant skill before writing code. Never commit secrets.
