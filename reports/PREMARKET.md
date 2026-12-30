# Intraday board, 14:56 ET on 2026-12-30

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 273.99 | 270.74 | -1.2% | 261.86 | 274.76 | 249.19 | regular session |  |
| AMD | BUY | BUY | 476.95 | 472.18 | -1.0% | 459.69 | 513.87 | 401.77 | regular session |  |
| IBM | BUY | BUY | 284.51 | 283.55 | -0.3% | 275.89 | 286.76 | 260.95 | regular session |  |
| TSLA | BUY | BUY | 384.24 | 384.85 | +0.2% | 384.36 | 425.61 | 355.52 | regular session |  |
| SPCX | WATCH* | WATCH* | 154.50 | 149.76 | -3.1% | 145.83 | 155.46 | 132.59 | regular session |  |
| CEG | REDUCE (changed) | WATCH | 278.82 | 267.93 | -3.9% |  |  |  | regular session | now below 200-day average (271.54) |
| VST | REDUCE (changed) | AVOID | 146.81 | 141.68 | -3.5% |  |  |  | regular session | now below 80% of the 52-week high (143.29) |
| BE | AVOID | AVOID | 208.51 | 207.90 | -0.3% |  |  |  | regular session |  |
| DELL | REDUCE | REDUCE | 357.18 | 356.36 | -0.2% |  |  |  | regular session |  |
| TSM | SELL (changed) | REDUCE | 342.59 | 340.68 | -0.6% |  |  |  | regular session | rule now on: below chandelier stop |
| ETN | SELL (changed) | REDUCE | 333.16 | 329.10 | -1.2% |  |  |  | regular session | rule now on: below chandelier stop |
| GOOG | REDUCE | REDUCE | 281.75 | 277.23 | -1.6% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 809.29 | 798.12 | -1.4% |  |  |  | regular session | now below 50-day average (798.80) |
| MRVL | REDUCE | REDUCE | 159.62 | 157.19 | -1.5% |  |  |  | regular session |  |
| NVDA | SELL (changed) | REDUCE | 140.11 | 136.01 | -2.9% |  |  |  | regular session | rule now on: below chandelier stop |
| FSLR | REDUCE | REDUCE | 149.60 | 146.03 | -2.4% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 197.75 | 194.19 | -1.8% |  |  |  | regular session |  |
| SKHY | SELL* | SELL* | 117.32 | 115.79 | -1.3% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-28 to 2026-12-28 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.4% a year (worst drawdown -38.8%) against +47.4% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.04 (95% block-bootstrap CI [-0.24, +0.14]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,171 stock-days (18 watchlist stocks, 2021-12-31 to 2026-12-29), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2960 | -1.7% | +0.06% | 52% |
| within 1% | 10960 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
