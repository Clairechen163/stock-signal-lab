# stocklab report
Generated 2026-12-08 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-07 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | 268.08 | -0.9% | +9.2% | 4/18 | 2/15 | 244.87 | 275.22 | 227.29 | buy rank 4/18; +11% vs 200-day average; death cross |
| AMZN | WATCH | 255.26 | +0.3% | -1.9% | 3/18 | 3/15 | 246.03 | 271.41 | 227.58 | +3% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | AVOID* | 128.20 | -2.9% | +3.7% | 6/18 | 3/10 |  |  |  | -11% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 123 days of history) |
| SKHY | AVOID* | 124.67 | -5.8% | +0.6% | 16/18 | 3/10 |  |  |  | -14% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 105 days of history) |
| ALAB | AVOID | 186.61 | -7.4% | +4.0% | 17/18 | 5/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high |
| AMD | REDUCE | 428.69 | -5.0% | +6.0% | 1/18 | 7/15 |  |  |  | -3% vs 200-day average; below 50-day, below 200-day, 20%+ off high, volatility spike, below chandelier stop |
| DELL | REDUCE | 334.14 | -5.9% | +5.4% | 2/18 | 6/15 |  |  |  | -7% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 340.80 | -4.9% | -3.5% | 5/18 | 8/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | REDUCE | 328.21 | -4.3% | +0.7% | 8/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 731.42 | -6.8% | -5.1% | 9/18 | 7/15 |  |  |  | -23% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 283.98 | +0.9% | +0.9% | 10/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 195.27 | -9.4% | +16.6% | 12/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 129.21 | +0.1% | +14.5% | 13/18 | 7/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 146.71 | -3.4% | +9.9% | 14/18 | 6/15 |  |  |  | -24% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSLA | SELL | 368.12 | -10.4% | +7.1% | 7/18 | 10/15 |  |  |  | -3% vs 200-day average; below 50-day, below 200-day, distribution days, high-volume breakdown, 20%+ off high, volatility spike, below chandelier stop |
| CEG | SELL | 243.23 | -1.9% | +1.6% | 11/18 | 9/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 130.87 | -5.7% | -27.8% | 15/18 | 10/15 |  |  |  | -35% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 147.14 | -1.7% | -24.8% | 18/18 | 9/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-04 to 2026-12-07): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +48.4% | 33.5% | 1.35 | -38.6% | 99% | 6.6 |
| Equal-weight watchlist | +44.2% | 35.1% | 1.22 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.6% | 17.4% | 0.82 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.13, 95% block-bootstrap CI [-0.33, +0.51].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 261 | 54 | +0.8% | 59% | 0.34 |
| HOLD | 119 | 40 | -1.9% | 45% | 0.16 |
| WATCH | 168 | 51 | +0.2% | 39% | 0.90 |
| AVOID | 54 | 26 | +5.8% | 58% | 0.19 |
| REDUCE | 161 | 50 | -0.9% | 46% | 0.55 |
| SELL | 78 | 32 | -0.7% | 53% | 0.73 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  WATCH  (score 5/15, close 186.61 on 2026-12-07)
  RSI 41 | -61.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 263.29  (price is below, -29.1%)
    200-day SMA                261.90  (price is below, -28.7%)
    Chandelier stop            167.92  (price is above, +11.1%)
```

```
AMD  REDUCE  (score 7/15, close 428.69 on 2026-12-07)
  RSI 43 | -34.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 526.86  (price is below, -18.6%)
    Chandelier stop            472.39  (price is below, -9.3%)
    200-day SMA                441.51  (price is below, -2.9%)
```

```
NVDA  EXIT  (score 10/15, close 130.87 on 2026-12-07)
  RSI 32 | -45.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                200.93  (price is below, -34.9%)
    50-day SMA                 192.54  (price is below, -32.0%)
    Chandelier stop            161.20  (price is below, -18.8%)
```

```
MRVL  REDUCE  (score 6/15, close 146.71 on 2026-12-07)
  RSI 43 | -53.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 200.33  (price is below, -26.8%)
    200-day SMA                191.84  (price is below, -23.5%)
    Chandelier stop            130.88  (price is above, +12.1%)
```

```
GOOG  REDUCE  (score 7/15, close 283.98 on 2026-12-07)
  RSI 46 | -28.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                332.90  (price is below, -14.7%)
    50-day SMA                 307.08  (price is below, -7.5%)
    Chandelier stop            269.97  (price is above, +5.2%)
```

```
FSLR  EXIT  (score 9/15, close 147.14 on 2026-12-07)
  RSI 38 | -53.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                207.18  (price is below, -29.0%)
    Chandelier stop            183.00  (price is below, -19.6%)
    50-day SMA                 170.09  (price is below, -13.5%)
```

```
SKHY  WATCH  (score 3/10, close 124.67 on 2026-12-07)
  RSI 46 | -37.2% from high since listing
  Only 105 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 145.21  (price is below, -14.1%)
    Chandelier stop            114.26  (price is above, +9.1%)
```

```
ETN  REDUCE  (score 7/15, close 328.21 on 2026-12-07)
  RSI 42 | -28.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                392.77  (price is below, -16.4%)
    50-day SMA                 374.92  (price is below, -12.5%)
    Chandelier stop            319.14  (price is above, +2.8%)
