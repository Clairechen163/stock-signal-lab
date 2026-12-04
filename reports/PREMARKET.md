# After-hours board, 16:57 ET on 2026-12-04

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| TSLA | BUY | BUY | 410.65 | 411.70 | +0.3% | 390.34 | 425.61 | 354.40 | after-hours |  |
| IBM | BUY | BUY | 270.61 | 269.65 | -0.4% | 243.63 | 275.22 | 226.81 | after-hours |  |
| AMZN | WATCH | WATCH | 254.52 | 254.36 | -0.1% | 244.87 | 271.41 | 225.57 | after-hours |  |
| SPCX | AVOID* | AVOID* | 132.01 | 131.69 | -0.2% |  |  |  | after-hours |  |
| SKHY | AVOID* | AVOID* | 132.32 | 131.68 | -0.5% |  |  |  | after-hours |  |
| AMD | REDUCE | REDUCE | 451.14 | 448.78 | -0.5% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 355.17 | 353.50 | -0.5% |  |  |  | after-hours |  |
| TSM | REDUCE | REDUCE | 358.41 | 357.51 | -0.3% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 215.51 | 213.50 | -0.9% |  |  |  | after-hours |  |
| ETN | REDUCE | REDUCE | 342.78 | 342.78 | +0.0% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 785.17 | 784.46 | -0.1% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 281.75 | 281.55 | -0.1% |  |  |  | after-hours |  |
| CEG | REDUCE | REDUCE | 248.05 | 248.83 | +0.3% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 151.91 | 150.50 | -0.9% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 129.05 | 128.66 | -0.3% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 201.43 | 200.33 | -0.5% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 138.81 | 136.26 | -1.8% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 149.66 | 150.00 | +0.2% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-03 to 2026-12-02 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.9% a year (worst drawdown -35.9%) against +39.6% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.07 (95% block-bootstrap CI [-0.13, +0.27]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,104 stock-days (18 watchlist stocks, 2021-12-07 to 2026-12-04), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 825 | -5.3% | +0.32% | 50% |
| down 1-3% | 2937 | -1.7% | +0.06% | 52% |
| within 1% | 10969 | +0.0% | +0.01% | 50% |
| up 1-3% | 3403 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 970 | +5.6% | -0.16% | 47% |
