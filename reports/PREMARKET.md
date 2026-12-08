# After-hours board, 18:48 ET on 2026-12-08

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 259.43 | 258.33 | -0.4% | 258.83 | 271.41 | 240.80 | after-hours |  |
| IBM | BUY | BUY | 286.19 | 285.23 | -0.3% | 246.96 | 286.76 | 227.89 | after-hours |  |
| SPCX | AVOID* | AVOID* | 135.12 | 133.50 | -1.2% |  |  |  | after-hours |  |
| SKHY | AVOID* | AVOID* | 127.75 | 127.32 | -0.3% |  |  |  | after-hours |  |
| AMD | REDUCE | REDUCE | 418.96 | 415.60 | -0.8% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 341.99 | 337.51 | -1.3% |  |  |  | after-hours |  |
| TSM | REDUCE | REDUCE | 337.64 | 337.09 | -0.2% |  |  |  | after-hours |  |
| ETN | REDUCE | REDUCE | 329.02 | 326.65 | -0.7% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 739.55 | 735.00 | -0.6% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 280.06 | 279.70 | -0.1% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 131.05 | 130.90 | -0.1% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 146.79 | 145.53 | -0.9% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 188.74 | 184.50 | -2.2% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 181.20 | 179.10 | -1.2% |  |  |  | after-hours |  |
| TSLA | SELL | SELL | 364.70 | 361.66 | -0.8% |  |  |  | after-hours |  |
| CEG | SELL | SELL | 240.12 | 239.10 | -0.4% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 129.86 | 129.76 | -0.1% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 145.04 | 144.90 | -0.1% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-07 to 2026-12-04 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.7% a year (worst drawdown -38.8%) against +45.0% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.01 (95% block-bootstrap CI [-0.20, +0.21]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,101 stock-days (18 watchlist stocks, 2021-12-10 to 2026-12-08), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2939 | -1.7% | +0.06% | 52% |
| within 1% | 10958 | +0.0% | +0.02% | 51% |
| up 1-3% | 3402 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
