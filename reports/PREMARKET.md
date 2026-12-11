# After-hours board, 19:59 ET on 2026-12-10

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | BUY | 278.38 | 277.99 | -0.1% | 250.42 | 286.76 | 230.31 | after-hours |  |
| AMZN | WATCH | WATCH | 249.89 | 249.45 | -0.2% | 241.00 | 268.28 | 223.23 | after-hours |  |
| SPCX | AVOID* | AVOID* | 139.22 | 136.76 | -1.8% |  |  |  | after-hours |  |
| SKHY | AVOID* | AVOID* | 124.62 | 122.78 | -1.5% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 329.99 | 313.00 | -5.1% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 131.62 | 131.00 | -0.5% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 145.17 | 144.18 | -0.7% |  |  |  | after-hours |  |
| BE | REDUCE | REDUCE | 180.31 | 179.14 | -0.6% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 179.50 | 179.50 | +0.0% |  |  |  | after-hours |  |
| AMD | SELL | SELL | 407.45 | 405.60 | -0.5% |  |  |  | after-hours |  |
| TSM | SELL | SELL | 324.26 | 322.25 | -0.6% |  |  |  | after-hours |  |
| TSLA | SELL | SELL | 347.87 | 346.25 | -0.5% |  |  |  | after-hours |  |
| ETN | SELL | SELL | 319.93 | 323.81 | +1.2% |  |  |  | after-hours | now above chandelier stop (321.02) |
| CEG | SELL | SELL | 233.16 | 232.53 | -0.3% |  |  |  | after-hours |  |
| GOOG | SELL | SELL | 268.34 | 266.25 | -0.8% |  |  |  | after-hours |  |
| GEV | SELL | SELL | 691.76 | 685.00 | -1.0% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 125.57 | 125.15 | -0.3% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 140.74 | 140.11 | -0.4% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-09 to 2026-12-08 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +40.5% a year (worst drawdown -37.7%) against +32.9% (-44.6%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.04, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,111 stock-days (18 watchlist stocks, 2021-12-14 to 2026-12-10), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2956 | -1.7% | +0.05% | 52% |
| within 1% | 10955 | +0.0% | +0.02% | 51% |
| up 1-3% | 3398 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
