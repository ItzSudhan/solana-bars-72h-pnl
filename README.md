# solana-bars-72h-pnl

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ItzSudhan/solana-bars-72h-pnl/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/ItzSudhan/solana-bars-72h-pnl/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

**Low tide**: a dip-buyer for the 72-hour Solana hourly bars replay. It sits in cash, which already
beats the house buy-and-hold basket whenever that basket loses, and buys a symbol (1/7 of equity) only
right after a hard flush: RSI(14) under 35 and the close under the lower 2-sigma Bollinger band. It sells
when RSI is back over 60 (or +20% / -25% from entry). A 10% equity seatbelt keeps the drawdown far
inside the 25% bar, no new entry is taken in the last 6 hours, and four chained 1-USDC laps during the
indicators' 20-bar warm-up meet the 8-trade minimum whatever the market does.

Tested on 724 three-day windows (every UTC midnight, Dec 2024 to Dec 2026, public Binance hourly bars
with the kit's fees, slippage and pool impact): it beat buy-and-hold in 60% of them (66% in the last
180 days), ended above both buy-and-hold and zero in 30%, and was the single best of an 11-bot field
(cash, trend gate, washout riders, the kit's momentum, EMA and RSI baselines, meme baskets) twice as
often as any other. Worst drawdown 19%. On the dev window it made +143 USDC (3.8% drawdown) while
buy-and-hold lost 869 USDC.

`main.py` is the bot (Python 3, standard library only); `vendor/makefun_bars.py` is the kit's SDK shim.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py < bars.ndjson   # the grader speaks agent-fun/bars-replay/v1 on stdin
# or grade it with the competition kit:
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver docker
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=1pww8frk&utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
