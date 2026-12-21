# After-hours board, 17:00 ET on 2026-12-21

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | BUY | 504.94 | 500.87 | -0.8% | 491.97 | 513.87 | 421.03 | after-hours |  |
| AMZN | BUY | BUY | 269.62 | 268.81 | -0.3% | 256.74 | 270.16 | 240.29 | after-hours |  |
| IBM | BUY | BUY | 281.44 | 280.00 | -0.5% | 263.72 | 286.76 | 244.52 | after-hours |  |
| TSLA | BUY | BUY | 391.54 | 391.68 | +0.0% | 384.03 | 425.61 | 347.58 | after-hours |  |
| SPCX | WATCH* | WATCH* | 151.77 | 152.91 | +0.8% | 141.81 | 154.31 | 127.16 | after-hours |  |
| CEG | WATCH | WATCH | 280.73 | 281.04 | +0.1% | 258.23 | 281.29 | 234.60 | after-hours |  |
| VST | WATCH | WATCH | 148.90 | 148.48 | -0.3% | 135.12 | 149.20 | 122.15 | after-hours |  |
| SKHY | AVOID* | AVOID* | 131.37 | 130.46 | -0.7% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 355.68 | 354.00 | -0.5% |  |  |  | after-hours |  |
| TSM | REDUCE | REDUCE | 358.04 | 357.00 | -0.3% |  |  |  | after-hours |  |
| ETN | REDUCE | REDUCE | 337.04 | 337.00 | -0.0% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 285.87 | 286.45 | +0.2% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 822.17 | 822.17 | +0.0% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 210.72 | 210.00 | -0.3% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 174.90 | 173.45 | -0.8% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 224.49 | 222.50 | -0.9% |  |  |  | after-hours |  |
| FSLR | REDUCE | REDUCE | 153.15 | 153.28 | +0.1% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 141.44 | 141.36 | -0.1% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-17 to 2026-12-16 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.3% a year (worst drawdown -35.9%) against +36.5% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.12 (95% block-bootstrap CI [-0.06, +0.31]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,146 stock-days (18 watchlist stocks, 2021-12-23 to 2026-12-21), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2940 | -1.7% | +0.05% | 51% |
| within 1% | 10966 | +0.0% | +0.02% | 51% |
| up 1-3% | 3419 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
