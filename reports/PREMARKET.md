# Intraday board, 12:54 ET on 2026-12-18

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | BUY | 507.18 | 510.59 | +0.7% | 493.99 | 511.61 | 423.68 | regular session | now above breakout level (508.19) |
| AMZN | BUY | BUY | 259.43 | 265.02 | +2.2% | 256.61 | 265.55 | 240.11 | regular session | now above breakout level (263.00) |
| IBM | BUY | BUY | 270.82 | 277.85 | +2.6% | 260.93 | 286.76 | 242.38 | regular session |  |
| SPCX | WATCH* | WATCH* | 152.41 | 150.53 | -1.2% | 141.96 | 152.71 | 128.04 | regular session |  |
| SKHY | AVOID* (changed) | WATCH* | 136.82 | 130.24 | -4.8% |  |  |  | regular session | now below 50-day average (135.70) |
| DELL | REDUCE | REDUCE | 349.76 | 353.33 | +1.0% |  |  |  | regular session |  |
| TSLA | WATCH (changed) | REDUCE | 376.03 | 389.99 | +3.7% | 381.58 | 425.61 | 345.37 | regular session | now above 50-day average (381.24); now above 200-day average (379.13) |
| TSM | REDUCE | REDUCE | 357.07 | 355.23 | -0.5% |  |  |  | regular session |  |
| CEG | WATCH (changed) | REDUCE | 268.03 | 274.07 | +2.3% | 258.58 | 274.62 | 234.94 | regular session | now above 200-day average (272.71) |
| ETN | REDUCE | REDUCE | 331.68 | 335.93 | +1.3% |  |  |  | regular session |  |
| GOOG | REDUCE | REDUCE | 275.29 | 277.82 | +0.9% |  |  |  | regular session |  |
| VST | REDUCE | REDUCE | 135.50 | 138.91 | +2.5% |  |  |  | regular session | now above 50-day average (135.69) |
| BE | REDUCE | REDUCE | 212.21 | 212.13 | -0.0% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 805.20 | 818.98 | +1.7% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 176.69 | 174.50 | -1.2% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 237.81 | 241.50 | +1.6% |  |  |  | regular session |  |
| FSLR | REDUCE | REDUCE | 148.21 | 148.54 | +0.2% |  |  |  | regular session |  |
| NVDA | SELL | SELL | 137.77 | 138.91 | +0.8% |  |  |  | regular session |  |

## Does deciding before the open help?

From 2022-03-17 to 2026-12-15 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +41.8% a year (worst drawdown -35.9%) against +36.1% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.12 (95% block-bootstrap CI [-0.06, +0.30]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,136 stock-days (18 watchlist stocks, 2021-12-21 to 2026-12-17), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 835 | -5.3% | +0.32% | 50% |
| down 1-3% | 2933 | -1.7% | +0.04% | 51% |
| within 1% | 10968 | +0.0% | +0.02% | 51% |
| up 1-3% | 3417 | +1.7% | +0.10% | 52% |
| gap up 3%+ | 983 | +5.6% | -0.10% | 48% |
