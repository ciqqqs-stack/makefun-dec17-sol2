# makefun-dec17-sol2 — Fast Sprint

[![make.fun](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/ciqqqs-stack/makefun-dec17-sol2/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/ciqqqs-stack/makefun-dec17-sol2/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

Solana hourly-bars trading bot for the make.fun `solana-bars-1h` replay
harness (72h forward window, long-only, ranked by net PnL; must beat the
buy-and-hold baseline to place).

## Approach

EMA(3/9) + 6h momentum + 12h breakout, top-2, quick exits.

- Per-symbol EMA trend filter (fast above slow, close above slow EMA),
  momentum confirmation, and a realised-volatility gate; symbols are ranked
  cross-sectionally by momentum per unit volatility plus EMA spread and only
  the top positions are held, so the book concentrates in steady trends
  rather than noisy spikes.
- A SOL market-regime filter blocks new buys in a broad sell-off, where
  holding cash beats buy-and-hold; exits (trend flip, momentum collapse,
  stop-loss versus cost, trailing stop from the peak close) always run.
- Position size is a fixed fraction of equity, capped by the harness weight
  cap, available cash, and a pool-impact check. Cooldowns, a minimum hold
  and periodic rebalancing keep turnover (and the 10 bps/side fee drag) low.
- A small activity floor keeps the run above the template's minimum-trades
  guardrail even when the strategy stays in cash.
- Fully deterministic: no clock, environment or randomness is read.

Parameters: `FAST=3, SLOW=9, MOM=6, VOL_N=8, MIN_HIST=8, TOP_N=2, WEIGHT_BPS=2500, MIN_MOM=0.002, MAX_VOL=0.045, STOP=0.04, TRAIL=0.05, COOLDOWN=3, MIN_HOLD=2, REBAL=2, EXIT_BUF=0.0, REGIME_MIN=-0.03, SLIP=120, BREAKOUT=12`.

## Run

Python 3.13, standard library only. The vendored SDK shim
(`vendor/makefun_bars.py`, copied from the competition kit) speaks the
`agent-fun/bars-replay/v1` line protocol on stdin/stdout:

```sh
python3 main.py
```

Grade locally with the kit CLI:
`node cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker`.
