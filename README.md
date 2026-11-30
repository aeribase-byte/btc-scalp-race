# btc-scalp-race

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/aeribase-byte/btc-scalp-race/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/aeribase-byte/btc-scalp-race/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A trading bot for make.fun's BTC scalp race. It trades Coinbase Wrapped BTC
(cbBTC) against USDC on 1-minute bars, rebalancing toward a slow-trend target
weight in $100 slices: 80% invested when the close is above its 60-bar SMA,
30% when below, with a nudge on strong 5-bar moves and a 90% target for 30 bars
after a sharp 1-minute drop or jump. Long only, at most one $100 trade per bar,
deterministic, standard library only.

Dev window (24h, 1,440 bars): net PnL +$5.68, 85 trades, 1.57% max drawdown.

## Run it

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout. Grade it on the dev
window with the kit:

```sh
node cli/makefun.mjs grade-local --kit . --bot <repository> --driver docker
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
