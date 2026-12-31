# Intraday board, 15:15 ET on 2026-12-31

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 271.84 | 270.03 | -0.7% | 262.29 | 274.76 | 249.98 | regular session |  |
| IBM | BUY | BUY | 285.59 | 279.51 | -2.1% | 277.33 | 286.76 | 261.95 | regular session |  |
| TSLA | BUY | BUY | 387.54 | 390.36 | +0.7% | 384.75 | 425.61 | 356.56 | regular session |  |
| AMD | WATCH | WATCH | 473.05 | 465.92 | -1.5% | 460.15 | 513.87 | 403.47 | regular session |  |
| SPCX | WATCH* | WATCH* | 151.00 | 151.94 | +0.6% | 146.50 | 155.46 | 133.76 | regular session |  |
| BE | AVOID | AVOID | 210.36 | 204.84 | -2.6% |  |  |  | regular session |  |
| DELL | REDUCE | REDUCE | 359.36 | 357.26 | -0.6% |  |  |  | regular session |  |
| CEG | REDUCE | REDUCE | 270.99 | 267.40 | -1.3% |  |  |  | regular session |  |
| TSM | SELL (changed) | REDUCE | 341.38 | 338.88 | -0.7% |  |  |  | regular session | now below chandelier stop (339.18) |
| VST | REDUCE | REDUCE | 142.48 | 139.43 | -2.1% |  |  |  | regular session |  |
| ETN | SELL (changed) | REDUCE | 331.14 | 324.02 | -2.2% |  |  |  | regular session | now below chandelier stop (329.18) |
| GOOG | REDUCE | REDUCE | 278.39 | 276.91 | -0.5% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 807.05 | 795.02 | -1.5% |  |  |  | regular session | now below 50-day average (796.78) |
| MRVL | REDUCE | REDUCE | 157.96 | 155.54 | -1.5% |  |  |  | regular session |  |
| NVDA | SELL (changed) | REDUCE | 136.67 | 134.89 | -1.3% |  |  |  | regular session | now below chandelier stop (136.38) |
| FSLR | REDUCE | REDUCE | 146.54 | 146.54 | +0.0% |  |  |  | regular session |  |
| ALAB | SELL (changed) | REDUCE | 195.03 | 192.72 | -1.2% |  |  |  | regular session | rule now on: below chandelier stop |
| SKHY | SELL* | SELL* | 116.08 | 115.24 | -0.7% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-29 to 2026-12-29 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.6% a year (worst drawdown -41.1%) against +41.0% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.08 (95% block-bootstrap CI [-0.22, +0.08]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,176 stock-days (18 watchlist stocks, 2022-01-03 to 2026-12-30), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2960 | -1.7% | +0.06% | 52% |
| within 1% | 10963 | +0.0% | +0.02% | 51% |
| up 1-3% | 3420 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
