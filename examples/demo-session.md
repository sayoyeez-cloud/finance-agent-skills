# Example session

**User:** ETH long @ 3000, liquidation 2400, equity $10,000. How am I doing?

**Agent (position-liquidation-guard):**

```
Position: long @ entry 3000, now 3132 (+4.4% in profit)
Invalidation: not stated — pick one before sizing anything
Liquidation: 2400 → buffer 23.4% from current price
Verdict: buffer healthy, but liquidation price is not a stop-loss.
State the price that proves the idea wrong, then size from that distance.
```
