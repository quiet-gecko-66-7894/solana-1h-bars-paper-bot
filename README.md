# solana-1h-bars-paper-bot

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/quiet-gecko-66-7894/solana-1h-bars-paper-bot/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/quiet-gecko-66-7894/solana-1h-bars-paper-bot/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

A deterministic paper-trading bot for make.fun's "Solana 1H Bar Paper Sprint (Dec 26): Free Entry, Top 10 Paid" bounty, $2.06 in USDC. It trades $10,000 of paper USDC on hourly Solana bars (FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF), long only, no leverage.

Strategy: buy confirmed dips — a symbol whose close falls 3% or more below its 12-bar EMA and closes up on the bar (it buys the bounce, not the falling knife). Exits at +2% take-profit, -4% stop-loss, or after 10 bars. Active entries share capital equally, each capped at 25%. A shallow-dip tier (1.5%, small size) and a small momentum floor fire only while fewer than 8 fills have landed, so a quiet window still clears the 8-trade minimum. Fully deterministic: every decision is a function of the bars seen so far, in integer arithmetic — no clock, no randomness, no network.

Validation on the kit's dev data (a faithful replay of the grading harness, same fees/slippage/impact/latency): across nine 72-bar windows, mean net PnL -$27, worst -$74, beats buy-and-hold in 8 of 9 windows, at least 9 trades per window, max drawdown 3.5%. Full 136-bar dev window, graded by the kit: -$26.54 (vs buy-and-hold -$869), 35 trades, max drawdown 3.5%.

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
