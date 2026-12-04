# Pre-market board, 04:09 ET on 2026-12-04

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | WATCH (changed) | BUY | 258.78 | 253.61 | -2.0% | 244.10 | 271.41 | 225.07 | pre-market | now below 50-day average (255.70); rule now on: MACD bearish; rule now off: volatility spike |
| TSLA | BUY | BUY | 424.76 | 413.19 | -2.7% | 390.47 | 425.61 | 355.22 | pre-market |  |
| IBM | BUY | BUY | 274.67 | 271.80 | -1.0% | 243.69 | 275.22 | 228.00 | pre-market |  |
| AMD | WATCH | WATCH | 490.43 | 463.00 | -5.6% | 423.46 | 586.47 | 344.39 | pre-market | now below chandelier stop (472.60) |
| DELL | REDUCE (changed) | WATCH | 376.18 | 356.50 | -5.2% |  |  |  | pre-market | rule now on: below 200-day |
| BE | REDUCE (changed) | WATCH | 227.18 | 210.74 | -7.2% |  |  |  | pre-market | now below 50-day average (221.13); now below 200-day average (225.54) |
| SPCX | AVOID* | AVOID* | 138.74 | 134.87 | -2.8% |  |  |  | pre-market |  |
| SKHY | AVOID* | AVOID* | 140.42 | 131.26 | -6.5% |  |  |  | pre-market |  |
| TSM | REDUCE | REDUCE | 376.05 | 360.80 | -4.1% |  |  |  | pre-market |  |
| GEV | REDUCE | REDUCE | 841.39 | 810.00 | -3.7% |  |  |  | pre-market |  |
| ETN | REDUCE | REDUCE | 356.01 | 343.00 | -3.7% |  |  |  | pre-market | now below chandelier stop (344.56) |
| CEG | REDUCE | REDUCE | 263.50 | 256.29 | -2.7% |  |  |  | pre-market |  |
| GOOG | REDUCE | REDUCE | 287.74 | 282.70 | -1.8% |  |  |  | pre-market |  |
| MRVL | REDUCE | REDUCE | 161.45 | 150.68 | -6.7% |  |  |  | pre-market |  |
| VST | REDUCE | REDUCE | 133.72 | 130.23 | -2.6% |  |  |  | pre-market |  |
| ALAB | REDUCE | REDUCE | 217.50 | 203.60 | -6.4% |  |  |  | pre-market |  |
| NVDA | SELL | SELL | 150.57 | 143.93 | -4.4% |  |  |  | pre-market |  |
| FSLR | SELL | SELL | 153.22 | 152.60 | -0.4% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-03 to 2026-12-02 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.9% a year (worst drawdown -35.9%) against +39.6% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.07 (95% block-bootstrap CI [-0.13, +0.27]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,086 stock-days (18 watchlist stocks, 2021-12-07 to 2026-12-03), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 816 | -5.2% | +0.33% | 50% |
| down 1-3% | 2930 | -1.7% | +0.07% | 52% |
| within 1% | 10967 | +0.0% | +0.01% | 50% |
| up 1-3% | 3403 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 970 | +5.6% | -0.16% | 47% |
