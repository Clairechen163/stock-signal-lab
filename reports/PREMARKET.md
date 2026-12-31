# Intraday board, 15:53 ET on 2026-12-31

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 271.84 | 269.32 | -0.9% | 262.26 | 274.76 | 249.84 | regular session |  |
| IBM | BUY | BUY | 285.59 | 278.95 | -2.3% | 277.30 | 286.76 | 261.84 | regular session |  |
| TSLA | BUY | BUY | 387.54 | 389.95 | +0.6% | 384.74 | 425.61 | 356.61 | regular session |  |
| AMD | AVOID (changed) | WATCH | 473.05 | 462.00 | -2.3% |  |  |  | regular session | now below 200-day average (462.31) |
| SPCX | WATCH* | WATCH* | 151.00 | 151.63 | +0.4% | 146.48 | 155.46 | 133.79 | regular session |  |
| BE | AVOID | AVOID | 210.36 | 204.82 | -2.6% |  |  |  | regular session |  |
| DELL | REDUCE | REDUCE | 359.36 | 354.90 | -1.2% |  |  |  | regular session |  |
| CEG | REDUCE | REDUCE | 270.99 | 267.23 | -1.4% |  |  |  | regular session |  |
| TSM | SELL (changed) | REDUCE | 341.38 | 338.29 | -0.9% |  |  |  | regular session | now below chandelier stop (339.18) |
| VST | REDUCE | REDUCE | 142.48 | 138.54 | -2.8% |  |  |  | regular session |  |
| ETN | SELL (changed) | REDUCE | 331.14 | 323.50 | -2.3% |  |  |  | regular session | now below chandelier stop (329.18) |
| GOOG | REDUCE | REDUCE | 278.39 | 276.58 | -0.6% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 807.05 | 792.42 | -1.8% |  |  |  | regular session | now below 50-day average (796.78) |
| MRVL | REDUCE | REDUCE | 157.96 | 154.36 | -2.3% |  |  |  | regular session |  |
| NVDA | SELL (changed) | REDUCE | 136.67 | 134.46 | -1.6% |  |  |  | regular session | now below chandelier stop (136.38) |
| FSLR | REDUCE | REDUCE | 146.54 | 146.69 | +0.1% |  |  |  | regular session |  |
| ALAB | SELL (changed) | REDUCE | 195.03 | 190.58 | -2.3% |  |  |  | regular session | rule now on: MACD bearish, below chandelier stop |
| SKHY | SELL* | SELL* | 116.08 | 115.01 | -0.9% |  |  |  | regular session |  |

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
