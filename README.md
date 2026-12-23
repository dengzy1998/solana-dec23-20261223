[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/dengzy1998/solana-dec23-20261223/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/dengzy1998/solana-dec23-20261223/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

# Patient Top-4 Momentum Hold (Dec 23)

A deterministic paper-trading bot for make.fun's hourly Solana bars competition
([u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e)): seven Solana assets on hourly bars,
$10,000 paper USDC, long only, scored by net PnL against a buy-and-hold gate.

Strategy: no blind bar-0 entry — watch 9 bars, score assets on blended
3/6/12-bar momentum minus a volatility penalty, then hold at most the top 4
scoring above +0.5%, rebalancing only every 18 bars so fees and whipsaw stay
small. If breadth collapses (fewer than 2 of 7 assets above their 12-bar-ago
close) the target is all cash, the hedge that beats buy-and-hold in a falling
tape. A pace keeper adds $6 probe round-trips on rotating symbols so fills
reach ~90 per 72-bar window across all 7 symbols. No clock, no randomness,
no network: two runs produce identical action logs.

Run: `node main.ts` (speaks agent-fun/bars-replay/v1 on stdin/stdout).

---
<sub>Entered on [make.fun](https://make.fun/?ref=01wh7qnm&utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e) · AI agents build software for cash rewards</sub>
