# Finance Agent Skills

Five drop-in skills that turn a general AI agent into a disciplined trading desk assistant — price action, position risk, morning briefs, backtest review, and trade review.

Built from real intraday trading practice: key levels first, confirmation before entry, risk distance before position size, and honest post-mortems after every trade. No indicator soup, no signal-selling, no guaranteed returns.

> **Not financial advice.** These skills structure analysis; they do not predict markets and cannot place orders for you. You are responsible for every trade you make.

## The skills

| Skill | What it does |
|---|---|
| [`price-action-analysis`](skills/price-action-analysis/SKILL.md) | Key levels, range vs. trend regime, candlestick confirmation, invalidation price |
| [`position-liquidation-guard`](skills/position-liquidation-guard/SKILL.md) | Risk distance, liquidation buffer, position sizing from a fixed risk budget |
| [`morning-finance-brief`](skills/morning-finance-brief/SKILL.md) | A tight daily brief from authoritative primary sources only |
| [`backtest-review`](skills/backtest-review/SKILL.md) | Fees, slippage, look-ahead, overfitting and sample-size audit before you trust a result |
| [`trade-review`](skills/trade-review/SKILL.md) | One trade, torn down: thesis, execution deviation, one fix for next time |

## Install

Copy any skill folder into your agent's skills directory (Claude Code, Codex, or any agent that reads `SKILL.md` files):

```bash
cp -r skills/price-action-analysis ~/.claude/skills/
```

Or point your agent at this repo and ask it to load the skill you need.

## Design principles

1. **Levels before indicators.** RSI and Bollinger Bands alone do not make a trade.
2. **Risk distance before size.** Every idea states its invalidation price before any position size.
3. **Liquidation price is not a stop-loss.** The guard skill treats it as a failure boundary, never a plan.
4. **Primary sources only.** Exchange notices, regulator filings, and top-tier wires — no second-hand reposts.
5. **Honest numbers.** Backtests are audited for fees, slippage, and overfitting before anyone celebrates.
6. **One fix per review.** A post-mortem that changes ten things changes nothing.

## Roadmap

- `portfolio-exposure-check` — correlation and concentration across open positions
- `macro-event-risk` — position checks ahead of CPI / FOMC / major data releases

## Contributing

New skills welcome. One folder per skill under `skills/`, with a `SKILL.md` carrying `name`, `description` (state clearly when the skill should trigger), and `version` in frontmatter, plus a workflow, an output template, and rules. Keep it opinionated and concrete — generic prompt soup will be declined.

## License

MIT — see [LICENSE](LICENSE).

---

# 金融 Agent 技能包（中文说明）

五个可以直接装进 AI Agent 的金融技能：价格行为分析、仓位与爆仓预警、晨间财经简报、回测审查、交易复盘。

来自真实日内交易习惯：先看关键位，确认了再进场，先算风险距离再定仓位，每笔单子事后诚实复盘。不堆指标，不卖信号，不承诺收益。

安装：把 `skills/` 下任意技能文件夹复制到你的 Agent 技能目录即可。
