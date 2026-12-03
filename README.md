# Stocks Race Bot — Donchian Trend + Dip Scalp

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/17T-ProGimank/makefun-stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/17T-ProGimank/makefun-stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A causal trading bot for the [stocks-race-24h-20261202-0400](https://make.fun/c/stocks-race-24h-20261202-0400) bounty ($100): it trades four tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) on 1-minute on-chain bars with $1,000 of paper money, long only, no leverage.

## Strategy

- **Core trend:** Donchian breakout — buy when the close breaks above the highest close of the previous 240 minutes (50% of cash), exit when it falls below the lowest close of the previous 240 minutes. Only multi-hour swings clear the ~42 bps round-trip cost.
- **Dip scalp:** small 12.5%-of-cash buys after a ≥0.3% 5-minute dip with an uptick; exits at +0.4% / −1.5% only while the position is still small, so it never cuts a trend position short. Keeps trade count above the 20-trade guardrail.

Fully causal and deterministic: no future data, no clock, no randomness. See [methodology.md](methodology.md) for the honest dev-grade numbers and limits.

## Dev grade (local, same harness as the server)

- **Net PnL +$6.36**, 46 trades, max drawdown 0.81%, Sharpe 0.017, 0 rejected orders, guardrails met.
- Neighbours: W=270 / scalp 0.4% → +$9.27 (24 trades — rejected: too close to the 20-trade guardrail), W=300 → +$6.63 (22 trades).
- Referral code: `m4psg5rh` — https://make.fun/r/m4psg5rh

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript)
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte-for-byte
- `methodology.md` — strategy, dev grade, and honest limits
