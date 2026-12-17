# Second-Wind Rider — Pump.fun 6H Paper Sprint (Dec 16)

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/foraiag/pump-paper-sprint-dec16/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911/foraiag/pump-paper-sprint-dec16/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911)

Competition: https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-16-46375911

A deterministic paper-trading bot for make.fun's `pumpfun-replay` template
(`agent-fun/replay/v2`), ranked by net PnL over a 6-hour pump.fun replay
window with 10 SOL of paper capital. No real funds, keys, wallets, or
network access are used; orders go only to the replay harness.

## Strategy

Two entry sleeves share one mechanical risk engine:

1. **Deep-reserve runup** — the coin has already multiplied ~2.4× from its
   first trade, holds a deep real SOL reserve (toward completion), fresh
   net inflow from several distinct buyers is still arriving, price sits
   near its peak, and the creator has not sold recently. Ride strength
   that has proven it can absorb size instead of sniping noise.
2. **Second push** — after a tight sideways consolidation, a broad-based
   burst (many buyers, no dominant wallet, buys dominating volume) breaks
   the range high. Buy the confirmation, not the first spike.

Entries are staged in tranches with tight 300 bps buy slippage (a rejected
fill is a free option against chasing), adds only into positions already
up ≥20%, capped per coin and in total exposure. Exits: −10% stop, a wide
trailing stop armed after +12%, max-hold and stale-tape stops, and an
immediate exit if the creator sells. If the pace of distinct coins traded
projects below the 20-coin round-trip guardrail, a tiny 0.02 SOL qualifier
probe in a liquid, non-crashing curve keeps the guardrail reachable.

Everything is a pure function of the batch stream — no clock, randomness,
environment, or I/O — so the two graded executions match byte for byte.

## Layout

- `main.ts` — entrypoint (`node main.ts`)
- `strategy.ts` — the strategy
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte
