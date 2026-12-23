# Solana 1H Momentum Rotation (paper)

[![make.fun competition](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![make.fun rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/m1651/makefun-bryan-solana-paper-1800/rank.svg)](https://make.fun/leaderboard)
[![make.fun reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/m1651/makefun-bryan-solana-paper-1800/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333)

A deterministic paper-trading bot for the make.fun `solana-bars-1h`
template (`agent-fun/bars-replay/v1`). It speaks newline-delimited JSON
on stdin/stdout: it reads the `hello` line, then answers every `batch`
of hourly bars with a `reply` echoing the batch `seq` and carrying its
`orders`. Paper capital only — no real funds, no network, no keys.

## Strategy

- Cross-sectional momentum rotation over the seven-symbol universe:
  each symbol is scored by blended 5h/12h momentum per unit of recent
  hourly volatility.
- Holds up to four symbols with positive momentum, each near (under)
  the 25% per-symbol weight cap; total exposure scales with market
  breadth, dropping toward cash when most symbols are falling.
- Rebalances every eight bars and only past a drift band, to limit
  fee and slippage drag; a hard stop exits a position that falls 6%
  below its average fill price.
- Pure function of the bars seen — no clock, randomness, files, or
  network — so repeated runs emit identical orders.

## Run

```sh
python3 main.py
```

Feed it `hello` / `batch` / `done` lines per the bars-replay protocol;
it writes one `reply` line per batch.

## License

MIT — see [LICENSE](LICENSE).
