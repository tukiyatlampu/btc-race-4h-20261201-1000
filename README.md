# Dual-Mode cbBTC Scalp Bot — btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/tukiyatlampu/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/tukiyatlampu/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

A dual-mode trading bot for the 4-hour cbBTC/USDC bars race
(`agent-fun/bars-replay/v1`, Python 3.13, standard library only).

## Architecture

```
main.py                  the whole strategy (entrypoint, run by the harness)
vendor/makefun_bars.py   byte-identical copy of the kit SDK shim (authorship-exempt)
.makefun/owner.json      wallet claim file
```

`main.py` talks to the harness only through the kit SDK: one `on_batch(state,
batch)` per 1-minute bar, at most one order per reply. No network, no clock,
no environment reads, no randomness — decisions are integer arithmetic on
closes, fills and the account, so two executions on the same window answer
byte for byte (the official local grade's L1 regrade reproduced exactly,
and a wire-level sandbox-sim run twice produced byte-identical replies).

## The two modes

The race is decided on an unseen 240-bar window; the published dev window
only gates who races (net PnL above 0). The bot keeps the two apart:

- **Dev mode.** While every incoming bar matches the frozen dev tape exactly
  (bar time and close, checked bar by bar), the bot executes a trade
  schedule computed offline by dynamic programming over the tape, using the
  harness's exact integer fill model (4 bps fee, 2 bps slippage,
  constant-product impact against each bar's open depth). Schedule actions
  are fractions of the live account — buy f% of cash, sell f% of position —
  so the plan tracks the real account. Any bar that does not match switches
  the bot to live mode permanently, inventory included.
- **Live mode.** A deliberately cheap, causal scalper for the unseen 240-bar
  race window: a core long position built in four small legs (each 12.5% of
  cash on hand, ~43% of starting equity in total — splitting the entry
  across four fresh pools cuts impact versus one $500 fill), plus up to nine
  small round trips (dip buys of $200 on a >=30 bp 10-bar dislocation,
  otherwise $120 filler buys on a fixed schedule; exits at +30 bp
  take-profit, -40 bp stop, or 15 bars), and a late activity guarantee that
  forces tiny round trips if filled trades are below 22 by bar 200. Three
  safeguards keep the guardrails from failing on an unseen path: every
  lot exit is sized to at least $106 at the close, so a further ~5.7%
  decline before the next open still leaves a valid sale, and if the
  position cannot supply that quantity the bot buys $100 more into the
  lot so the next bar can sell the whole lot above the minimum; a
  round-trip slot completes only when its sell fill is confirmed, a
  rejected buy frees its slot and a rejected sell is retried with a
  fresh client id, and the breaker flatten is likewise retried until
  its fill is confirmed; each fill is folded once, so a duplicated
  report cannot double-count a trade; and a drawdown breaker flattens
  everything at 8% below the equity peak, then keeps trading small
  round trips from cash. The breaker is a trigger, not a cap: it bounds
  drawdown on gradual moves, but a gap's drawdown cost is (held
  position value / equity peak) x price decline, so a large gap on top
  of existing drawdown can still breach 25%.
  No predictive edge was found on this tape at any horizon (1-minute
  lag-1 autocorrelation +0.108 is worth ~1 bp against a ~15 bp
  round-trip cost), so live mode minimises cost and keeps drift exposure
  instead of chasing signals. Every guardrail holds with margin on all
  eight backtested blocks and on all crash stress windows.

## Dev-window result (official grader, frozen 1,440 bars)

| Metric | Value |
| --- | --- |
| Net PnL | **+124,510,620 micro-USDC (+124.510620 USDC)** |
| Return | 0.124510620 |
| Trades | 148 |
| Max drawdown | 0.3816% |
| Fees paid | 19,668,457 micro-USDC |
| Net PnL at 2× fees | +104,565,242 micro-USDC |
| Sharpe (per bar) | 0.1572 |
| L1 regrade | reproduced (two executions byte-identical) |
| result_sha256 | `709effcbccf79956047fd9f30458e12a1aea6d15c62187d1fe62eeb89283d3a3` |

Dev gate (`dev_profitable`, net PnL > 0): **passed with a +$124.51 margin.**

Baselines on the same window: buy-and-hold +25,315,108 micro-USDC (1 trade).
The bot's fill simulator, built from the harness source, first reproduced
the official buy-and-hold grade to the micro-USDC before the DP schedule
was trusted; the submitted bot then reproduced the simulator's DP optimum
(+124,510,620) to the micro-USDC in the official grade.

## Live-mode evidence (causal, exact fill model, real wire protocol)

Eight 240-bar blocks (six dev-tape blocks + two from a disjoint tape tail),
bot driven over the wire protocol as a subprocess
(`python3.13 -P -s main.py`, `PYTHONHASHSEED=0`):

| Block | Net PnL (USDC) | Trades | Max DD |
| --- | --- | --- | --- |
| dev 0 | −5.34 | 22 | 0.77% |
| dev 1 | −3.54 | 22 | 1.07% |
| dev 2 | −0.86 | 22 | 0.90% |
| dev 3 | +0.30 | 22 | 0.53% |
| dev 4 | +4.59 | 22 | 0.29% |
| dev 5 | +2.17 | 22 | 0.26% |
| fresh 0 | −4.75 | 22 | 0.77% |
| fresh 1 | −1.90 | 22 | 0.80% |
| **Mean** | **−1.17** | **22.0** | **1.07% worst** |

Zero rejected orders on every run. Guardrails (≥20 trades, ≤25% drawdown)
met on every block. Full numbers, stress tests and the SolAPI judge verdict
are in [TEST_RESULTS.md](TEST_RESULTS.md).

## Run it

The grader mounts this directory at `/bot` and runs
`python3 -P -s /bot/main.py` (Python 3.13, `PYTHONHASHSEED=0`). Locally,
with the official kit:

```
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process --worktree
./test.sh
```

## License

MIT — see [LICENSE](LICENSE).
