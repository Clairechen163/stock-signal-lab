# After-hours board, 19:59 ET on 2026-12-07

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | BUY | 268.08 | 267.00 | -0.4% | 244.87 | 275.22 | 227.29 | after-hours |  |
| AMZN | WATCH | WATCH | 255.26 | 255.11 | -0.1% | 246.03 | 271.41 | 227.58 | after-hours |  |
| SPCX | AVOID* | AVOID* | 128.20 | 128.85 | +0.5% |  |  |  | after-hours |  |
| SKHY | AVOID* | AVOID* | 124.67 | 125.51 | +0.7% |  |  |  | after-hours |  |
| ALAB | AVOID | AVOID | 186.61 | 186.28 | -0.2% |  |  |  | after-hours |  |
| AMD | REDUCE | REDUCE | 428.69 | 426.82 | -0.4% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 334.14 | 332.01 | -0.6% |  |  |  | after-hours |  |
| TSM | REDUCE | REDUCE | 340.80 | 341.99 | +0.3% |  |  |  | after-hours |  |
| ETN | REDUCE | REDUCE | 328.21 | 326.90 | -0.4% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 731.42 | 733.99 | +0.4% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 283.98 | 283.88 | -0.0% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 195.27 | 195.10 | -0.1% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 129.21 | 128.75 | -0.4% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 146.71 | 146.39 | -0.2% |  |  |  | after-hours |  |
| TSLA | SELL | SELL | 368.12 | 365.25 | -0.8% |  |  |  | after-hours |  |
| CEG | SELL | SELL | 243.23 | 242.60 | -0.3% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 130.87 | 130.32 | -0.4% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 147.14 | 146.00 | -0.8% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-03 to 2026-12-03 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.6% a year (worst drawdown -35.9%) against +39.3% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.07 (95% block-bootstrap CI [-0.13, +0.27]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,096 stock-days (18 watchlist stocks, 2021-12-09 to 2026-12-07), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2939 | -1.7% | +0.06% | 52% |
| within 1% | 10956 | +0.0% | +0.01% | 50% |
| up 1-3% | 3399 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
