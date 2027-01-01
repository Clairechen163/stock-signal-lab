# After-hours board, 19:59 ET on 2026-12-31

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 270.02 | 269.72 | -0.1% | 262.29 | 274.76 | 249.59 | after-hours |  |
| IBM | BUY | BUY | 279.22 | 278.51 | -0.3% | 277.31 | 286.76 | 261.66 | after-hours |  |
| TSLA | BUY | BUY | 389.99 | 389.60 | -0.1% | 384.74 | 425.61 | 355.59 | after-hours |  |
| AMD | WATCH | WATCH | 466.37 | 465.01 | -0.3% | 460.17 | 513.87 | 402.41 | after-hours |  |
| SPCX | WATCH* | WATCH* | 152.34 | 152.92 | +0.4% | 146.52 | 155.46 | 133.28 | after-hours |  |
| BE | AVOID | AVOID | 205.54 | 204.26 | -0.6% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 357.60 | 356.20 | -0.4% |  |  |  | after-hours |  |
| CEG | REDUCE | REDUCE | 267.20 | 265.20 | -0.7% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 138.68 | 138.31 | -0.3% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 277.68 | 277.26 | -0.2% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 796.68 | 792.41 | -0.5% |  |  |  | after-hours | now below 50-day average (794.92) |
| MRVL | REDUCE | REDUCE | 155.54 | 155.04 | -0.3% |  |  |  | after-hours |  |
| FSLR | REDUCE | REDUCE | 147.05 | 147.82 | +0.5% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 193.04 | 191.19 | -1.0% |  |  |  | after-hours | now below chandelier stop (192.52) |
| TSM | SELL | SELL | 339.09 | 338.76 | -0.1% |  |  |  | after-hours |  |
| ETN | SELL | SELL | 324.49 | 323.70 | -0.2% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 134.85 | 134.45 | -0.3% |  |  |  | after-hours |  |
| SKHY | SELL* | SELL* | 115.24 | 115.14 | -0.1% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-30 to 2026-12-30 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.7% a year (worst drawdown -38.3%) against +29.0% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.02, +0.39]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,181 stock-days (18 watchlist stocks, 2022-01-04 to 2026-12-31), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2961 | -1.7% | +0.06% | 52% |
| within 1% | 10971 | +0.0% | +0.02% | 50% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 982 | +5.5% | -0.11% | 47% |
