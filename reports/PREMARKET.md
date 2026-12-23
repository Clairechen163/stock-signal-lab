# Intraday board, 14:55 ET on 2026-12-23

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | BUY | 504.94 | 479.40 | -5.1% | 446.55 | 513.87 | 377.03 | regular session | now below 50-day average (491.97) |
| AMZN | BUY | BUY | 269.62 | 272.27 | +1.0% | 257.12 | 272.81 | 241.48 | regular session | now above breakout level (270.16) |
| IBM | BUY | BUY | 281.44 | 279.70 | -0.6% | 266.06 | 286.76 | 247.98 | regular session |  |
| TSLA | BUY | BUY | 391.54 | 393.87 | +0.6% | 384.45 | 425.61 | 350.27 | regular session |  |
| SPCX | WATCH* | WATCH* | 151.77 | 155.63 | +2.5% | 141.66 | 155.94 | 127.50 | regular session | now above breakout level (154.31) |
| CEG | WATCH | WATCH | 280.73 | 281.70 | +0.3% | 258.00 | 282.27 | 235.91 | regular session | now above breakout level (281.29) |
| VST | WATCH | WATCH | 148.90 | 149.02 | +0.1% | 134.94 | 149.32 | 122.88 | regular session |  |
| SKHY | AVOID* | AVOID* | 131.37 | 126.38 | -3.8% |  |  |  | regular session |  |
| DELL | AVOID (changed) | REDUCE | 355.68 | 358.58 | +0.8% |  |  |  | regular session | rule now off: volatility spike |
| TSM | REDUCE | REDUCE | 358.04 | 347.41 | -3.0% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 337.04 | 334.33 | -0.8% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 285.87 | 285.31 | -0.2% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 822.17 | 811.35 | -1.3% |  |  |  | regular session | now below 50-day average (813.49) |
| BE | REDUCE | REDUCE | 210.72 | 214.22 | +1.7% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 174.90 | 161.81 | -7.5% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 224.49 | 207.71 | -7.5% |  |  |  | regular session |  |
| FSLR | REDUCE | REDUCE | 153.15 | 149.63 | -2.3% |  |  |  | regular session |  |
| NVDA | SELL | SELL | 141.44 | 139.64 | -1.3% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-22 to 2026-12-18 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +39.1% a year (worst drawdown -41.1%) against +44.4% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.09 (95% block-bootstrap CI [-0.25, +0.06]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,133 stock-days (18 watchlist stocks, 2021-12-27 to 2026-12-21), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2940 | -1.7% | +0.05% | 51% |
| within 1% | 10954 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |
