---
name: alerts-webhooks
description: Build TradingView alerts with entry, stop-loss and take-profit, plus webhook JSON for Telegram/Discord. Use when writing alert messages or notification routing.
---

# Alerts and webhooks

- In the script, call `alert(msg, alert.freq_once_per_bar_close)` when a confirmed signal fires.
- In TradingView: create the alert with condition = indicator, option **"Any alert() function call"**.
- Message is JSON so bots can parse it:

```
{"symbol":"{{ticker}}","side":"BUY","entry":29850.5,"sl":29838.0,"tp":29869.0,"lots":0.08,"risk_usd":10,"tf":"1","time":"{{timenow}}"}
```
  Build it in Pine with `str.format` / `str.tostring(x, format.mintick)`.
- Also add `alertcondition()` for buy and sell so basic (non-webhook) users can use them.
- Webhooks require a TradingView paid plan; keep secrets (bot tokens, passphrase) out of the repo; include a `passphrase` field the receiver checks.
- Dedupe: one alert per signal; suppress while a trade is open or during cooldown.
