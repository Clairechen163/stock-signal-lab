# Pre-market board, 05:21 ET on 2026-12-15

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | BUY | 270.75 | 272.20 | +0.5% | 254.62 | 286.76 | 236.15 | pre-market |  |
| AMZN | WATCH | WATCH | 253.28 | 254.07 | +0.3% | 246.14 | 268.28 | 230.29 | pre-market |  |
| SPCX | WATCH* | WATCH* | 146.95 | 145.66 | -0.9% | 142.89 | 147.24 | 128.49 | pre-market |  |
| SKHY | AVOID* | AVOID* | 124.14 | 122.38 | -1.4% |  |  |  | pre-market |  |
| AMD | REDUCE | REDUCE | 408.50 | 411.80 | +0.8% |  |  |  | pre-market |  |
| DELL | REDUCE | REDUCE | 298.61 | 303.00 | +1.5% |  |  |  | pre-market |  |
| VST | REDUCE | REDUCE | 127.60 | 128.90 | +1.0% |  |  |  | pre-market |  |
| MRVL | REDUCE | REDUCE | 147.51 | 149.58 | +1.4% |  |  |  | pre-market |  |
| ALAB | REDUCE | REDUCE | 184.34 | 187.86 | +1.9% |  |  |  | pre-market |  |
| TSLA | SELL | SELL | 362.57 | 364.50 | +0.5% |  |  |  | pre-market |  |
| TSM | SELL | SELL | 323.20 | 320.65 | -0.8% |  |  |  | pre-market |  |
| ETN | SELL | SELL | 317.45 | 315.00 | -0.8% |  |  |  | pre-market |  |
| CEG | SELL | SELL | 235.70 | 237.00 | +0.6% |  |  |  | after-hours |  |
| GOOG | SELL | SELL | 263.04 | 264.29 | +0.5% |  |  |  | pre-market |  |
| GEV | SELL | SELL | 703.58 | 710.80 | +1.0% |  |  |  | pre-market |  |
| BE | SELL | SELL | 176.65 | 177.35 | +0.4% |  |  |  | pre-market |  |
| NVDA | SELL | SELL | 123.62 | 123.90 | +0.2% |  |  |  | pre-market |  |
| FSLR | SELL | SELL | 143.36 | 144.25 | +0.6% |  |  |  | after-hours |  |

## Does deciding before the open help?

From 2022-03-10 to 2026-12-10 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.0% a year (worst drawdown -35.9%) against +35.7% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.14 (95% block-bootstrap CI [-0.06, +0.34]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,121 stock-days (18 watchlist stocks, 2021-12-16 to 2026-12-14), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2949 | -1.7% | +0.05% | 52% |
| within 1% | 10965 | +0.0% | +0.02% | 51% |
| up 1-3% | 3404 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |
