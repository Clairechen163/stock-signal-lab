# Pre-market board, 07:25 ET on 2026-12-02

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY (changed) | WATCH | 262.48 | 265.00 | +1.0% | 260.18 | 271.41 | 240.60 | pre-market | rule now off: MACD bearish |
| TSLA | WATCH | WATCH | 424.46 | 421.03 | -0.8% | 384.84 | 425.31 | 349.07 | pre-market |  |
| IBM | WATCH | WATCH | 246.54 | 247.60 | +0.4% | 241.01 | 253.08 | 228.02 | pre-market |  |
| BE | REDUCE (changed) | WATCH | 227.22 | 216.35 | -4.8% |  |  |  | pre-market | now below 50-day average (223.11); now below 200-day average (224.78) |
| SPCX | AVOID* | AVOID* | 137.50 | 136.00 | -1.1% |  |  |  | pre-market |  |
| SKHY | AVOID* | AVOID* | 133.98 | 131.93 | -1.5% |  |  |  | pre-market |  |
| AMD | REDUCE | REDUCE | 463.70 | 449.36 | -3.1% |  |  |  | pre-market |  |
| DELL | REDUCE | REDUCE | 353.01 | 339.42 | -3.9% |  |  |  | pre-market |  |
| TSM | REDUCE | REDUCE | 378.32 | 372.78 | -1.5% |  |  |  | pre-market |  |
| ETN | REDUCE | REDUCE | 351.36 | 344.62 | -1.9% |  |  |  | pre-market |  |
| GEV | REDUCE | REDUCE | 802.72 | 792.00 | -1.3% |  |  |  | pre-market |  |
| MRVL | REDUCE | REDUCE | 153.67 | 143.57 | -6.6% |  |  |  | pre-market |  |
| GOOG | REDUCE | REDUCE | 296.60 | 295.10 | -0.5% |  |  |  | pre-market |  |
| CEG | REDUCE | REDUCE | 253.43 | 251.27 | -0.9% |  |  |  | pre-market |  |
| VST | REDUCE | REDUCE | 131.01 | 129.50 | -1.2% |  |  |  | pre-market |  |
| ALAB | REDUCE | REDUCE | 226.33 | 202.14 | -10.7% |  |  |  | pre-market | now below chandelier stop (202.24) |
| NVDA | SELL | SELL | 156.67 | 153.92 | -1.8% |  |  |  | pre-market |  |
| FSLR | SELL | SELL | 155.66 | 154.07 | -1.0% |  |  |  | pre-market |  |

## Does deciding before the open help?

From 2022-02-28 to 2026-11-27 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.1% a year (worst drawdown -38.8%) against +45.5% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.01 (95% block-bootstrap CI [-0.24, +0.19]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,076 stock-days (18 watchlist stocks, 2021-12-03 to 2026-12-01), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 811 | -5.2% | +0.31% | 50% |
| down 1-3% | 2924 | -1.7% | +0.06% | 52% |
| within 1% | 10973 | +0.0% | +0.01% | 50% |
| up 1-3% | 3399 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 969 | +5.6% | -0.17% | 47% |
