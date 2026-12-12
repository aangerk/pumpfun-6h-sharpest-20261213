# Pump.fun 6h Paper Sprint Bot

[![make.fun · u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/aangerk/pumpfun-6h-sharpest-20261213/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/aangerk/pumpfun-6h-sharpest-20261213/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

A deterministic paper-trading bot for pump.fun bonding curves — a momentum
trend-follower with tight exits and probe round trips — for the make.fun
bounty: https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3

## Strategy

Watch each new curve for a few slots, then buy only when it is already
climbing on real buying: price up ≥ 8% over ~20 slots, recent net flow
≥ 0.08 SOL, ≥ 5 distinct buyers, creator hasn't sold, and not already up
more than 60% from creation. One 0.04 SOL buy per coin, no adds. Exit at
+18% take-profit, −7% stop, a trailing stop once up 8%, a 120-slot hold
cap, or immediately when the creator sells or the flow turns hard
negative. Tiny 0.01 SOL probe round trips keep the 20-coin guardrail on
pace. Full detail: [STRATEGY.md](STRATEGY.md).

## Files

- `main.ts` — the bot (Node 22 standard library only; the kit's
  `sdk/ts/makefun-bot.ts` shim vendored in `vendor/`). Run by the grader as
  `node /bot/main.ts`.
- `STRATEGY.md` — strategy notes and dev-window results.
- `LICENSE` — MIT.

## Local check

From the unpacked kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process
```

Deterministic: no clock, no randomness, no network — two runs produce
byte-identical action logs.
