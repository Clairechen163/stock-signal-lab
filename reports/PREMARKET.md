# Intraday board, 14:15 ET on 2026-12-24

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | WATCH (changed) | BUY | 487.62 | 480.70 | -1.4% | 453.81 | 513.87 | 387.83 | regular session | now below 50-day average (487.24) |
| AMZN | BUY | BUY | 273.24 | 273.70 | +0.2% | 259.66 | 274.25 | 245.55 | regular session |  |
| IBM | BUY | BUY | 280.08 | 283.50 | +1.2% | 270.33 | 286.76 | 253.30 | regular session |  |
| TSLA | BUY | BUY | 394.02 | 392.88 | -0.3% | 385.47 | 425.61 | 353.53 | regular session |  |
| SPCX | WATCH* | WATCH* | 154.91 | 154.98 | +0.0% | 143.34 | 155.29 | 129.63 | regular session |  |
| CEG | WATCH | WATCH | 281.66 | 280.51 | -0.4% | 257.71 | 282.22 | 237.18 | regular session |  |
| VST | WATCH | WATCH | 147.92 | 148.73 | +0.5% | 134.37 | 149.03 | 122.90 | regular session |  |
| DELL | REDUCE (changed) | AVOID | 360.77 | 367.20 | +1.8% |  |  |  | regular session | rule now on: death cross |
| SKHY | AVOID* | AVOID* | 127.49 | 124.10 | -2.7% |  |  |  | regular session |  |
| TSM | REDUCE | REDUCE | 349.85 | 347.52 | -0.7% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 335.89 | 335.28 | -0.2% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 285.50 | 287.83 | +0.8% |  |  |  | regular session |  |
| BE | REDUCE | REDUCE | 217.51 | 212.18 | -2.5% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 814.77 | 813.74 | -0.1% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 164.58 | 160.15 | -2.7% |  |  |  | regular session |  |
| FSLR | REDUCE | REDUCE | 150.71 | 149.21 | -1.0% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 211.97 | 205.80 | -2.9% |  |  |  | regular session |  |
| NVDA | REDUCE (changed) | SELL | 140.81 | 140.90 | +0.1% |  |  |  | regular session | rule now off: below chandelier stop |

## Does deciding before the open help?

From 2022-03-23 to 2026-12-22 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +38.5% a year (worst drawdown -38.3%) against +30.6% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.18 (95% block-bootstrap CI [-0.03, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,156 stock-days (18 watchlist stocks, 2021-12-28 to 2026-12-23), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 847 | -5.3% | +0.32% | 50% |
| down 1-3% | 2950 | -1.7% | +0.06% | 52% |
| within 1% | 10957 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
