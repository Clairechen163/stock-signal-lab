# After-hours board, 19:59 ET on 2026-12-11

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | BUY | 275.30 | 276.30 | +0.4% | 251.95 | 286.76 | 231.80 | after-hours |  |
| AMZN | WATCH | WATCH | 252.39 | 253.20 | +0.3% | 243.71 | 268.28 | 226.34 | after-hours |  |
| SPCX | WATCH* | WATCH* | 144.76 | 144.56 | -0.1% | 143.64 | 145.05 | 127.93 | after-hours |  |
| SKHY | AVOID* | AVOID* | 128.85 | 129.40 | +0.4% |  |  |  | after-hours |  |
| AMD | REDUCE | REDUCE | 420.28 | 421.70 | +0.3% |  |  |  | after-hours |  |
| DELL | REDUCE | REDUCE | 300.80 | 302.46 | +0.6% |  |  |  | after-hours |  |
| VST | REDUCE | REDUCE | 125.45 | 126.10 | +0.5% |  |  |  | after-hours |  |
| MRVL | REDUCE | REDUCE | 148.86 | 149.80 | +0.6% |  |  |  | after-hours |  |
| ALAB | REDUCE | REDUCE | 187.07 | 187.88 | +0.4% |  |  |  | after-hours |  |
| TSM | SELL | SELL | 330.97 | 331.97 | +0.3% |  |  |  | after-hours |  |
| TSLA | SELL | SELL | 349.17 | 351.54 | +0.7% |  |  |  | after-hours |  |
| ETN | SELL | SELL | 320.37 | 321.75 | +0.4% |  |  |  | after-hours |  |
| CEG | SELL | SELL | 225.93 | 227.19 | +0.6% |  |  |  | after-hours |  |
| GOOG | SELL | SELL | 264.80 | 266.15 | +0.5% |  |  |  | after-hours |  |
| BE | SELL | SELL | 175.94 | 176.94 | +0.6% |  |  |  | after-hours | now above chandelier stop (176.28) |
| GEV | SELL | SELL | 684.93 | 688.90 | +0.6% |  |  |  | after-hours |  |
| NVDA | SELL | SELL | 127.53 | 128.29 | +0.6% |  |  |  | after-hours |  |
| FSLR | SELL | SELL | 144.56 | 145.00 | +0.3% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-10 to 2026-12-09 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.6% a year (worst drawdown -35.9%) against +36.1% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.14 (95% block-bootstrap CI [-0.06, +0.36]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,129 stock-days (18 watchlist stocks, 2021-12-14 to 2026-12-11), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2957 | -1.7% | +0.05% | 52% |
| within 1% | 10968 | +0.0% | +0.02% | 51% |
| up 1-3% | 3401 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
