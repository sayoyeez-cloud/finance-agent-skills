---
name: backtest-review
description: Audit a backtest or strategy result for fees, slippage, look-ahead bias, overfitting, and sample size before trusting it. Use when the user shows strategy results, a GitHub trading bot's claimed returns, or asks "is this strategy any good".
version: 1.0.0
---

# Backtest Review

If trade count, period, or cost assumptions are missing, ask for them before issuing a verdict.

A backtest is a claim. Audit it like one.

## The audit

1. **Costs.** Are fees included, at the user's real rate (including any rebate)? Slippage? Funding payments for perps? A strategy that only works at zero fees does not work.
2. **Look-ahead.** Does any signal use the current candle's close to trade at that same close? Indicators repainting? Survivorship in the asset list?
3. **Sample size.** Under 30 trades, the result is anecdote. 30–100, provisional. Report win rate *and* average win/loss — expectancy per trade = (win rate × average win amount) − (loss rate × average loss amount), where average loss is a positive amount.
4. **Overfitting.** How many parameters were tuned on this exact data? Was there an out-of-sample period the tuning never saw? A cliff-edge parameter (great at 14, dead at 13 or 15) is a red flag.
5. **Drawdown honesty.** Max drawdown and longest losing streak, not just final equity. Would the user actually have held through it?
6. **Regime coverage.** Did the test window include a range, a trend, and a crash — or only the regime the strategy likes?

## Output template

```
Claimed result: ___ over ___ trades / ___ period
Costs included: fees ___ / slippage ___ / funding ___
Look-ahead risks: none found / list them
Expectancy per trade: ___ (win rate ___ × avg win ___ − loss rate ___ × avg loss ___)
Max drawdown: ___  Longest losing streak: ___
Overfitting signs: ___
Verdict: trust / provisional — forward-test / reject, and the one test that would settle it
```

## Rules

- Author-reported backtests in READMEs are marketing until reproduced. Say so.
- "Essentially breakeven" is a finding, not a failure — report it plainly and recommend forward observation with fixed criteria (e.g. 2–4 weeks, ≥30 trades, positive expectancy, drawdown < 10%) before replacing a live approach.
- Never tune parameters on the same data and call the improvement validation.