```

```
TSLA  EXIT  (score 10/15, close 368.12 on 2026-12-07)
  RSI 43 | -24.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [volume] Down day closing below the 50-day average on 1.5x+ average volume (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 382.20  (price is below, -3.7%)
    200-day SMA                380.94  (price is below, -3.4%)
    Chandelier stop            369.09  (price is below, -0.3%)
```

```
SPCX  WATCH  (score 3/10, close 128.20 on 2026-12-07)
  RSI 42 | -39.4% from high since listing
  Only 123 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 144.37  (price is below, -11.2%)
    Chandelier stop            124.36  (price is above, +3.1%)
```

```
AMZN  WATCH  (score 3/15, close 255.26 on 2026-12-07)
  RSI 49 | -10.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 255.91  (price is below, -0.3%)
    200-day SMA                247.70  (price is above, +3.1%)
    Chandelier stop            247.66  (price is above, +3.1%)
```

```
IBM  HOLD  (score 2/15, close 268.08 on 2026-12-07)
  RSI 66 | -17.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
  Levels to watch:
    Chandelier stop            254.63  (price is above, +5.3%)
    200-day SMA                241.00  (price is above, +11.2%)
    50-day SMA                 239.67  (price is above, +11.9%)
```

```
GEV  REDUCE  (score 7/15, close 731.42 on 2026-12-07)
  RSI 42 | -37.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                949.04  (price is below, -22.9%)
    50-day SMA                 860.97  (price is below, -15.0%)
    Chandelier stop            713.68  (price is above, +2.5%)
```

```
CEG  EXIT  (score 9/15, close 243.23 on 2026-12-07)
  RSI 44 | -35.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                275.74  (price is below, -11.8%)
    50-day SMA                 263.19  (price is below, -7.6%)
    Chandelier stop            246.85  (price is below, -1.5%)
```

```
VST  REDUCE  (score 7/15, close 129.21 on 2026-12-07)
  RSI 48 | -28.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                149.12  (price is below, -13.4%)
    50-day SMA                 138.12  (price is below, -6.4%)
    Chandelier stop            117.85  (price is above, +9.6%)
```

```
DELL  REDUCE  (score 6/15, close 334.14 on 2026-12-07)
  RSI 45 | -43.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 426.41  (price is below, -21.6%)
    200-day SMA                358.22  (price is below, -6.7%)
    Chandelier stop            286.95  (price is above, +16.4%)
```

```
TSM  REDUCE  (score 8/15, close 340.80 on 2026-12-07)
  RSI 40 | -29.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 406.91  (price is below, -16.2%)
    200-day SMA                402.22  (price is below, -15.3%)
    Chandelier stop            356.72  (price is below, -4.5%)
```

```
BE  REDUCE  (score 7/15, close 195.27 on 2026-12-07)
  RSI 49 | -43.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                226.06  (price is below, -13.6%)
    50-day SMA                 218.24  (price is below, -10.5%)
    Chandelier stop            169.57  (price is above, +15.2%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1083 | +0.24% | +0.71% | -0.47% | 0.005 | 0.181 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1070 | +2.37% | +3.09% | -0.72% | 0.031 | 0.334 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1006 | +8.58% | +9.97% | -1.39% | 0.040 | 0.334 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 530 | +0.38% | +0.65% | -0.28% | 0.150 | 0.552 | 36% | 36% | weak (not significant) |
| below_sma200 | 21d | 519 | +1.69% | +2.85% | -1.15% | 0.021 | 0.334 | 36% | 36% | weak (not significant) |
| below_sma200 | 63d | 480 | +9.52% | +8.86% | +0.66% | 0.727 | 0.985 | 36% | 36% | no edge |
| death_cross | 5d | 159 | -0.05% | +0.69% | -0.73% | 0.062 | 0.341 | 34% | 36% | weak (not significant) |
| death_cross | 21d | 151 | +3.24% | +2.92% | +0.32% | 0.624 | 0.985 | 34% | 36% | no edge |
| death_cross | 63d | 140 | +14.61% | +9.55% | +5.06% | 0.982 | 1.000 | 34% | 36% | no edge |
| rsi_divergence | 5d | 505 | +0.43% | +0.80% | -0.37% | 0.093 | 0.438 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 501 | +3.13% | +3.46% | -0.33% | 0.292 | 0.741 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.46% | -0.63% | 0.288 | 0.741 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.79% | +1.04% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.68% | +3.38% | +0.29% | 0.723 | 0.985 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.31% | -0.97% | 0.168 | 0.554 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1646 | +0.82% | +0.74% | +0.08% | 0.696 | 0.985 | 35% | 36% | no edge |
| macd_bearish | 21d | 1612 | +3.45% | +3.23% | +0.22% | 0.757 | 0.985 | 35% | 36% | no edge |
| macd_bearish | 63d | 1545 | +11.06% | +10.53% | +0.53% | 0.790 | 0.985 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1065 | +0.81% | +0.76% | +0.05% | 0.604 | 0.985 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1055 | +2.56% | +3.23% | -0.67% | 0.056 | 0.341 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1006 | +10.08% | +10.65% | -0.57% | 0.242 | 0.726 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 780 | +1.24% | +0.71% | +0.53% | 0.988 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 750 | +3.51% | +3.09% | +0.42% | 0.806 | 0.985 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 691 | +12.68% | +9.93% | +2.75% | 0.995 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 407 | +1.35% | +0.87% | +0.48% | 0.900 | 1.000 | 50% | 36% | no edge |
| drawdown_20 | 21d | 403 | +2.80% | +3.77% | -0.96% | 0.109 | 0.451 | 50% | 36% | weak (not significant) |
| drawdown_20 | 63d | 375 | +13.72% | +12.57% | +1.15% | 0.750 | 0.985 | 50% | 36% | no edge |
| volatility_spike | 5d | 358 | +1.02% | +0.79% | +0.23% | 0.756 | 0.985 | 47% | 36% | no edge |
| volatility_spike | 21d | 340 | +3.12% | +3.36% | -0.24% | 0.370 | 0.872 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.13% | -0.39% | 0.406 | 0.894 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1367 | +0.80% | +0.73% | +0.06% | 0.648 | 0.985 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1340 | +3.53% | +3.22% | +0.31% | 0.805 | 0.985 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1277 | +11.74% | +10.65% | +1.09% | 0.927 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 105 trading days of history, needs 452); SPCX (only 123 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +29.8% | +14.6% | -63.2% | +99.2% | 0.63 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -71.5% | -48.0% | -74.0% | +90.3% | -0.27 | 2 | 76% | -0.90 | [-1.79, -0.21] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.7% | 0.40 | 10 | 50% | -0.23 | [-1.24, +0.71] | 0.64 |
| MACD > signal | +19.7% | +9.9% | -70.4% | +68.4% | 0.48 | 23 | 51% | -0.16 | [-1.21, +0.92] | 0.81 |
| RSI 30/70 | -4.3% | -2.3% | -50.3% | +45.6% | 0.17 | 1 | 19% | -0.46 | [-2.05, +1.18] | 0.54 |
| Trailing stop 20% | -11.8% | -6.4% | -69.1% | +70.6% | 0.26 | 10 | 54% | -0.37 | [-1.38, +0.59] | 0.49 |
| Volume breakout | +91.8% | +40.5% | -55.7% | +62.1% | 0.85 | 4 | 40% | +0.22 | [-0.90, +1.30] | 0.71 |

### AMD (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +546.3% | +56.2% | -63.0% | +59.5% | 1.04 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +301.9% | +39.4% | -39.1% | +50.6% | 0.91 | 1 | 67% | -0.14 | [-0.65, +0.35] | 0.56 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.34 | [-0.89, +0.18] | 0.21 |
| MACD > signal | +225.6% | +32.6% | -42.4% | +42.7% | 0.87 | 40 | 51% | -0.17 | [-0.79, +0.36] | 0.53 |
| RSI 30/70 | +27.4% | +6.0% | -54.7% | +34.8% | 0.34 | 3 | 35% | -0.71 | [-1.68, +0.15] | 0.14 |
| Trailing stop 20% | +194.8% | +29.5% | -58.9% | +51.8% | 0.76 | 11 | 73% | -0.29 | [-0.74, +0.15] | 0.21 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.24 | [-0.91, +0.39] | 0.49 |

### NVDA (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +975.3% | +76.4% | -47.5% | +51.9% | 1.35 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.21 | [-0.66, +0.19] | 0.33 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.24 | [-0.90, +0.40] | 0.49 |
| MACD > signal | +111.5% | +19.6% | -53.2% | +34.8% | 0.69 | 40 | 51% | -0.66 | [-1.43, -0.01] | 0.07 |
| RSI 30/70 | +27.0% | +5.9% | -33.1% | +25.4% | 0.34 | 2 | 8% | -1.00 | [-1.97, -0.06] | 0.04 |
| Trailing stop 20% | +858.2% | +71.6% | -36.6% | +45.0% | 1.42 | 7 | 90% | +0.08 | [-0.36, +0.53] | 0.73 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.19 | [-1.08, +0.63] | 0.65 |

### MRVL (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +249.3% | +34.8% | -61.3% | +68.6% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +42.8% | +8.9% | -65.2% | +59.3% | 0.44 | 2 | 69% | -0.34 | [-0.79, +0.07] | 0.12 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.29 | [-0.91, +0.33] | 0.36 |
| MACD > signal | +112.0% | +19.7% | -62.5% | +50.5% | 0.60 | 43 | 51% | -0.17 | [-0.96, +0.53] | 0.66 |
| RSI 30/70 | +52.7% | +10.6% | -32.1% | +32.3% | 0.48 | 2 | 21% | -0.30 | [-1.20, +0.64] | 0.55 |
| Trailing stop 20% | +95.2% | +17.3% | -53.3% | +56.8% | 0.56 | 15 | 75% | -0.21 | [-0.75, +0.25] | 0.39 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.25 | [-1.16, +0.60] | 0.59 |

### GOOG (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +190.2% | +29.0% | -33.8% | +32.0% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.02 | [-0.47, +0.50] | 0.93 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.21 | [-0.89, +0.45] | 0.54 |
| MACD > signal | +33.5% | +7.1% | -25.4% | +22.2% | 0.42 | 43 | 51% | -0.54 | [-1.17, +0.13] | 0.12 |
| RSI 30/70 | +31.9% | +6.8% | -20.4% | +19.1% | 0.44 | 4 | 27% | -0.51 | [-1.28, +0.37] | 0.21 |
| Trailing stop 20% | +66.1% | +12.9% | -40.4% | +29.5% | 0.56 | 6 | 91% | -0.40 | [-0.83, -0.03] | 0.06 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.03 | [-0.76, +0.83] | 0.95 |

### FSLR (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +14.7% | +3.3% | -60.0% | +55.5% | 0.33 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +9.7% | +2.2% | -51.1% | +41.5% | 0.26 | 4 | 57% | -0.08 | [-0.71, +0.49] | 0.80 |
| Close > 50-day SMA | +29.6% | +6.4% | -46.8% | +40.1% | 0.35 | 29 | 48% | +0.02 | [-0.53, +0.60] | 0.95 |
| MACD > signal | -61.1% | -20.2% | -74.1% | +40.8% | -0.35 | 48 | 49% | -0.68 | [-1.37, -0.06] | 0.04 |
| RSI 30/70 | +25.9% | +5.7% | -42.8% | +31.1% | 0.33 | 2 | 28% | -0.01 | [-0.92, +0.74] | 0.99 |
| Trailing stop 20% | -1.7% | -0.4% | -57.9% | +45.2% | 0.21 | 12 | 68% | -0.12 | [-0.66, +0.35] | 0.61 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.33 | [-1.11, +0.46] | 0.45 |

### ETN (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +160.8% | +25.7% | -34.5% | +34.6% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.38 | [-0.78, +0.02] | 0.07 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.40 | [-1.02, +0.25] | 0.23 |
| MACD > signal | +27.7% | +6.0% | -26.5% | +22.5% | 0.37 | 48 | 50% | -0.46 | [-1.21, +0.24] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.48 | [-1.42, +0.59] | 0.32 |
| Trailing stop 20% | +194.1% | +29.4% | -23.6% | +30.7% | 0.99 | 2 | 93% | +0.16 | [-0.09, +0.45] | 0.26 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.49 | [-1.33, +0.40] | 0.27 |

### TSLA (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +33.3% | +7.1% | -62.4% | +58.8% | 0.41 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -34.1% | -9.5% | -60.7% | +40.4% | -0.05 | 4 | 47% | -0.46 | [-1.28, +0.35] | 0.27 |
| Close > 50-day SMA | +40.4% | +8.4% | -41.1% | +38.9% | 0.40 | 42 | 52% | -0.01 | [-0.71, +0.80] | 0.99 |
| MACD > signal | +368.9% | +44.6% | -36.1% | +41.0% | 1.10 | 41 | 50% | +0.69 | [+0.04, +1.42] | 0.05 |
| RSI 30/70 | +42.9% | +8.9% | -52.7% | +41.3% | 0.41 | 4 | 44% | +0.00 | [-0.71, +0.70] | 1.00 |
| Trailing stop 20% | +21.5% | +4.8% | -47.9% | +45.8% | 0.33 | 11 | 71% | -0.08 | [-0.69, +0.53] | 0.77 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.03 | [-0.85, +1.00] | 0.94 |

### AMZN (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +121.6% | +20.9% | -32.4% | +34.1% | 0.73 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +31.2% | +6.7% | -41.4% | +28.3% | 0.37 | 2 | 75% | -0.36 | [-0.98, +0.20] | 0.22 |
| Close > 50-day SMA | +20.4% | +4.5% | -45.5% | +23.3% | 0.31 | 35 | 63% | -0.42 | [-1.13, +0.26] | 0.23 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 51 | 51% | -0.68 | [-1.39, -0.01] | 0.06 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.11 | [-0.60, +0.84] | 0.77 |
| Trailing stop 20% | +84.1% | +15.7% | -27.6% | +30.4% | 0.63 | 3 | 88% | -0.10 | [-0.41, +0.22] | 0.54 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.60 | [-1.50, +0.25] | 0.17 |

### IBM (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +154.7% | +25.0% | -37.5% | +32.0% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +72.5% | +13.9% | -28.7% | +22.7% | 0.69 | 3 | 71% | -0.18 | [-0.86, +0.53] | 0.62 |
| Close > 50-day SMA | +58.0% | +11.6% | -43.2% | +25.7% | 0.56 | 28 | 61% | -0.30 | [-0.76, +0.28] | 0.24 |
| MACD > signal | +130.8% | +22.1% | -43.1% | +24.3% | 0.95 | 30 | 51% | +0.08 | [-0.50, +0.86] | 0.81 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.61 | [-0.36, +1.55] | 0.22 |
| Trailing stop 20% | +93.4% | +17.1% | -45.9% | +30.8% | 0.67 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.11 |
| Volume breakout | +53.2% | +10.7% | -30.9% | +17.2% | 0.68 | 11 | 40% | -0.19 | [-1.08, +0.71] | 0.68 |

### GEV (2025-01-13 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +92.0% | +41.1% | -40.4% | +56.8% | 0.89 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.2% | -38.3% | +53.8% | 1.10 | 1 | 94% | +0.21 | [+0.00, +0.55] | 0.12 |
| Close > 50-day SMA | +79.1% | +36.0% | -32.7% | +43.0% | 0.93 | 15 | 61% | +0.04 | [-0.59, +0.66] | 0.91 |
| MACD > signal | +46.2% | +22.2% | -34.8% | +41.9% | 0.69 | 17 | 47% | -0.20 | [-0.96, +0.67] | 0.60 |
| RSI 30/70 | +13.9% | +7.1% | -40.4% | +36.8% | 0.37 | 1 | 34% | -0.52 | [-1.65, +0.57] | 0.36 |
| Trailing stop 20% | +44.2% | +21.3% | -45.9% | +49.2% | 0.64 | 5 | 84% | -0.25 | [-0.88, +0.28] | 0.36 |
| Volume breakout | +24.5% | +12.3% | -24.6% | +32.9% | 0.52 | 3 | 34% | -0.37 | [-1.63, +0.85] | 0.54 |

### CEG (2022-11-02 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +165.9% | +27.1% | -50.7% | +49.5% | 0.73 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.1% | -50.7% | +43.1% | 0.60 | 3 | 71% | -0.13 | [-0.61, +0.27] | 0.55 |
| Close > 50-day SMA | +128.2% | +22.4% | -43.6% | +37.1% | 0.73 | 49 | 56% | -0.00 | [-0.51, +0.52] | 1.00 |
| MACD > signal | +15.8% | +3.7% | -48.1% | +37.0% | 0.28 | 42 | 49% | -0.45 | [-1.07, +0.18] | 0.15 |
| RSI 30/70 | +80.2% | +15.5% | -28.7% | +32.8% | 0.60 | 3 | 38% | -0.13 | [-0.88, +0.63] | 0.73 |
| Trailing stop 20% | +72.8% | +14.4% | -56.7% | +44.0% | 0.52 | 9 | 84% | -0.21 | [-0.64, +0.20] | 0.34 |
| Volume breakout | +86.0% | +16.5% | -30.0% | +30.4% | 0.65 | 9 | 38% | -0.08 | [-0.79, +0.62] | 0.85 |

### VST (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +507.8% | +53.9% | -48.8% | +52.4% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +474.0% | +51.8% | -48.8% | +43.9% | 1.18 | 3 | 67% | +0.09 | [-0.24, +0.51] | 0.65 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.62 | [-1.28, +0.02] | 0.06 |
| MACD > signal | +67.2% | +13.1% | -49.0% | +37.2% | 0.52 | 47 | 51% | -0.57 | [-1.19, +0.14] | 0.10 |
| RSI 30/70 | +190.9% | +29.1% | -27.3% | +27.5% | 1.06 | 3 | 22% | -0.03 | [-0.84, +0.76] | 0.94 |
| Trailing stop 20% | +246.4% | +34.6% | -56.3% | +44.5% | 0.89 | 9 | 86% | -0.20 | [-0.62, +0.28] | 0.42 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.09 | [-0.73, +0.98] | 0.83 |

### DELL (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +945.5% | +75.2% | -59.6% | +59.9% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +406.4% | +47.3% | -52.7% | +53.0% | 0.99 | 3 | 70% | -0.24 | [-0.69, +0.18] | 0.28 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.30 | [-0.19, +0.81] | 0.26 |
| MACD > signal | +154.3% | +25.0% | -57.7% | +43.5% | 0.72 | 45 | 53% | -0.51 | [-1.19, +0.18] | 0.14 |
| RSI 30/70 | +170.8% | +26.9% | -25.6% | +30.5% | 0.93 | 4 | 28% | -0.30 | [-1.26, +0.56] | 0.52 |
| Trailing stop 20% | +1070.7% | +80.0% | -55.9% | +51.4% | 1.39 | 7 | 80% | +0.16 | [-0.26, +0.61] | 0.48 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.16 | [-0.91, +0.49] | 0.64 |

### TSM (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +395.5% | +46.6% | -36.8% | +40.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +134.0% | +22.5% | -36.8% | +37.5% | 0.73 | 2 | 83% | -0.42 | [-0.91, +0.02] | 0.07 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.18 | [-0.77, +0.44] | 0.57 |
| MACD > signal | +100.4% | +18.1% | -32.1% | +28.8% | 0.72 | 45 | 49% | -0.42 | [-1.04, +0.18] | 0.16 |
| RSI 30/70 | +24.8% | +5.4% | -23.0% | +19.8% | 0.36 | 3 | 14% | -0.78 | [-1.65, +0.09] | 0.08 |
| Trailing stop 20% | +309.7% | +40.1% | -30.6% | +37.2% | 1.09 | 5 | 91% | -0.05 | [-0.41, +0.29] | 0.76 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.50 | [-1.38, +0.29] | 0.21 |

### BE (2022-09-23 to 2026-12-07)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +840.6% | +70.8% | -66.5% | +91.7% | 1.02 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +406.9% | +47.4% | -67.6% | +76.7% | 0.88 | 5 | 63% | -0.14 | [-0.80, +0.42] | 0.64 |
| Close > 50-day SMA | +373.2% | +45.0% | -49.4% | +69.5% | 0.86 | 30 | 51% | -0.16 | [-0.69, +0.39] | 0.55 |
| MACD > signal | +142.5% | +23.6% | -60.0% | +66.1% | 0.63 | 42 | 51% | -0.39 | [-1.16, +0.22] | 0.25 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.33 | [-1.21, +0.52] | 0.45 |
| Trailing stop 20% | +121.3% | +20.9% | -66.5% | +74.0% | 0.61 | 19 | 60% | -0.42 | [-0.93, +0.10] | 0.11 |
| Volume breakout | +224.6% | +32.5% | -58.1% | +61.2% | 0.74 | 11 | 30% | -0.28 | [-1.00, +0.44] | 0.46 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 105 trading days of history, needs 452); SPCX (only 123 trading days of history, needs 452).

### ALAB

Walk-forward test on 230 unseen days (2026-01-07 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.527 | 0.463 | 0.25 | 0.653 | 0.654 |
| Logistic regression | 0.496 | 0.517 | 0.766 | 0.504 | 0.257 | 0.259 | 0.654 |
| Gradient boosting | 0.487 | 0.517 | 0.839 | 0.473 | 0.279 | 0.549 | 0.654 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 673.1 | 0.0 |  |  |
| Ridge regression | 686.5 | -0.0404 | 0.474 | 0.892 |
| Gradient boosting | 703.8 | -0.0933 | 0.457 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      63.6%
  P(up) | Gradient boosting        58.0%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.90%
  80% range low                    -9.17%
  80% range high                   +14.32%
  daily volatility                 +8.97%
```

Best out-of-sample AUC **0.504**; smallest p-value against a naive baseline 0.766, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.525 | 0.551 | 0.489 | 0.25 | 1.094 | 0.973 |
| Logistic regression | 0.485 | 0.525 | 0.973 | 0.483 | 0.257 | 0.371 | 0.973 |
| Gradient boosting | 0.495 | 0.525 | 0.932 | 0.509 | 0.263 | 0.546 | 0.973 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 419.1 | 0.0 |  |  |
| Ridge regression | 422.2 | -0.0149 | 0.484 | 0.777 |
| Gradient boosting | 426.4 | -0.0355 | 0.509 | 0.959 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.9%
  P(up) | Gradient boosting        56.0%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.67%
  80% range low                    -8.54%
  80% range high                   +10.81%
  daily volatility                 +7.49%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.777, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.52 | 0.251 | 0.298 | 0.298 |
| Logistic regression | 0.493 | 0.513 | 0.837 | 0.511 | 0.257 | 0.241 | 0.298 |
| Gradient boosting | 0.509 | 0.513 | 0.585 | 0.486 | 0.27 | 0.595 | 0.298 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.1 | 0.0 |  |  |
| Ridge regression | 313.7 | -0.0099 | 0.507 | 0.613 |
| Gradient boosting | 321.3 | -0.0598 | 0.513 | 0.875 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.2%
  P(up) | Gradient boosting        44.2%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.61%
  80% range low                    -8.99%
  80% range high                   +11.24%
  daily volatility                 +7.83%
```

Best out-of-sample AUC **0.511**; smallest p-value against a naive baseline 0.585, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.473 | 0.249 | 0.797 | 0.797 |
| Logistic regression | 0.538 | 0.536 | 0.483 | 0.556 | 0.252 | 1.06 | 0.797 |
| Gradient boosting | 0.536 | 0.536 | 0.517 | 0.538 | 0.263 | 0.548 | 0.797 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 493.3 | 0.0 |  |  |
| Ridge regression | 495.0 | -0.0068 | 0.545 | 0.657 |
| Gradient boosting | 499.6 | -0.0255 | 0.518 | 0.889 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.2%
  P(up) | Gradient boosting        42.4%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +0.67%
  80% range low                    -8.08%
  80% range high                   +10.25%
  daily volatility                 +7.09%
```

Best out-of-sample AUC **0.556**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.497 | 0.251 | 0.945 | 0.946 |
| Logistic regression | 0.544 | 0.515 | 0.093 | 0.534 | 0.253 | 0.233 | 0.946 |
| Gradient boosting | 0.505 | 0.515 | 0.681 | 0.526 | 0.265 | 0.129 | 0.946 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.6 | 0.0 |  |  |
| Ridge regression | 208.1 | -0.0247 | 0.522 | 0.966 |
| Gradient boosting | 211.1 | -0.0546 | 0.527 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.8%
  P(up) | Gradient boosting        59.3%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.46%
  80% range low                    -2.93%
  80% range high                   +3.95%
  daily volatility                 +2.67%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.093, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.471 | 0.25 |  | -0.151 |
| Logistic regression | 0.533 | 0.518 | 0.261 | 0.538 | 0.25 | 0.226 | -0.151 |
| Gradient boosting | 0.522 | 0.518 | 0.449 | 0.524 | 0.261 | 0.411 | -0.151 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.9 | 0.0 |  |  |
| Ridge regression | 363.0 | -0.0007 | 0.509 | 0.521 |
| Gradient boosting | 369.8 | -0.0383 | 0.522 | 0.956 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.3%
  P(up) | Gradient boosting        51.5%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -1.01%
  80% range low                    -5.72%
  80% range high                   +3.93%
  daily volatility                 +3.80%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.479 | 0.251 | 0.215 | 0.216 |
| Logistic regression | 0.531 | 0.52 | 0.32 | 0.529 | 0.254 | 0.591 | 0.216 |
| Gradient boosting | 0.531 | 0.52 | 0.32 | 0.535 | 0.258 | 0.462 | 0.216 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 253.8 | 0.0 |  |  |
| Ridge regression | 255.3 | -0.0125 | 0.522 | 0.735 |
| Gradient boosting | 258.7 | -0.0396 | 0.524 | 0.924 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.2%
  P(up) | Gradient boosting        38.6%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +0.06%
  80% range low                    -4.65%
  80% range high                   +5.00%
  daily volatility                 +3.76%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.454 | 0.25 | 0.579 | 0.579 |
| Logistic regression | 0.511 | 0.5 | 0.32 | 0.503 | 0.254 | 0.632 | 0.579 |
| Gradient boosting | 0.535 | 0.5 | 0.057 | 0.542 | 0.261 | 0.765 | 0.579 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.8 | 0.0 |  |  |
| Ridge regression | 379.0 | -0.0281 | 0.504 | 0.968 |
| Gradient boosting | 383.0 | -0.0499 | 0.524 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      66.5%
  P(up) | Gradient boosting        76.7%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +1.48%
  80% range low                    -4.37%
  80% range high                   +7.70%
  daily volatility                 +4.64%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.057, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.47 | 0.25 | 0.554 | 0.555 |
| Logistic regression | 0.544 | 0.513 | 0.08 | 0.553 | 0.249 | 0.845 | 0.555 |
| Gradient boosting | 0.529 | 0.513 | 0.234 | 0.521 | 0.265 | 0.439 | 0.555 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.5 | 0.0 |  |  |
| Ridge regression | 216.6 | -0.0193 | 0.551 | 0.889 |
| Gradient boosting | 225.2 | -0.1014 | 0.516 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.9%
  P(up) | Gradient boosting        68.4%
  P(up) | historical base rate     51.4%
  expected return (ridge)          +0.47%
  80% range low                    -2.65%
  80% range high                   +3.68%
  daily volatility                 +2.46%
```

Best out-of-sample AUC **0.553**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.542 | 0.542 | 0.518 | 0.486 | 0.249 | 0.484 | 0.485 |
| Logistic regression | 0.547 | 0.542 | 0.416 | 0.489 | 0.254 | 0.898 | 0.485 |
| Gradient boosting | 0.527 | 0.542 | 0.767 | 0.517 | 0.261 | 0.914 | 0.485 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 257.8 | 0.0 |  |  |
| Ridge regression | 262.8 | -0.0392 | 0.535 | 0.994 |
| Gradient boosting | 263.4 | -0.0441 | 0.524 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.6%
  P(up) | Gradient boosting        49.9%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.40%
  80% range low                    -3.78%
  80% range high                   +3.09%
  daily volatility                 +2.69%
```

Best out-of-sample AUC **0.517**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 225 unseen days (2026-01-14 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.529 | 0.529 | 0.527 | 0.471 | 0.25 | 0.536 | 0.537 |
| Logistic regression | 0.498 | 0.529 | 0.842 | 0.504 | 0.258 | 0.182 | 0.537 |
| Gradient boosting | 0.529 | 0.529 | 0.527 | 0.528 | 0.27 | 0.97 | 0.537 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 348.1 | 0.0 |  |  |
| Ridge regression | 354.9 | -0.0397 | 0.538 | 0.818 |
| Gradient boosting | 362.5 | -0.0845 | 0.524 | 0.931 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.2%
  P(up) | Gradient boosting        50.9%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +1.54%
  80% range low                    -4.19%
  80% range high                   +7.61%
  daily volatility                 +4.53%
```

Best out-of-sample AUC **0.528**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 522 unseen days (2024-11-05 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.517 | 0.495 | 0.251 | 0.324 | 0.324 |
| Logistic regression | 0.471 | 0.502 | 0.926 | 0.497 | 0.26 | -0.071 | 0.324 |
| Gradient boosting | 0.479 | 0.502 | 0.863 | 0.472 | 0.274 | -0.101 | 0.324 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.4 | 0.0 |  |  |
| Ridge regression | 360.1 | -0.0443 | 0.471 | 0.983 |
| Gradient boosting | 361.9 | -0.0547 | 0.511 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.3%
  P(up) | Gradient boosting        55.9%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +1.25%
  80% range low                    -4.05%
  80% range high                   +6.84%
  daily volatility                 +4.19%
```

Best out-of-sample AUC **0.497**; smallest p-value against a naive baseline 0.863, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.495 | 0.251 | 0.411 | 0.412 |
| Logistic regression | 0.498 | 0.507 | 0.681 | 0.497 | 0.258 | 0.904 | 0.412 |
| Gradient boosting | 0.533 | 0.507 | 0.125 | 0.548 | 0.26 | 1.022 | 0.412 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.2 | 0.0 |  |  |
| Ridge regression | 389.9 | -0.0138 | 0.491 | 0.728 |
| Gradient boosting | 395.2 | -0.0418 | 0.504 | 0.964 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.2%
  P(up) | Gradient boosting        58.4%
  P(up) | historical base rate     52.8%
  expected return (ridge)          -0.12%
  80% range low                    -5.10%
  80% range high                   +5.13%
  daily volatility                 +4.00%
```

Best out-of-sample AUC **0.548**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.47 | 0.25 | 1.003 | 1.003 |
| Logistic regression | 0.504 | 0.516 | 0.739 | 0.509 | 0.255 | -0.128 | 1.003 |
| Gradient boosting | 0.504 | 0.516 | 0.739 | 0.507 | 0.268 | 0.083 | 1.003 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 426.7 | 0.0 |  |  |
| Ridge regression | 434.6 | -0.0377 | 0.502 | 0.986 |
| Gradient boosting | 443.4 | -0.08 | 0.509 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.5%
  P(up) | Gradient boosting        65.4%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.56%
  80% range low                    -9.73%
  80% range high                   +9.55%
  daily volatility                 +7.55%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.739, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.527 | 0.527 | 0.517 | 0.469 | 0.25 | 0.874 | 0.874 |
| Logistic regression | 0.538 | 0.527 | 0.32 | 0.535 | 0.25 | 0.912 | 0.874 |
| Gradient boosting | 0.52 | 0.527 | 0.65 | 0.518 | 0.261 | 0.951 | 0.874 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 275.4 | 0.0 |  |  |
| Ridge regression | 274.0 | 0.0106 | 0.525 | 0.325 |
| Gradient boosting | 283.4 | -0.0585 | 0.504 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.2%
  P(up) | Gradient boosting        54.3%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.20%
  80% range low                    -5.23%
  80% range high                   +8.06%
  daily volatility                 +5.12%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-26 to 2026-12-04).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.469 | 0.251 |  | 1.747 |
| Logistic regression | 0.475 | 0.511 | 0.96 | 0.467 | 0.265 | 0.728 | 1.747 |
| Gradient boosting | 0.489 | 0.511 | 0.857 | 0.481 | 0.268 | 0.982 | 1.747 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.4 | 0.0 |  |  |
| Ridge regression | 687.3 | -0.0513 | 0.462 | 0.996 |
| Gradient boosting | 683.4 | -0.0393 | 0.493 | 0.985 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.1%
  P(up) | Gradient boosting        48.9%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +1.51%
  80% range low                    -9.92%
  80% range high                   +14.38%
  daily volatility                 +9.32%
```

Best out-of-sample AUC **0.481**; smallest p-value against a naive baseline 0.857, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.99 | True | 1428.54 | +35.2% | +24.6% | +29.3% | -1.0% | 28.1 | 1402.79 | 1446.39 | 1320.67 | -5.9% | 7 | 9820.0 | 575.0 |  |
| V | 2 | +0.99 | True | 433.56 | +30.0% | +36.1% | +22.1% | -0.5% | 25.3 | 422.02 | 434.43 | 404.96 | -4.0% | 23 | 9706.0 | 392.0 |  |
| KO | 3 | +0.95 | True | 96.34 | +38.5% | +23.3% | +17.8% | -2.6% | 27.3 | 92.9 | 99.13 | 89.56 | -3.6% | 107 | 9941.0 | 357.0 |  |
| XOM | 4 | +0.84 | True | 162.15 | +43.9% | +8.2% | +26.2% | -12.9% | 13.0 | 158.59 | 169.86 | 151.48 | -4.5% | 63 | 9991.0 | 448.0 |  |
| JNJ | 5 | +0.73 | True | 267.91 | +36.7% | +16.5% | +24.7% | -5.8% | 23.2 | 266.54 | 284.9 | 254.14 | -4.7% | 37 | 9862.0 | 459.0 |  |
| AAPL | 6 | +0.68 | True | 349.46 | +22.9% | +16.1% | +21.2% | -2.5% | 33.0 | 344.69 | 359.26 | 329.76 | -4.3% | 29 | 9996.0 | 433.0 |  |
| PG | 7 | +0.62 | True | 176.77 | +18.3% | +23.5% | +20.7% | +0.0% | 23.8 | 171.5 | 177.12 | 165.94 | -3.2% | 58 | 9947.0 | 322.0 |  |
| MSFT | 8 | +0.57 | True | 458.57 | +12.2% | +11.8% | +28.7% | -17.3% | 18.9 | 443.32 | 545.22 | 412.81 | -6.9% | 22 | 9753.0 | 671.0 |  |
| LIN | 9 | +0.53 | True | 522.16 | +30.4% | +4.7% | +16.6% | -3.9% | 26.7 | 520.07 | 532.04 | 501.3 | -3.6% | 19 | 9881.0 | 357.0 |  |
| COST | 10 | +0.44 | True | 1096.73 | +19.6% | +16.0% | +18.8% | -0.8% | 43.8 | 1076.22 | 1107.25 | 1038.57 | -3.5% | 9 | 9686.0 | 339.0 |  |
| AMT | 11 | +0.28 | True | 188.84 | +12.9% | +1.9% | +30.9% | -3.1% | 27.1 | 185.74 | 192.02 | 176.59 | -4.9% | 53 | 9844.0 | 485.0 |  |
| AMZN | 12 | +0.23 | True | 255.26 | +13.6% | +4.1% | +35.2% | -10.1% | 23.4 | 246.03 | 271.41 | 227.58 | -7.5% | 40 | 9841.0 | 738.0 |  |
| NEE | 13 | +0.21 | True | 87.03 | +8.1% | +5.1% | +20.7% | -9.1% | 19.9 | 85.11 | 87.64 | 82.18 | -3.4% | 117 | 9958.0 | 343.0 |  |
| GE | 14 | +0.02 | True | 332.61 | +8.4% | +3.6% | +32.5% | -12.6% | 35.8 | 329.16 | 343.44 | 310.52 | -5.7% | 30 | 9875.0 | 559.0 |  |
| IBM | 15 | -0.33 | True | 268.08 | -18.1% | -3.2% | +35.2% | -17.4% | 20.2 | 244.87 | 275.22 | 227.29 | -7.2% | 40 | 9795.0 | 703.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 105 trading days of history, needs 252); SPCX (only 123 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.1 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 1.1 | 5.4 | 6.3 | 4.7 | 1.3 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.4 | 4.3 | 2.0 | 4.2 | 4.8 | 4.9 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.4 | 3.9 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.8 | 5.3 | 7.1 | 4.7 | 3.2 |
| TSLA | 4.5 | 3.8 | 2.4 | 0.0 | 4.7 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 4.9 | 2.1 | 4.3 | 4.8 | 5.6 |
| IBM | 4.5 | 3.8 | 5.1 | 2.4 | 1.0 | 1.6 | 4.8 | 2.7 |
| GEV | 4.5 | 3.3 | 2.2 | 0.9 | 5.9 | 6.4 | 4.7 | 1.0 |
| CEG | 4.5 | 3.7 | 2.6 | 1.0 | 4.3 | 5.4 | 4.7 | 1.1 |
| VST | 4.5 | 3.5 | 2.4 | 0.5 | 5.1 | 5.9 | 4.7 | 0.5 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.8 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.5 | 6.7 | 8.2 | 1.2 | 3.6 | 4.9 | 9.3 |
| XOM | 4.5 | 6.5 | 0.0 | 18.2 | -0.7 | -1.3 | -0.0 | 20.5 |
| UNH | 4.5 | 5.0 | 7.1 | 3.4 | 0.3 | 1.2 | 4.8 | 3.8 |
| COST | 4.5 | 8.3 | 22.4 | 17.9 | -0.8 | -1.4 | 5.2 | 20.2 |
| TLT | 4.5 | 12.8 | 19.4 | 30.0 | 0.1 | 1.3 | 5.4 | 20.9 |
| GLD | 4.5 | 6.0 | 5.1 | 4.0 | 1.8 | 4.1 | 4.8 | 4.5 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.3% | 1.73 | 12.64 | 12.8% | BE |
| Inverse volatility | 19.8% | 2.08 | 16.51 | 7.6% | TSM |
| Risk parity | 14.4% | 2.42 | 20.96 | 5.4% | TLT |
| Minimum variance | 9.0% | 2.90 | 6.82 | 20.9% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.71: they tend to fall together
- ETN and GEV have correlation 0.75: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-07):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +53.0% | +30.0% | 1.57 | -24.5% |
| Inverse volatility | +37.1% | +21.4% | 1.58 | -16.3% |
| Risk parity | +29.4% | +16.4% | 1.65 | -11.4% |
| Minimum variance | +12.7% | +10.1% | 1.23 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,096 stock-days (18 watchlist stocks, 2021-12-09 to 2026-12-07), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2939 | -1.7% | +0.06% | 52% |
| within 1% | 10956 | +0.0% | +0.01% | 50% |
| up 1-3% | 3399 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-07 to 2026-12-04 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.7% a year (worst drawdown -38.8%) against +45.0% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.01 (95% block-bootstrap CI [-0.20, +0.21]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +45.0% | 34.7% | 1.25 | -40.9% |
| Board on the pre-market price | +44.7% | 34.0% | 1.26 | -38.8% |
| Equal-weight watchlist | +42.8% | 35.8% | 1.18 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
