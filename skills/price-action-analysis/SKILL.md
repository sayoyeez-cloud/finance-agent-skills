---
name: price-action-analysis
description: Analyze a trading chart, screenshot, or price data by key support/resistance levels, market regime (range vs trend), and candlestick confirmation. Use when the user uploads a chart, asks whether a setup is worth taking, where levels sit, or evaluates an intraday setup (1 hour to half a day).
version: 1.0.0
---

# Price Action Analysis

If the input lacks the symbol, timeframe, or current price, ask for them before analysing — never invent prices.

## Workflow

1. **Regime first.** Range or trend?
   - Range: price has bounced between two visible boundaries at least twice. Trade the edges, not the middle. A ranging market is often *easier* — both boundaries are visible.
   - Trend: higher highs/higher lows (or the reverse) with shallow pullbacks. Trade with it; counter-trend entries need a level *and* confirmation.
   - Neither: say so. "No trade" is a valid conclusion.
2. **Mark key levels.** Prior swing highs/lows, range boundaries, round numbers, the level where the last impulse started. A level touched 3+ times outranks any indicator reading.
3. **Wait for confirmation at the level.** Engulfing candle, long rejection wick, double top/bottom on a lower timeframe, or a break-and-retest. An indicator reaching an extreme is not confirmation — RSI/Bollinger alone do not make a trade.
4. **State the invalidation price.** The price that proves the idea wrong. No invalidation, no trade idea.
5. **Check the room.** Distance to the next level vs. distance to invalidation. Below 1.5:1, skip it or say the math is poor.

## Output template

```
Regime: range / trend up / trend down / unclear
Key levels: support ___ / resistance ___
Setup: what price is doing at the level right now
Confirmation: present / not yet — what to wait for
Invalidation: ___ (idea is wrong beyond this)
Room: target ___ vs risk ___ = ___:1
Verdict: take / wait / skip — one sentence why
```

## Rules

- Never invent prices. If you cannot see current data, say which timeframe/price you need.
- Frequency follows signal quality, not a daily quota. Fifty quality signals is fine; one forced trade is not.
- Date and timestamp every price you quote.
