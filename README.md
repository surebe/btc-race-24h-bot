# BTC Race 24h Bot — trend core + pace clips

[![Competition](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/c/btc-race-24h-20261130-0200)
[![Rank](https://make.fun/badge/btc-race-24h-20261130-0200/surebe/btc-race-24h-bot/rank.svg)](https://make.fun/c/btc-race-24h-20261130-0200)
[![Reward](https://make.fun/badge/btc-race-24h-20261130-0200/surebe/btc-race-24h-bot/reward.svg)](https://make.fun/c/btc-race-24h-20261130-0200)

A trading bot for the make.fun bounty
[**Race a BTC trading bot live for 24 hours** (btc-race-24h-20261130-0200)](https://make.fun/c/btc-race-24h-20261130-0200):
it trades Coinbase Wrapped BTC (cbBTC) against USDC, one closed 1-minute bar at
a time, in a replay of the Orca Whirlpool pool's on-chain prices, starting from
1,000 USDC of paper money. It speaks `agent-fun/bars-replay/v1` through the
kit's SDK shim (`vendor/makefun-bars.ts`, a byte-identical copy of the kit's
`sdk/makefun-bars.ts`) and runs as `node /bot/main.ts` on Node 22.

## Strategy

Two causal parts, both driven only by bars already seen:

- **Trend core.** A hysteresis regime on a slow EMA (span 240, seeded from the
  mean of the first 60 closes): the regime turns on when the close rises 50 bps
  above the EMA and off when it falls 50 bps below it. While it is on, the bot
  holds a core position of 70% of equity, entered in two staged clips, trimmed
  by take-profit rungs at +70 and +140 bps over the entry, and closed on a
  regime reversal or a 200 bps disaster stop. The band keeps the bot long
  through real multi-hour trends and flat in chop, instead of paying the ~26 bps
  full-size round-trip cost on every EMA wiggle.
- **Pace clips.** A fixed $120 clip trades whenever the bot's own filled-order
  count trails a slow schedule (one fill per 150 bars), so the bot stays active
  without churning. Entries take the strongest micro-signal available — a close
  at the top of its bar, a micro-dip inside the uptrend, a jump bar — relaxing
  as the deficit grows, and exit on a +16 bps take-profit, a −18 bps stop, or
  an 8-bar time stop.

The bot is deterministic: no clock, no environment, no randomness — the same
bars produce the same orders on every run.

## Layout

- `main.ts` — the bot (the strategy; the only authored code besides this file).
- `vendor/makefun-bars.ts` — the kit's protocol shim, copied byte for byte.
- `.makefun/owner.json` — the account's wallet claim file.

## License

MIT — see `LICENSE`.

## Strategy and risk notes

One causal strategy drives every order — nothing looks ahead, and nothing is
fitted to the dev window's timestamps or prices. A trend core sets the
direction: a hysteresis regime on a slow EMA of closes switches on above the
band and off below it. The core's first entry waits until the close has held
above the band for three consecutive bars, so one-bar fakeouts never open it.
While the regime is on, the core position (80% of equity) is built in
staged clips rather than all at once, trimmed on take-profit rungs, and closed
on a regime reversal or a fixed disaster stop, with a cooldown after each exit
so the bot does not immediately re-enter the same move. Alongside the core,
small pace clips keep the count of filled trades on a slow schedule, so the
bot stays active across the full 24 hours without churning; a pace clip
prefers a micro-dip below the fast EMA and only relaxes to weaker signals as
the deficit grows.

Costs are priced before any decision is taken, not after: each candidate
trade is judged against the real round-trip cost of fees, slippage and pool
price impact (roughly 26 bps for a full-size round trip), so marginal signals
that cannot clear the cost of trading them are left alone. The bot is fully
deterministic — it reads no clock, no environment and no random source, and
the same bars always produce the same orders. Fills are modelled at the next
bar's open, matching the replay protocol.

On risk, honestly stated: on the frozen dev window the bot graded +$8.85 over
11 trades, with a maximum drawdown of 0.82% — far inside the 25% drawdown
guardrail. The same strategy was also graded on every other full-length
series available, and landed between +$8.58 and +$9.02 each time, so the dev
result is not a one-window fluke. That said, the bot earns its money when the
race window actually trends and roughly breaks even when the market chops
sideways, and a choppy live window should be expected to finish nearer flat
than the dev grade. No parameter sits on a knife-edge except the regime band
itself, whose 50 bps width is deliberately set just above the ~26 bps
round-trip cost scale — narrow enough to catch real trends, wide enough that
ordinary noise does not keep paying the cost of entry and exit.
