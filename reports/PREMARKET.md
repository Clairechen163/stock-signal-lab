# Intraday board, 13:57 ET on 2026-12-17

> Educational research code, not investment advice. Past results do not predict future returns.

The board's rules with each stock's latest trade standing in for today's close; the history before it is daily closes. The volume rules keep their value from the last close, so a label changes only when the price move switches a price-based rule (the last column says which).

| ticker | label now | board at close | close | latest | change | pullback entry | breakout | stop | session | what the move changes |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | BUY | 454.45 | 500.66 | +10.2% | 496.06 | 501.66 | 422.12 | regular session | now above 50-day average (498.96) |
| IBM | BUY | BUY | 267.77 | 270.64 | +1.1% | 258.23 | 286.76 | 240.12 | regular session |  |
| AMZN | BUY (changed) | WATCH | 250.29 | 259.11 | +3.5% | 256.38 | 263.00 | 239.65 | regular session | now above 50-day average (256.40) |
| SPCX | WATCH* | WATCH* | 147.21 | 151.06 | +2.6% | 142.13 | 151.36 | 127.88 | regular session | now above breakout level (149.55) |
| SKHY | AVOID* | AVOID* | 128.35 | 134.68 | +4.9% |  |  |  | regular session |  |
| DELL | REDUCE | REDUCE | 322.70 | 350.04 | +8.5% |  |  |  | regular session |  |
| CEG | REDUCE | REDUCE | 252.00 | 266.02 | +5.6% |  |  |  | regular session | now above 50-day average (259.41) |
| BE | REDUCE | REDUCE | 192.02 | 213.83 | +11.4% |  |  |  | regular session | now above 50-day average (204.35) |
| VST | REDUCE | REDUCE | 130.27 | 135.98 | +4.4% |  |  |  | regular session |  |
| GEV | REDUCE | REDUCE | 767.07 | 803.19 | +4.7% |  |  |  | regular session |  |
| MRVL | REDUCE | REDUCE | 159.15 | 174.14 | +9.4% |  |  |  | regular session |  |
| ALAB | REDUCE | REDUCE | 207.41 | 237.54 | +14.5% |  |  |  | regular session |  |
| TSLA | REDUCE (changed) | SELL | 363.56 | 376.83 | +3.7% |  |  |  | regular session | now above chandelier stop (375.04) |
| TSM | REDUCE (changed) | SELL | 333.40 | 355.17 | +6.5% |  |  |  | regular session | now above chandelier stop (334.75); rule now off: MACD bearish |
| ETN | REDUCE (changed) | SELL | 315.24 | 330.71 | +4.9% |  |  |  | regular session | now above chandelier stop (319.28); rule now off: MACD bearish |
| GOOG | REDUCE (changed) | SELL | 261.96 | 275.41 | +5.1% |  |  |  | regular session | now above chandelier stop (269.30) |
| NVDA | SELL | SELL | 123.28 | 137.48 | +11.5% |  |  |  | regular session |  |
| FSLR | REDUCE (changed) | SELL | 140.54 | 147.12 | +4.7% |  |  |  | regular session | now above chandelier stop (145.46) |

## Does deciding before the open help?

From 2022-03-16 to 2026-12-15 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +37.6% a year (worst drawdown -38.3%) against +29.8% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.03, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**. *Stability: same verdict in 10 of the last 10 runs.*

## Do opening gaps carry into the day?

Across 19,131 stock-days (18 watchlist stocks, 2021-12-20 to 2026-12-16), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes. *Stability: same verdict in 10 of the last 10 runs.*

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2943 | -1.7% | +0.04% | 51% |
| within 1% | 10967 | +0.0% | +0.02% | 51% |
| up 1-3% | 3410 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 974 | +5.6% | -0.14% | 47% |
