---
name: risk-position-sizing
description: Fixed-dollar risk ($10) with ATR-based stops and lot sizing for US100/JP225 on a 1000:1 leveraged account. Use when computing SL, TP, or lot size.
---

# Risk and position sizing

**Key insight:** leverage (1000:1) only affects margin, not risk. Risk is controlled by *lot size*. Do not fix the stop in dollars at a fixed lot; fix the dollars and let the lot size flex.

**Recommended (replaces "tiny fixed $10 stop at fixed size"):**
- Risk per trade: **$10** (account-level fixed risk, keep it).
- Stop distance: **1.2-1.5 x ATR(14) on 1m**, placed beyond the swing/sweep low-high; never tighter than spread x 3.
- Target: **1.5R-2R** ($15-$20) instead of 1:1. Break-even win rate drops from 50% to ~40%/~33%.
- Lot size = `riskUSD / (stopDistancePoints * valuePerPointPerLot)`. Round down to broker lot step; skip the trade if below min lot.
- Optionally keep strict 1:1 ($10/$10) as a user setting: `input.float rr = 1.5`.

**Per-symbol inputs (verify with broker, they differ):** point value per 1.0 lot, tick size, min lot, lot step, contract size, spread. Do not hard-code; expose as inputs.
- US100: typically $1 per point per 1.0 lot (CFD contract size 1); JP225: ~JPY per point converted to USD at the live rate.

**Guards:** max 3 consecutive losses -> stop for the day; daily loss cap $30; max one open trade; margin check (notional/1000 must be well below equity).

**Alert must include:** entry, SL price, TP price, lot size, risk $.
