# Strategy — pumpfun-6h-sharpest-20261213

Momentum trend-follower on pump.fun bonding curves, for
`agent-fun/replay/v2` (`pumpfun-replay/v2`, 10 SOL paper, ranked by net PnL;
prize requires net PnL > 0 after all fees).

## Idea

Don't snipe the launch. Wait a few slots, then buy only a curve that is
*already climbing on real buying*: price up over a ~20-slot window, recent
net flow positive and material, several distinct wallets buying, creator
has not sold, and the coin has not already gone vertical. One small buy
per coin (0.04 SOL), no adds, fast exits.

## Entry (one buy per coin, 0.04 SOL, decided 6–90 slots after creation)

- real SOL reserve 0.5–20 SOL at decision time;
- momentum: price now ≥ +8% over the price ~20 slots ago (newest snapshot
  at least 12 slots old), and ≤ +60% over the create price (don't chase a
  vertical spike);
- recent flow (last 15 slots): net ≥ +0.08 SOL, ≥ 2 distinct buyers;
- ≥ 5 distinct non-creator buyers in total; sells by others ≤ 50% of buys;
- creator has not sold;
- size: min(0.04 SOL, 1% of the real SOL reserve), at least 0.01 SOL;
- at most 5 open positions (harness cap), cash must cover buy + tx fees.

## Exit (full position)

- take-profit +18% over cost (cost = SOL spent + tx fees paid);
- stop-loss −7%;
- trailing stop: once up ≥ +8%, exit on a 5% fall from the best value;
- max hold 120 slots; stale 120 slots with no trade;
- creator sells while held → exit at once;
- recent net flow < −0.5 SOL over 15 slots → exit.

Valuation uses the bonding-curve sale value after the 125 bps curve fees
(95 protocol + 30 creator), minus one tx fee.

## Guardrail pacing (probes)

The run must make a round trip of ≥ 0.01 SOL on at least 20 coins, max
drawdown ≤ 50%. When coins traded so far lag 24 prorated over the 6-hour
window (block time from the first event), the bot opens a 0.01 SOL probe
on the most liquid curve traded in the batch whose recent flow is not
negative, and sells it all as soon as the buy lands. At most one probe in
flight.

## Iteration (dev window, `grade-local --driver process`, 128,058 events)

- v1 (momentum ≥ +6%, run-up ≤ +80%, flow ≥ 0.05 SOL, ≥ 4 buyers, sell
  ratio ≤ 60%, stake 0.05 SOL, TP +20% / SL −8%, trail 10%/6%, hold 150):
  **net −0.184 SOL**, 226 fills / 113 coins, win rate 24.8%, max drawdown
  2.04%, action_log `ab38c64426b8cace…`.
- v2 (tightened entry above, stake 0.04 SOL, TP +18% / SL −7%, trail
  8%/5%, hold 120): **net −0.090 SOL** (return −0.90%, 90% interval
  −0.165…−0.011 SOL), 137 fills / 68 coins, 68 round trips, win rate
  22.1%, max drawdown 0.97%, 0 rejected / 4 failed; fees 0.057 SOL curve
  + 0.015 SOL tx; at 2× fees −0.160 SOL; top 3 coins = 46% of gains,
  without them −0.14 SOL. **Guardrails met** (68 coins ≥ 0.01 SOL round
  trips ≫ 20, drawdown ok).

v2 halves the dev-window loss and drawdown versus v1, so v2 was kept.

**Honest read:** on the dev window this bot still loses a little (net
PnL below hold-cash, so it would not qualify for a prize on this window)
with a tiny drawdown. The final window is fresh 6-hour data collected
after the deadline; whether it trends more kindly is unknowable in
advance. The value is small capped losses per trade and a guardrail
comfortably met.

## Determinism

Pure function of the harness batches: no clock, no randomness, no
environment, no network, no I/O beyond the protocol. Iteration only over
insertion-ordered maps and sets.

- Final file, two independent `grade-local` runs: net PnL identical
  (−0.089901697 SOL) and **action_log_sha256 identical**
  `6e3c34b8017321d8b24f9588471a6c4fb7496ee87407e46b8ca789b07855f094`;
  L1 regrade reproduced byte for byte both times. (result_sha256 differs
  between runs because it carries the local Node version, v24.22.1 vs the
  server grader's v26.13.1 — the action log is the determinism proof.)
