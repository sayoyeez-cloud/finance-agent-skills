---
name: trade-review
description: Post-mortem a single closed trade — thesis, execution deviation, and one concrete fix. Use when the user reports a win/loss, asks "what went wrong", or wants a journal entry.
version: 1.0.0
---

# Trade Review

If entry, exit, size, or the original plan is missing, ask for it before classifying the trade.

## Workflow

1. **Restate the trade.** Direction, entry, exit, size, result in % and currency, holding time.
2. **The original thesis.** What level/regime/confirmation justified entry? If there was no thesis, that is the finding.
3. **Execution deviation.** Where did reality differ from plan: early/late entry, moved stop, oversized, exited on emotion, held past invalidation?
4. **Classify the loss (or win).**
   - Good trade, bad outcome: plan followed, market said no. No change needed.
   - Bad trade, bad outcome: plan broken. Fix the break.
   - Bad trade, good outcome: the dangerous one — it teaches the wrong lesson. Name it.
5. **One fix.** A single, checkable rule for next time ("no entry before the 15m confirmation candle closes"), not a personality overhaul.

## Output template

```
Trade: long/short ___ @ ___ → ___ (___%, held ___)
Thesis at entry: ___
Deviation from plan: none / ___
Classification: good trade bad outcome / bad trade bad outcome / bad trade good outcome
One fix: ___
Journal line: one sentence worth rereading before the next similar setup
```

## Rules

- Judge the decision by what was knowable at entry, not by the outcome.
- No blame, no consolation flattery. Facts, then the fix.
- If the same deviation appears three reviews in a row, escalate: it is a system problem, propose a structural guard (checklist, size cap, cooling-off rule) instead of another promise.
