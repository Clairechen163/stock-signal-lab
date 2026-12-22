# Intraday board, 14:39 ET on 2026-12-22

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | BUY | 504.94 | 473.74 | -6.2% | 446.27 | 513.87 | 375.93 | regular session | now below 50-day average (491.97) |
| AMZN | BUY | BUY | 269.62 | 272.01 | +0.9% | 257.11 | 272.55 | 241.50 | regular session | now above breakout level (270.16) |
| IBM | BUY | BUY | 281.44 | 280.95 | -0.2% | 266.12 | 286.76 | 248.22 | regular session |  |
| TSLA | BUY | BUY | 391.54 | 393.02 | +0.4% | 384.41 | 425.61 | 350.35 | regular session |  |
| SPCX | WATCH* | WATCH* | 151.77 | 151.25 | -0.3% | 141.57 | 154.31 | 127.89 | regular session |  |
| CEG | WATCH | WATCH | 280.73 | 278.25 | -0.9% | 257.93 | 281.29 | 235.63 | regular session |  |
| VST | WATCH | WATCH | 148.90 | 147.57 | -0.9% | 134.91 | 149.20 | 122.68 | regular session |  |
| SKHY | AVOID* | AVOID* | 131.37 | 125.36 | -4.6% |  |  |  | regular session |  |
| DELL | AVOID (changed) | REDUCE | 355.68 | 346.36 | -2.6% |  |  |  | regular session | rule now off: volatility spike |
| TSM | REDUCE | REDUCE | 358.04 | 346.33 | -3.3% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 337.04 | 329.09 | -2.4% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 285.87 | 285.73 | -0.0% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 822.17 | 799.08 | -2.8% |  |  |  | regular session | now below 50-day average (813.49) |
| BE | REDUCE | REDUCE | 210.72 | 205.07 | -2.7% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 174.90 | 160.79 | -8.1% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 224.49 | 208.92 | -6.9% |  |  |  | regular session |  |
| FSLR | REDUCE | REDUCE | 153.15 | 151.01 | -1.4% |  |  |  | regular session |  |
| NVDA | SELL | SELL | 141.44 | 135.55 | -4.2% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-21 to 2026-12-18 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +46.2% a year (worst drawdown -38.8%) against +48.3% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.02 (95% block-bootstrap CI [-0.24, +0.15]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,146 stock-days (18 watchlist stocks, 2021-12-23 to 2026-12-21), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2940 | -1.7% | +0.05% | 51% |
| within 1% | 10966 | +0.0% | +0.02% | 51% |
| up 1-3% | 3419 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
