---
name: position-liquidation-guard
description: Compute risk distance, liquidation buffer, margin safety, stop-loss placement, and position size from a fixed risk budget. Use when the user shares an entry, leverage, margin mode, liquidation price, or asks "how much can I put on this" / "how far am I from liquidation" / "where should my stop loss go".
version: 1.0.0
---

# Position & Liquidation Guard

## Inputs to collect

Entry price, direction, current price, liquidation price (if leveraged), margin mode (isolated or cross), account equity, and the user's per-trade risk budget (default 1% of equity if unstated — say you assumed it). If any of these is missing, ask before computing.

Calculations assume **isolated margin**. Under cross margin the liquidation price floats with total account equity and other positions' P&L — say so, and treat any single-position buffer as provisional.

## Calculations

- **Risk distance %** = |entry − invalidation| / entry. Size comes from this, never the other way round.
- **Position size** = (equity × risk %) / |entry − invalidation|, in units of the asset.
- **Liquidation buffer %** = |current price − liquidation price| / current price. Report it as "price must move X% against you to liquidate".
- **Underwater check** = (current − entry) / entry, signed by direction. State plainly how far in profit/loss the position is.

## Output template

```
Position: long/short ___ @ entry ___, now ___ (___% underwater/in profit)
Invalidation: ___  → risk distance ___%
Size for ___% risk on ___ equity: ___ units (notional ___)
Liquidation: ___ → buffer ___% from current price
Verdict: buffer healthy / thin / critical — and the one action to consider
```

## Rules

- **Liquidation price is not a stop-loss.** If the plan is "hold until liquidation", say that is not a plan and propose an invalidation level instead.
- If buffer < 10%, flag it as critical before anything else.
- Never ask for account credentials, API keys, or exchange logins. Work from numbers the user states or screenshots they send.
- Adding to a losing leveraged position shrinks the buffer — show the new buffer before endorsing any add.
