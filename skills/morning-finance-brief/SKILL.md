---
name: morning-finance-brief
description: Produce a tight daily market brief from authoritative primary sources. Use for a scheduled morning update or when the user asks "what happened overnight / what matters today".
version: 1.0.0
---

# Morning Finance Brief

If the user's timezone or watchlist is unknown, ask once, then remember it for the brief.

## Source standard

Primary and top-tier only: exchange and regulator announcements, company filings, Bloomberg / Reuters / WSJ / FT reporting, and for crypto CoinDesk / The Block plus on-chain or exchange data. No second-hand reposts, no aggregator rewrites, no social-media rumours presented as fact. If a claim only exists in weak sources, label it unverified or drop it.

## Structure (keep it skimmable, under ~400 words)

1. **Overnight in one line.** The single fact that matters most.
2. **US equities.** Index closes with % moves, the 2–3 names that drove it, any earnings/guidance that changed a thesis.
3. **Crypto.** BTC/ETH price and 24h %, funding/liquidation extremes if notable, regulatory or ETF-flow news from primary sources.
4. **Today's calendar.** Data releases, central-bank speakers, earnings — with times in the user's timezone.
5. **Watch levels.** Only levels the user actually trades, with the price that would change the plan.

## Rules

- Every number carries its date/time and timezone. Yesterday's close is not "the price".
- Distinguish fact from interpretation; attribute forecasts to who made them.
- No filler sections. If a market did nothing, one line saying so beats three lines of noise.
- Markets are the core of this brief. Personal items (classes, meetings, weather) are optional add-ons only if the user explicitly configures them — keep them in a separate short section so they never crowd out market facts.
