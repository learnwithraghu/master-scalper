---
name: sessions-filters
description: Trading session windows, news avoidance and time filters for US100 and JP225. Use when adding time-of-day or event filters.
---

# Sessions and filters

- Use `input.session` with an explicit timezone and `time(timeframe.period, session, tz)`; never rely on chart timezone.
- **US100:** best liquidity 09:30-11:30 and 14:00-16:00 America/New_York (cash open and close). Avoid 12:00-14:00 chop.
- **JP225:** Tokyo cash 09:00-11:30 and 12:30-15:00 Asia/Tokyo; also active at US open overlap.
- Skip the first 2 minutes after each open and 5 minutes around high-impact news (FOMC, CPI, NFP, BoJ). Provide a manual `input.bool` "news blackout" and an input for blackout time ranges.
- Reset daily state (VWAP anchor, trade counters, loss cap) with `ta.change(time("D"))`.
- Respect broker server time differences; document assumptions in the script header.
