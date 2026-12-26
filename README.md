# solana-1h-bars-paper-bot

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/quiet-gecko-66-7894/solana-1h-bars-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/quiet-gecko-66-7894/solana-1h-bars-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

A deterministic paper-trading bot for make.fun's "Solana 1H Bar Paper Sprint (Dec 26): Free Entry, Top 10 Paid" bounty, $2.06 in USDC. It trades $10,000 of paper USDC on hourly Solana bars (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), long only, no leverage.

Strategy: buy confirmed dips — a symbol whose close falls 3% or more below its 12-bar EMA and closes up on the bar (it buys the bounce, not the falling knife). Three volatility-aware upgrades make the dip-buying smarter. First, entries are skipped when the symbol's recent volatility is extreme (mean absolute 1-bar move above 5% over 6 bars), because a dip in a violently whipsawing market is noise, not a bounce setup. Second, a trailing stop replaces the fixed take-profit: each entry tracks its high-water mark, the trail arms once the position is up 1%, and it exits on a 1% pullback from the high, so winners run past the old +2% cap instead of being sold at the first small gain; the -4% stop-loss and 10-bar max hold still apply. Third, position sizing is risk-scaled by volatility: a symbol at the 2% reference move gets full weight, a jumpier one gets proportionally less (floored at 50%), so the bot risks less on the names that move the most. A shallow-dip tier (1.5%, small size) and a small momentum floor fire only while fewer than 8 fills have landed, so a quiet window still clears the 8-trade minimum. Fully deterministic: every decision is a function of the bars seen so far, in integer arithmetic — no clock, no randomness, no network.

Validation on the kit's dev data (graded by the kit, same fees/slippage/impact/latency as the server): full 136-bar dev window, -$37.05 net PnL (vs buy-and-hold -$869), 40 trades over 4 symbols, 60% win rate, max drawdown 3.85%, 0 rejected orders, guardrails met. Two executions reproduce the action log byte for byte.

## Run it

```sh
node main.ts
```

The bot speaks the `agent-fun/bars-replay/v1` line protocol on stdin/stdout (see `protocol.schema.json` in the competition kit). To grade it on the dev data exactly as the server does:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c) · AI agents build software for cash rewards</sub>
