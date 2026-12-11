---
name: scalping-strategy
description: Entry logic for 1-minute scalping of US100 (NAS100) and JP225 (Nikkei) with 5-minute trend bias. Use when designing buy/sell signal conditions.
---

# Scalping strategy (1m execution, 5m bias)

**Timeframes:** execute and alert on 1m bar close; 5m EMA50/EMA200 and VWAP give directional bias. Trade only with the 5m bias.

**Long setup (mirror for short):**
1. 5m bias up: EMA50 > EMA200 and price > session VWAP.
2. 1m pullback to EMA20/VWAP or a liquidity sweep of a recent low (see `price-action-liquidity`).
3. Confirmation candle closes back above EMA9/prior high; RSI(14) turning up from <45 (not >70).
4. Volatility filter: ATR(14) 1m above its 50-bar average (skip dead markets) and below 3x average (skip news spikes).
5. Spread filter: skip if spread > 15% of the planned stop distance.

**Skip:** chop (EMA20 flat and price crossing it repeatedly), first 2 minutes after session open, high-impact news (see `sessions-filters`).

**Exits:** SL and TP from `risk-position-sizing`; optional move to breakeven at 1R.

Start simple (bias + pullback + confirmation), measure, then add filters only if they improve out-of-sample results.
