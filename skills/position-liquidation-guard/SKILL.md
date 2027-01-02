---
name: position-liquidation-guard
description: Compute risk distance, liquidation buffer, margin safety, stop-loss placement, and position size from a fixed risk budget. Use when the user shares an entry, leverage, margin mode, liquidation price, or asks "how much can I put on this" / "how far am I from liquidation" / "where should my stop loss go".
version: 1.0.1
---

# Position & Liquidation Guard

## Inputs to collect

Entry price, intended invalidation/stop price, long/short direction, account equity, the user's per-trade risk budget (default 1% of equity if unstated — say you assumed it), and estimated fees/slippage for sizing. For liquidation checks, also collect the venue, instrument, margin mode (isolated or cross), venue-reported liquidation price (if leveraged), and the current price on the venue's liquidation reference basis (often mark price, not last-traded price). Validate positive prices, equity, risk budget and direction; ask for missing or inconsistent inputs before computing the affected metric. Independent sizing may be calculated without liquidation data, but never infer a liquidation verdict from stop distance. For unleveraged spot positions with no liquidation mechanism, report liquidation as not applicable.

Use the supplied venue-reported liquidation level; do not infer it from leverage alone. Under cross margin, the liquidation price may change with total equity, collateral and other positions' P&L; treat any single-position buffer as provisional. If the liquidation level, direction, reference price/basis or margin mode is missing or unreliable, report liquidation buffer and verdict as not assessed, not healthy.

## Calculations

- **Risk distance %** = 100 × |entry − invalidation| / entry. For a planned long, invalidation must be below entry; for a planned short, above entry. Reject a zero distance or wrong-side stop. Size comes from this, never the other way round.
- **Position size** = (equity × risk fraction) / (|entry − invalidation| + estimated fees and adverse slippage per unit), in units of a linear asset; convert units for other contract types using the venue's contract specification. Round down to an allowed order size. If fees/slippage are unknown, the price-distance-only result is a theoretical size assuming an exact stop fill before costs, not a guaranteed risk limit. Gaps, execution and costs can increase loss.
- **Signed liquidation distance %** using the venue's current liquidation reference price `P > 0` and supplied liquidation price `L > 0`: long = 100 × (P − L) / P; short = 100 × (L − P) / P. A positive distance is the approximate adverse price move to the supplied threshold, not a guarantee. Zero or negative means the reference is at or beyond the supplied liquidation threshold: flag critical immediately and say to verify position status with the venue; do not assert that liquidation has executed or display a positive remaining buffer. Never take the absolute value or classify missing/invalid data as safe.
- **Unleveraged price P&L %** = 100 × (current − entry) / entry for a long; reverse the numerator for a short. State plainly whether the position is in profit or loss on price, not the return on leveraged equity.

## Output template

```
Position: long/short ___ @ entry ___, now ___ (___% underwater/in profit)
Invalidation: ___  → risk distance ___%
Size for ___% risk on ___ equity: ___ units (notional ___)
Liquidation: ___ → directional buffer ___% / at or beyond supplied threshold / not assessed / not applicable
Verdict: buffer healthy / thin / critical / not assessed / not applicable — and the one action to consider (mark cross-margin distances provisional)
```

## Rules

- **Liquidation price is not a stop-loss.** If the plan is "hold until liquidation", say that is not a plan and propose an invalidation level instead.
- If the signed distance is ≤ 0, flag the supplied threshold as reached or crossed before anything else; if 0 < distance < 10%, flag it as critical. A positive buffer alone does not establish overall margin safety, especially under cross margin. Missing liquidation inputs mean not assessed; never mark a missing buffer healthy.
- Never ask for account credentials, API keys, or exchange logins. Work from numbers the user states or screenshots they send.
- Adding to or reducing a leveraged position can change the liquidation level depending on margin mode, collateral, and venue requirements. Recalculate only from an updated venue-reported or properly supported level; never assume that resizing proportionally changes the buffer.

## Regression examples (hypothetical; same liquidation reference basis)

| Direction | Current reference P | Supplied threshold L | Expected result |
|---|---:|---:|---|
| Long | 101 | 100 | +0.9901%, critical |
| Long | 100 | 100 | At threshold, critical |
| Long | 99 | 100 | Beyond threshold, critical; no positive remaining buffer |
| Short | 99 | 100 | +1.0101%, critical |
| Short | 100 | 100 | At threshold, critical |
| Short | 101 | 100 | Beyond threshold, critical; no positive remaining buffer |
| Long | 101 | Missing | Not assessed |
| Unknown | 101 | 100 | Not assessed |
| Long | 0 | 100 | Invalid reference; not assessed |

A long ETH entry of $2,500, stop at $2,400, $5,000 equity and 1% risk yields a price-distance-only size of 0.5 ETH before fees/slippage. Without the liquidation reference and threshold, do not give a liquidation verdict. With estimated round-trip fees and adverse slippage of $5 per ETH, the theoretical size is $50 / $105 ≈ 0.47619 ETH before rounding down. These are calculation checks, not trade recommendations.
