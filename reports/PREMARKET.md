# Intraday board, 15:29 ET on 2026-12-29

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 274.04 | 273.77 | -0.1% | 261.44 | 274.76 | 248.58 | regular session |  |
| AMD | BUY | BUY | 484.13 | 477.90 | -1.3% | 459.32 | 513.87 | 398.16 | regular session | now below 50-day average (483.88) |
| IBM | BUY | BUY | 281.79 | 284.71 | +1.0% | 274.04 | 286.76 | 258.21 | regular session |  |
| TSLA | WATCH (changed) | BUY | 385.83 | 383.98 | -0.5% | 383.30 | 425.61 | 353.02 | regular session | rule now on: below 50-day, below chandelier stop |
| SPCX | WATCH* | WATCH* | 154.47 | 154.78 | +0.2% | 145.23 | 155.46 | 132.53 | regular session |  |
| CEG | WATCH | WATCH | 275.06 | 277.07 | +0.7% | 257.88 | 282.22 | 238.73 | regular session |  |
| VST | AVOID (changed) | WATCH | 147.99 | 146.82 | -0.8% |  |  |  | regular session | now below 200-day average (146.95) |
| BE | AVOID | AVOID | 214.14 | 210.06 | -1.9% |  |  |  | regular session |  |
| SKHY | SELL* (changed) | AVOID* | 121.48 | 117.18 | -3.5% |  |  |  | regular session | rule now on: MACD bearish, below chandelier stop |
| DELL | REDUCE | REDUCE | 357.63 | 358.86 | +0.3% |  |  |  | regular session |  |
| TSM | REDUCE | REDUCE | 348.03 | 343.30 | -1.4% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 336.07 | 333.75 | -0.7% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 285.76 | 282.26 | -1.2% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 816.09 | 809.91 | -0.8% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 161.91 | 159.69 | -1.4% |  |  |  | regular session |  |
| NVDA | REDUCE | REDUCE | 141.85 | 139.91 | -1.4% |  |  |  | regular session |  |
| FSLR | REDUCE | REDUCE | 149.97 | 149.24 | -0.5% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 208.85 | 197.74 | -5.3% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-25 to 2026-12-24 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +40.7% a year (worst drawdown -39.1%) against +42.3% (-38.5%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.02 (95% block-bootstrap CI [-0.17, +0.15]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,166 stock-days (18 watchlist stocks, 2021-12-30 to 2026-12-28), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2959 | -1.7% | +0.06% | 52% |
| within 1% | 10956 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
