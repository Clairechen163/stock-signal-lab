# After-hours board, 19:59 ET on 2026-12-09

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | BUY | 257.55 | 256.79 | -0.3% | 256.39 | 268.28 | 238.69 | after-hours |  |
| IBM | BUY | BUY | 283.59 | 283.68 | +0.0% | 248.91 | 286.76 | 229.78 | after-hours |  |
| SPCX | AVOID* | AVOID* | 137.98 | 138.35 | +0.3% |  |  |  | after-hours |  |
| SKHY | AVOID* | AVOID* | 133.79 | 131.98 | -1.4% |  |  |  | after-hours |  |
| AMD | REDUCE | REDUCE | 437.85 | 437.78 | -0.0% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 354.01 | 355.50 | +0.4% |  |  |  | after-hours |  |
| TSM | REDUCE | REDUCE | 341.43 | 342.64 | +0.4% |  |  |  | after-hours |  |
| ETN | REDUCE | REDUCE | 336.56 | 336.70 | +0.0% |  |  |  | after-hours |  |
| GEV | REDUCE | REDUCE | 741.49 | 748.00 | +0.9% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 137.04 | 136.24 | -0.6% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 193.59 | 196.85 | +1.7% |  |  |  | after-hours |  |
| GOOG | REDUCE | REDUCE | 278.59 | 279.06 | +0.2% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 153.88 | 154.35 | +0.3% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 192.18 | 194.00 | +0.9% |  |  |  | after-hours |  |
| TSLA | SELL | SELL | 349.02 | 351.46 | +0.7% |  |  |  | after-hours |  |
| CEG | SELL | SELL | 242.32 | 242.70 | +0.2% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 132.82 | 134.39 | +1.2% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 146.32 | 147.00 | +0.5% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-08 to 2026-12-07 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +32.7% a year (worst drawdown -41.1%) against +39.9% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.14 (95% block-bootstrap CI [-0.34, +0.01]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,106 stock-days (18 watchlist stocks, 2021-12-13 to 2026-12-09), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2944 | -1.7% | +0.07% | 52% |
| within 1% | 10962 | +0.0% | +0.02% | 51% |
| up 1-3% | 3398 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
