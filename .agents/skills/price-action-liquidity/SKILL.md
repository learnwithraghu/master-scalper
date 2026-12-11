---
name: price-action-liquidity
description: Market structure, liquidity sweeps, fair value gaps and support/resistance detection in Pine Script. Use when adding structure-based entry or stop placement logic.
---

# Price action and liquidity

- **Swings:** `ta.pivothigh/pivotlow(left=3, right=3)` on 1m; remember pivots confirm `right` bars late, so use them only after confirmation (no lookahead).
- **Structure:** BOS = close beyond last swing in trend direction; CHoCH = close beyond last opposite swing (possible reversal).
- **Liquidity sweep:** wick pierces prior swing/session high-low (or previous-day high/low) but the bar closes back inside. Strong entry trigger, and the sweep extreme is the natural stop.
- **FVG:** 3-candle gap (`low > high[2]` bullish). Use as pullback entry zone; invalidate when filled by a close.
- **Levels:** previous day high/low, Asian/London range, opening range (first 15 min), round numbers (e.g. every 100 pts on US100).
- Keep arrays/boxes bounded (`array.shift` when > N) to avoid Pine limits.
