# Intraday board, 15:41 ET on 2026-12-30

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 273.99 | 271.49 | -0.9% | 261.90 | 274.76 | 249.34 | regular session |  |
| AMD | BUY | BUY | 476.95 | 473.63 | -0.7% | 459.77 | 513.87 | 402.05 | regular session |  |
| IBM | BUY | BUY | 284.51 | 284.65 | +0.0% | 275.94 | 286.76 | 261.12 | regular session |  |
| TSLA | BUY | BUY | 384.24 | 386.32 | +0.5% | 384.39 | 425.61 | 355.34 | regular session |  |
| SPCX | WATCH* | WATCH* | 154.50 | 150.31 | -2.7% | 145.86 | 155.46 | 132.69 | regular session |  |
| CEG | REDUCE (changed) | WATCH | 278.82 | 270.11 | -3.1% |  |  |  | regular session | now below 200-day average (271.54) |
| VST | REDUCE (changed) | AVOID | 146.81 | 142.54 | -2.9% |  |  |  | regular session | now below 80% of the 52-week high (143.29) |
| BE | AVOID | AVOID | 208.51 | 209.60 | +0.5% |  |  |  | regular session |  |
| DELL | REDUCE | REDUCE | 357.18 | 358.51 | +0.4% |  |  |  | regular session |  |
| TSM | REDUCE | REDUCE | 342.59 | 342.09 | -0.1% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 333.16 | 331.24 | -0.6% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 281.75 | 278.28 | -1.2% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 809.29 | 804.97 | -0.5% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 159.62 | 157.86 | -1.1% |  |  |  | regular session |  |
| NVDA | SELL (changed) | REDUCE | 140.11 | 136.39 | -2.7% |  |  |  | regular session | rule now on: below chandelier stop |
| FSLR | REDUCE | REDUCE | 149.60 | 146.09 | -2.3% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 197.75 | 195.50 | -1.1% |  |  |  | regular session |  |
| SKHY | SELL* | SELL* | 117.32 | 116.24 | -0.9% |  |  |  | regular session |  |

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
