# Intraday board, 11:30 ET on 2026-12-03

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 262.47 | 258.48 | -1.5% | 255.69 | 271.41 | 236.47 | regular session |  |
| DELL | WATCH | WATCH | 357.15 | 383.60 | +7.4% | 331.44 | 384.37 | 264.76 | regular session | now above breakout level (374.43) |
| TSLA | BUY (changed) | WATCH | 424.59 | 426.01 | +0.3% | 387.06 | 426.86 | 352.45 | regular session | now above breakout level (425.44); rule now off: death cross |
| BE | WATCH | WATCH | 225.79 | 230.82 | +2.2% | 221.21 | 231.28 | 179.09 | regular session | now above breakout level (227.67) |
| IBM | BUY (changed) | WATCH | 252.66 | 273.48 | +8.2% | 242.31 | 274.03 | 226.45 | regular session | now above 80% of the 52-week high (259.71); now above breakout level (253.17) |
| SPCX | AVOID* | AVOID* | 139.87 | 139.92 | +0.0% |  |  |  | regular session |  |
| SKHY | AVOID* | AVOID* | 131.38 | 141.55 | +7.7% |  |  |  | regular session |  |
| AMD | WATCH (changed) | REDUCE | 457.75 | 489.85 | +7.0% | 476.86 | 586.47 | 396.35 | regular session | now above chandelier stop (471.34); rule now off: MACD bearish |
| TSM | REDUCE | REDUCE | 370.61 | 379.09 | +2.3% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 819.28 | 866.46 | +5.8% |  |  |  | regular session |  |
| ETN | REDUCE | REDUCE | 352.11 | 361.61 | +2.7% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 288.49 | 287.52 | -0.3% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 153.92 | 162.64 | +5.7% |  |  |  | regular session |  |
| CEG | REDUCE | REDUCE | 261.14 | 266.71 | +2.1% |  |  |  | regular session | now above 50-day average (263.85) |
| VST | REDUCE | REDUCE | 134.14 | 135.64 | +1.1% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 207.54 | 217.88 | +5.0% |  |  |  | regular session |  |
| NVDA | SELL | SELL | 151.72 | 150.49 | -0.8% |  |  |  | regular session |  |
| FSLR | SELL | SELL | 151.82 | 152.91 | +0.7% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-01 to 2026-11-30 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.0% a year (worst drawdown -41.1%) against +38.8% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.04 (95% block-bootstrap CI [-0.19, +0.09]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,081 stock-days (18 watchlist stocks, 2021-12-06 to 2026-12-02), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 815 | -5.2% | +0.33% | 50% |
| down 1-3% | 2930 | -1.7% | +0.06% | 52% |
| within 1% | 10970 | +0.0% | +0.01% | 51% |
| up 1-3% | 3398 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 968 | +5.6% | -0.16% | 47% |
