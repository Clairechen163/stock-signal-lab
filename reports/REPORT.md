# stocklab report
Generated 2026-12-01 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-11-30 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | WATCH | 258.74 | +1.8% | +6.1% | 3/18 | 3/15 | 258.62 | 271.41 | 238.16 | +5% vs 200-day average; MACD bearish, distribution days, volatility spike |
| TSLA | WATCH | 413.73 | +3.4% | +2.6% | 4/18 | 4/15 | 382.68 | 414.56 | 343.69 | +9% vs 200-day average; death cross, distribution days, volatility spike |
| IBM | WATCH | 245.24 | -1.1% | -4.4% | 9/18 | 3/15 | 241.26 | 253.08 | 226.91 | +2% vs 200-day average; death cross, 20%+ off high |
| SPCX | AVOID* | 137.92 | +3.2% | -4.1% | 6/18 | 3/10 |  |  |  | -5% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 118 days of history) |
| AMD | REDUCE | 427.78 | +0.8% | -24.5% | 1/18 | 8/15 |  |  |  | -2% vs 200-day average; below 50-day, below 200-day, MACD bearish, 20%+ off high, volatility spike, below chandelier stop |
| DELL | REDUCE | 328.40 | +3.6% | -30.9% | 2/18 | 8/15 |  |  |  | -7% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| MRVL | REDUCE | 144.93 | +3.1% | -33.6% | 7/18 | 8/15 |  |  |  | -24% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| GEV | REDUCE | 776.26 | +5.6% | -12.6% | 10/18 | 7/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 291.78 | +7.1% | +3.4% | 11/18 | 7/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 192.42 | +18.0% | -13.4% | 13/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 126.87 | +3.4% | -10.0% | 14/18 | 8/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 219.25 | +6.0% | -24.5% | 15/18 | 8/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| SKHY | REDUCE* | 127.46 | +6.7% | -21.4% | 17/18 | 5/10 |  |  |  | -16% vs 50-day average; below 50-day, distribution days, 20%+ off high, below chandelier stop (provisional: 100 days of history) |
| TSM | SELL | 365.37 | +3.4% | -15.4% | 5/18 | 9/15 |  |  |  | -9% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | SELL | 330.46 | +1.4% | -15.8% | 8/18 | 10/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| CEG | SELL | 239.70 | +0.7% | -9.3% | 12/18 | 10/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 152.55 | +1.4% | -28.6% | 16/18 | 10/15 |  |  |  | -25% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 147.97 | -1.2% | -16.3% | 18/18 | 12/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, high-volume breakdown, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-02-25 to 2026-11-30): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +48.0% | 33.5% | 1.34 | -38.6% | 99% | 6.6 |
| Equal-weight watchlist | +43.0% | 35.0% | 1.20 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.1% | 17.5% | 0.79 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.14, 95% block-bootstrap CI [-0.36, +0.56].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 239 | 53 | +1.3% | 58% | 0.19 |
| HOLD | 120 | 40 | -1.9% | 42% | 0.15 |
| WATCH | 185 | 48 | +1.0% | 52% | 0.65 |
| AVOID | 48 | 23 | -3.0% | 30% | 0.03 |
| REDUCE | 156 | 48 | -0.1% | 38% | 0.96 |
| SELL | 92 | 36 | +0.2% | 53% | 0.94 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 8/15, close 219.25 on 2026-11-30)
  RSI 47 | -54.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 278.29  (price is below, -21.2%)
    200-day SMA                259.93  (price is below, -15.6%)
    Chandelier stop            219.91  (price is below, -0.3%)
```

```
AMD  REDUCE  (score 8/15, close 427.78 on 2026-11-30)
  RSI 41 | -34.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 543.30  (price is below, -21.3%)
    Chandelier stop            465.31  (price is below, -8.1%)
    200-day SMA                435.12  (price is below, -1.7%)
```

```
NVDA  EXIT  (score 10/15, close 152.55 on 2026-11-30)
  RSI 39 | -36.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                202.26  (price is below, -24.6%)
    50-day SMA                 200.88  (price is below, -24.1%)
    Chandelier stop            177.99  (price is below, -14.3%)
```

```
MRVL  REDUCE  (score 8/15, close 144.93 on 2026-11-30)
  RSI 41 | -54.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 211.01  (price is below, -31.3%)
    200-day SMA                189.97  (price is below, -23.7%)
    Chandelier stop            178.80  (price is below, -18.9%)
```

```
GOOG  REDUCE  (score 7/15, close 291.78 on 2026-11-30)
  RSI 51 | -26.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                333.61  (price is below, -12.5%)
    50-day SMA                 312.81  (price is below, -6.7%)
    Chandelier stop            265.84  (price is above, +9.8%)
```

```
FSLR  EXIT  (score 12/15, close 147.97 on 2026-11-30)
  RSI 36 | -53.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [volume] Down day closing below the 50-day average on 1.5x+ average volume (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                209.22  (price is below, -29.3%)
    Chandelier stop            186.52  (price is below, -20.7%)
    50-day SMA                 173.79  (price is below, -14.9%)
```

```
SKHY  REDUCE  (score 5/10, close 127.46 on 2026-11-30)
  RSI 48 | -35.8% from high since listing
  Only 100 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 150.98  (price is below, -15.6%)
    Chandelier stop            131.17  (price is below, -2.8%)
```

```
ETN  EXIT  (score 10/15, close 330.46 on 2026-11-30)
  RSI 43 | -27.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                393.57  (price is below, -16.0%)
    50-day SMA                 384.11  (price is below, -14.0%)
    Chandelier stop            345.23  (price is below, -4.3%)
```

```
TSLA  WATCH  (score 4/15, close 413.73 on 2026-11-30)
  RSI 60 | -15.5% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                380.99  (price is above, +8.6%)
    50-day SMA                 378.83  (price is above, +9.2%)
    Chandelier stop            358.52  (price is above, +15.4%)
```

```
SPCX  WATCH  (score 3/10, close 137.92 on 2026-11-30)
  RSI 50 | -34.8% from high since listing
  Only 118 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 145.87  (price is below, -5.5%)
    Chandelier stop            120.87  (price is above, +14.1%)
```

```
AMZN  WATCH  (score 3/15, close 258.74 on 2026-11-30)
  RSI 52 | -8.9% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 255.27  (price is above, +1.4%)
    200-day SMA                246.33  (price is above, +5.0%)
    Chandelier stop            244.64  (price is above, +5.8%)
```

```
IBM  WATCH  (score 3/15, close 245.24 on 2026-11-30)
  RSI 55 | -24.5% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                240.77  (price is above, +1.9%)
    Chandelier stop            236.56  (price is above, +3.7%)
    50-day SMA                 236.24  (price is above, +3.8%)
```

```
GEV  REDUCE  (score 7/15, close 776.26 on 2026-11-30)
  RSI 47 | -33.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                949.62  (price is below, -18.3%)
    50-day SMA                 876.53  (price is below, -11.4%)
    Chandelier stop            772.85  (price is above, +0.4%)
```

```
CEG  EXIT  (score 10/15, close 239.70 on 2026-11-30)
  RSI 41 | -36.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                276.71  (price is below, -13.4%)
    50-day SMA                 264.05  (price is below, -9.2%)
    Chandelier stop            246.60  (price is below, -2.8%)
```

```
VST  REDUCE  (score 8/15, close 126.87 on 2026-11-30)
  RSI 47 | -29.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                150.11  (price is below, -15.5%)
    50-day SMA                 138.89  (price is below, -8.7%)
    Chandelier stop            123.82  (price is above, +2.5%)
```

```
DELL  REDUCE  (score 8/15, close 328.40 on 2026-11-30)
  RSI 43 | -44.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 446.28  (price is below, -26.4%)
    Chandelier stop            386.73  (price is below, -15.1%)
    200-day SMA                352.28  (price is below, -6.8%)
```

```
TSM  EXIT  (score 9/15, close 365.37 on 2026-11-30)
  RSI 46 | -24.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 415.34  (price is below, -12.0%)
    200-day SMA                402.14  (price is below, -9.1%)
    Chandelier stop            370.73  (price is below, -1.4%)
```

```
BE  REDUCE  (score 7/15, close 192.42 on 2026-11-30)
  RSI 51 | -44.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                224.35  (price is below, -14.2%)
    50-day SMA                 224.02  (price is below, -14.1%)
    Chandelier stop            164.90  (price is above, +16.7%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1084 | +0.15% | +0.67% | -0.52% | 0.003 | 0.058 | 40% | 36% | useful |
| below_sma50 | 21d | 1063 | +2.06% | +3.07% | -1.00% | 0.007 | 0.058 | 40% | 36% | useful |
| below_sma50 | 63d | 1006 | +8.47% | +10.07% | -1.60% | 0.019 | 0.104 | 40% | 36% | weak (not significant) |
| below_sma200 | 5d | 528 | +0.21% | +0.61% | -0.40% | 0.062 | 0.256 | 38% | 36% | weak (not significant) |
| below_sma200 | 21d | 507 | +1.04% | +2.78% | -1.74% | 0.000 | 0.016 | 38% | 36% | useful |
| below_sma200 | 63d | 476 | +9.35% | +8.94% | +0.41% | 0.655 | 1.000 | 38% | 36% | no edge |
| death_cross | 5d | 155 | -0.57% | +0.63% | -1.20% | 0.007 | 0.058 | 40% | 36% | useful |
| death_cross | 21d | 152 | +1.02% | +2.90% | -1.88% | 0.034 | 0.160 | 40% | 36% | weak (not significant) |
| death_cross | 63d | 141 | +13.86% | +9.58% | +4.28% | 0.972 | 1.000 | 40% | 36% | no edge |
| rsi_divergence | 5d | 503 | +0.43% | +0.77% | -0.33% | 0.113 | 0.414 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 496 | +3.17% | +3.48% | -0.31% | 0.298 | 0.744 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 487 | +10.94% | +11.52% | -0.57% | 0.316 | 0.744 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.74% | +1.09% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 642 | +3.67% | +3.35% | +0.32% | 0.731 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.39% | +11.39% | -1.00% | 0.165 | 0.525 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1648 | +0.75% | +0.70% | +0.05% | 0.620 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 21d | 1606 | +3.26% | +3.20% | +0.06% | 0.558 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 63d | 1546 | +11.00% | +10.63% | +0.37% | 0.725 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 5d | 1073 | +0.96% | +0.70% | +0.26% | 0.912 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 21d | 1061 | +2.84% | +3.23% | -0.39% | 0.175 | 0.525 | 35% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1015 | +10.28% | +10.70% | -0.43% | 0.292 | 0.744 | 35% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 781 | +1.18% | +0.68% | +0.50% | 0.990 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 729 | +3.75% | +3.02% | +0.73% | 0.931 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 691 | +12.80% | +10.04% | +2.76% | 0.997 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.12% | +0.80% | +0.32% | 0.807 | 1.000 | 51% | 36% | no edge |
| drawdown_20 | 21d | 401 | +2.11% | +3.74% | -1.63% | 0.018 | 0.104 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 376 | +13.53% | +12.64% | +0.89% | 0.713 | 1.000 | 51% | 36% | no edge |
| volatility_spike | 5d | 354 | +0.98% | +0.74% | +0.24% | 0.761 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 332 | +3.14% | +3.32% | -0.18% | 0.424 | 0.823 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 328 | +10.73% | +11.26% | -0.53% | 0.372 | 0.819 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1378 | +0.66% | +0.69% | -0.04% | 0.419 | 0.823 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1345 | +3.33% | +3.21% | +0.12% | 0.636 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1285 | +11.74% | +10.68% | +1.07% | 0.920 | 1.000 | 37% | 36% | no edge |

**4 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 100 trading days of history, needs 452); SPCX (only 118 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +52.6% | +24.9% | -63.2% | +99.1% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -66.5% | -43.8% | -74.0% | +90.2% | -0.19 | 2 | 76% | -0.91 | [-1.78, -0.19] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +69.1% | 0.40 | 10 | 50% | -0.32 | [-1.38, +0.66] | 0.53 |
| MACD > signal | +40.7% | +19.7% | -70.4% | +67.9% | 0.60 | 23 | 50% | -0.12 | [-1.25, +1.07] | 0.85 |
| RSI 30/70 | +12.4% | +6.4% | -50.3% | +44.6% | 0.36 | 1 | 18% | -0.36 | [-2.02, +1.25] | 0.66 |
| Trailing stop 20% | -11.8% | -6.4% | -69.1% | +71.0% | 0.26 | 10 | 54% | -0.46 | [-1.51, +0.50] | 0.38 |
| Volume breakout | +91.8% | +41.0% | -55.7% | +62.4% | 0.86 | 4 | 40% | +0.14 | [-1.00, +1.21] | 0.79 |

### AMD (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +456.9% | +50.7% | -63.0% | +59.2% | 0.99 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +301.0% | +39.3% | -39.1% | +50.1% | 0.91 | 1 | 66% | -0.08 | [-0.59, +0.43] | 0.78 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.28 | [-0.84, +0.29] | 0.35 |
| MACD > signal | +242.9% | +34.2% | -42.4% | +42.6% | 0.90 | 40 | 51% | -0.09 | [-0.62, +0.42] | 0.74 |
| RSI 30/70 | +24.0% | +5.3% | -54.7% | +34.1% | 0.32 | 3 | 34% | -0.67 | [-1.69, +0.18] | 0.17 |
| Trailing stop 20% | +103.1% | +18.4% | -58.9% | +50.9% | 0.59 | 12 | 72% | -0.40 | [-0.92, +0.06] | 0.10 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.18 | [-0.85, +0.52] | 0.57 |

### NVDA (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1043.5% | +79.0% | -47.5% | +51.7% | 1.38 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +489.2% | +52.8% | -47.5% | +46.6% | 1.14 | 1 | 85% | -0.24 | [-0.69, +0.16] | 0.25 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.27 | [-0.91, +0.33] | 0.41 |
| MACD > signal | +152.9% | +24.8% | -46.7% | +34.4% | 0.81 | 40 | 51% | -0.56 | [-1.33, +0.17] | 0.15 |
| RSI 30/70 | +47.8% | +9.8% | -33.1% | +24.9% | 0.49 | 2 | 7% | -0.89 | [-1.83, +0.06] | 0.06 |
| Trailing stop 20% | +775.5% | +67.9% | -36.6% | +45.1% | 1.37 | 7 | 90% | -0.00 | [-0.42, +0.35] | 0.97 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.22 | [-1.08, +0.62] | 0.62 |

### MRVL (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +218.6% | +31.9% | -61.3% | +68.4% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +41.1% | +8.6% | -65.2% | +59.0% | 0.43 | 2 | 69% | -0.31 | [-0.75, +0.10] | 0.16 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.26 | [-0.88, +0.34] | 0.41 |
| MACD > signal | +109.4% | +19.3% | -62.5% | +50.2% | 0.60 | 43 | 51% | -0.15 | [-0.94, +0.53] | 0.69 |
| RSI 30/70 | +50.9% | +10.3% | -32.1% | +31.9% | 0.47 | 2 | 20% | -0.27 | [-1.14, +0.64] | 0.55 |
| Trailing stop 20% | +80.2% | +15.1% | -53.3% | +56.9% | 0.53 | 15 | 76% | -0.22 | [-0.70, +0.30] | 0.39 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.22 | [-1.16, +0.59] | 0.62 |

### GOOG (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +183.5% | +28.3% | -33.8% | +31.9% | 0.94 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.04 | [-0.43, +0.51] | 0.87 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.19 | [-0.81, +0.48] | 0.56 |
| MACD > signal | +37.0% | +7.8% | -25.4% | +22.1% | 0.45 | 43 | 50% | -0.49 | [-1.12, +0.16] | 0.14 |
| RSI 30/70 | +33.1% | +7.1% | -20.4% | +19.0% | 0.46 | 4 | 26% | -0.48 | [-1.25, +0.36] | 0.24 |
| Trailing stop 20% | +58.0% | +11.5% | -40.4% | +29.6% | 0.52 | 6 | 91% | -0.42 | [-0.86, -0.06] | 0.04 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.04 | [-0.71, +0.84] | 0.91 |

### FSLR (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +7.9% | +1.8% | -60.0% | +55.4% | 0.31 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +2.6% | +0.6% | -51.1% | +41.6% | 0.22 | 4 | 58% | -0.09 | [-0.71, +0.44] | 0.77 |
| Close > 50-day SMA | +21.3% | +4.7% | -46.8% | +40.2% | 0.31 | 29 | 49% | +0.01 | [-0.53, +0.56] | 0.98 |
| MACD > signal | -60.5% | -19.9% | -74.1% | +40.8% | -0.34 | 48 | 49% | -0.65 | [-1.30, -0.03] | 0.05 |
| RSI 30/70 | +26.6% | +5.8% | -42.8% | +30.9% | 0.33 | 2 | 28% | +0.02 | [-0.89, +0.77] | 0.96 |
| Trailing stop 20% | -8.1% | -2.0% | -57.9% | +45.3% | 0.18 | 12 | 68% | -0.13 | [-0.64, +0.36] | 0.62 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.30 | [-1.14, +0.49] | 0.47 |

### ETN (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +150.0% | +24.5% | -34.5% | +34.4% | 0.81 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.35 | [-0.76, +0.02] | 0.07 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.37 | [-1.03, +0.28] | 0.25 |
| MACD > signal | +36.8% | +7.8% | -25.8% | +22.4% | 0.45 | 48 | 50% | -0.36 | [-1.08, +0.34] | 0.31 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.45 | [-1.38, +0.61] | 0.38 |
| Trailing stop 20% | +180.1% | +27.9% | -23.6% | +30.7% | 0.96 | 2 | 93% | +0.15 | [-0.10, +0.45] | 0.29 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.46 | [-1.33, +0.46] | 0.29 |

### TSLA (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +33.8% | +7.2% | -65.0% | +58.6% | 0.41 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -26.4% | -7.1% | -56.8% | +40.1% | 0.01 | 4 | 47% | -0.40 | [-1.23, +0.47] | 0.35 |
| Close > 50-day SMA | +40.8% | +8.5% | -41.1% | +38.7% | 0.40 | 43 | 52% | -0.01 | [-0.73, +0.79] | 1.00 |
| MACD > signal | +369.3% | +44.7% | -39.8% | +40.8% | 1.11 | 42 | 50% | +0.70 | [-0.03, +1.40] | 0.06 |
| RSI 30/70 | +60.7% | +12.0% | -52.7% | +41.0% | 0.48 | 4 | 44% | +0.07 | [-0.67, +0.81] | 0.88 |
| Trailing stop 20% | +36.4% | +7.7% | -47.9% | +45.5% | 0.39 | 11 | 71% | -0.02 | [-0.63, +0.60] | 0.95 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.03 | [-0.86, +1.03] | 0.95 |

### AMZN (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +107.5% | +19.0% | -34.4% | +34.2% | 0.68 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +33.0% | +7.1% | -41.4% | +28.2% | 0.38 | 2 | 75% | -0.30 | [-0.92, +0.31] | 0.30 |
| Close > 50-day SMA | +23.9% | +5.2% | -43.9% | +23.3% | 0.34 | 35 | 63% | -0.34 | [-1.02, +0.33] | 0.33 |
| MACD > signal | -4.7% | -1.2% | -28.7% | +23.1% | 0.07 | 51 | 50% | -0.61 | [-1.29, +0.06] | 0.08 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.16 | [-0.59, +0.91] | 0.68 |
| Trailing stop 20% | +72.3% | +13.9% | -29.7% | +30.5% | 0.58 | 3 | 88% | -0.10 | [-0.43, +0.22] | 0.53 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.56 | [-1.43, +0.33] | 0.22 |

### IBM (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +122.6% | +21.1% | -37.5% | +31.7% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +64.7% | +12.7% | -28.7% | +22.7% | 0.64 | 3 | 71% | -0.13 | [-0.82, +0.57] | 0.71 |
| Close > 50-day SMA | +44.6% | +9.2% | -43.2% | +25.3% | 0.48 | 28 | 60% | -0.29 | [-0.77, +0.32] | 0.28 |
| MACD > signal | +112.3% | +19.7% | -43.1% | +23.9% | 0.88 | 30 | 50% | +0.11 | [-0.46, +0.86] | 0.77 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.71 | [-0.26, +1.60] | 0.14 |
| Trailing stop 20% | +69.0% | +13.4% | -45.9% | +30.5% | 0.57 | 3 | 92% | -0.20 | [-0.45, +0.01] | 0.10 |
| Volume breakout | +54.7% | +11.0% | -30.2% | +17.2% | 0.69 | 11 | 40% | -0.08 | [-0.97, +0.83] | 0.86 |

### GEV (2025-01-13 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +103.8% | +46.1% | -40.4% | +56.5% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.9% | -38.3% | +54.1% | 1.11 | 1 | 95% | +0.15 | [-0.08, +0.48] | 0.27 |
| Close > 50-day SMA | +79.1% | +36.4% | -32.7% | +43.3% | 0.94 | 15 | 62% | -0.02 | [-0.65, +0.61] | 0.94 |
| MACD > signal | +60.6% | +28.7% | -31.0% | +41.5% | 0.82 | 17 | 47% | -0.14 | [-0.90, +0.71] | 0.74 |
| RSI 30/70 | +20.9% | +10.6% | -40.4% | +36.2% | 0.46 | 1 | 33% | -0.50 | [-1.55, +0.62] | 0.41 |
| Trailing stop 20% | +44.2% | +21.5% | -45.9% | +49.4% | 0.64 | 5 | 85% | -0.31 | [-0.86, +0.20] | 0.23 |
| Volume breakout | +24.5% | +12.4% | -24.6% | +33.1% | 0.52 | 3 | 35% | -0.43 | [-1.64, +0.78] | 0.51 |

### CEG (2022-11-02 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.0% | +26.8% | -50.7% | +49.4% | 0.73 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.2% | -50.7% | +43.2% | 0.60 | 3 | 71% | -0.13 | [-0.59, +0.27] | 0.55 |
| Close > 50-day SMA | +128.2% | +22.6% | -43.6% | +37.2% | 0.73 | 49 | 57% | +0.00 | [-0.49, +0.56] | 0.99 |
| MACD > signal | +18.2% | +4.2% | -48.1% | +37.1% | 0.29 | 42 | 49% | -0.43 | [-1.04, +0.19] | 0.17 |
| RSI 30/70 | +77.6% | +15.2% | -28.7% | +32.6% | 0.59 | 3 | 38% | -0.13 | [-0.89, +0.65] | 0.73 |
| Trailing stop 20% | +70.3% | +14.0% | -56.7% | +43.9% | 0.52 | 9 | 84% | -0.21 | [-0.63, +0.21] | 0.34 |
| Volume breakout | +86.0% | +16.5% | -30.0% | +30.5% | 0.65 | 9 | 39% | -0.07 | [-0.78, +0.66] | 0.83 |

### VST (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +427.2% | +48.7% | -48.8% | +52.4% | 1.02 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +407.0% | +47.4% | -48.8% | +44.0% | 1.11 | 3 | 67% | +0.08 | [-0.26, +0.49] | 0.67 |
| Close > 50-day SMA | +45.6% | +9.4% | -67.2% | +37.9% | 0.43 | 45 | 62% | -0.59 | [-1.21, +0.02] | 0.07 |
| MACD > signal | +60.2% | +11.9% | -49.0% | +37.2% | 0.49 | 48 | 51% | -0.53 | [-1.17, +0.13] | 0.11 |
| RSI 30/70 | +185.6% | +28.5% | -27.3% | +27.4% | 1.05 | 3 | 21% | +0.03 | [-0.86, +0.79] | 0.97 |
| Trailing stop 20% | +206.0% | +30.6% | -56.3% | +44.6% | 0.83 | 9 | 87% | -0.20 | [-0.65, +0.26] | 0.42 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.15 | [-0.62, +1.13] | 0.73 |

### DELL (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +842.7% | +70.9% | -59.6% | +59.7% | 1.19 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +397.7% | +46.7% | -52.7% | +52.7% | 0.98 | 3 | 70% | -0.21 | [-0.68, +0.20] | 0.37 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.34 | [-0.17, +0.87] | 0.22 |
| MACD > signal | +150.0% | +24.5% | -57.7% | +43.1% | 0.71 | 45 | 52% | -0.48 | [-1.16, +0.20] | 0.18 |
| RSI 30/70 | +166.2% | +26.3% | -25.6% | +29.9% | 0.93 | 4 | 28% | -0.26 | [-1.15, +0.62] | 0.57 |
| Trailing stop 20% | +974.1% | +76.3% | -55.9% | +51.4% | 1.35 | 7 | 81% | +0.16 | [-0.26, +0.59] | 0.46 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.12 | [-0.84, +0.55] | 0.72 |

### TSM (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +395.8% | +46.6% | -36.8% | +40.4% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +150.8% | +24.6% | -36.8% | +37.2% | 0.78 | 2 | 82% | -0.37 | [-0.88, +0.08] | 0.13 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.18 | [-0.73, +0.42] | 0.54 |
| MACD > signal | +118.0% | +20.5% | -32.1% | +28.6% | 0.79 | 45 | 49% | -0.35 | [-0.97, +0.22] | 0.26 |
| RSI 30/70 | +33.8% | +7.2% | -23.0% | +19.4% | 0.45 | 3 | 14% | -0.69 | [-1.63, +0.17] | 0.12 |
| Trailing stop 20% | +216.3% | +31.7% | -30.6% | +36.8% | 0.93 | 6 | 91% | -0.22 | [-0.63, +0.16] | 0.26 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.50 | [-1.34, +0.27] | 0.20 |

### BE (2022-09-16 to 2026-11-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +659.3% | +62.3% | -66.5% | +91.3% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +251.8% | +35.0% | -70.4% | +76.4% | 0.77 | 4 | 63% | -0.20 | [-0.79, +0.35] | 0.49 |
| Close > 50-day SMA | +361.2% | +44.1% | -50.6% | +69.5% | 0.85 | 31 | 51% | -0.12 | [-0.67, +0.40] | 0.69 |
| MACD > signal | +182.3% | +28.1% | -60.0% | +65.9% | 0.68 | 42 | 51% | -0.28 | [-0.97, +0.30] | 0.41 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.28 | [-1.15, +0.59] | 0.53 |
| Trailing stop 20% | +139.7% | +23.2% | -66.9% | +73.7% | 0.63 | 19 | 60% | -0.34 | [-0.87, +0.14] | 0.18 |
| Volume breakout | +275.5% | +37.2% | -58.1% | +61.0% | 0.80 | 11 | 30% | -0.17 | [-0.96, +0.55] | 0.64 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 100 trading days of history, needs 452); SPCX (only 118 trading days of history, needs 452).

### ALAB

Walk-forward test on 225 unseen days (2026-01-07 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.527 | 0.46 | 0.25 | 0.824 | 0.825 |
| Logistic regression | 0.498 | 0.52 | 0.769 | 0.506 | 0.256 | 0.455 | 0.825 |
| Gradient boosting | 0.484 | 0.52 | 0.872 | 0.47 | 0.28 | 0.61 | 0.825 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 673.1 | 0.0 |  |  |
| Ridge regression | 685.3 | -0.0365 | 0.48 | 0.864 |
| Gradient boosting | 703.1 | -0.0909 | 0.458 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.5%
  P(up) | Gradient boosting        54.4%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.11%
  80% range low                    -12.28%
  80% range high                   +14.25%
  daily volatility                 +10.31%
```

Best out-of-sample AUC **0.506**; smallest p-value against a naive baseline 0.769, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.529 | 0.618 | 0.495 | 0.25 | 1.069 | 1.02 |
| Logistic regression | 0.493 | 0.529 | 0.96 | 0.49 | 0.257 | 0.488 | 1.02 |
| Gradient boosting | 0.475 | 0.529 | 0.995 | 0.498 | 0.265 | 0.455 | 1.02 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 414.9 | 0.0 |  |  |
| Ridge regression | 418.5 | -0.0174 | 0.491 | 0.826 |
| Gradient boosting | 423.3 | -0.0409 | 0.487 | 0.969 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.4%
  P(up) | Gradient boosting        52.3%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.36%
  80% range low                    -9.98%
  80% range high                   +11.90%
  daily volatility                 +8.49%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.826, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.507 | 0.251 | 0.482 | 0.482 |
| Logistic regression | 0.504 | 0.518 | 0.766 | 0.502 | 0.256 | 0.357 | 0.482 |
| Gradient boosting | 0.487 | 0.518 | 0.932 | 0.466 | 0.271 | 0.529 | 0.482 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 309.4 | 0.0 |  |  |
| Ridge regression | 310.2 | -0.0056 | 0.507 | 0.568 |
| Gradient boosting | 314.9 | -0.0363 | 0.518 | 0.78 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.9%
  P(up) | Gradient boosting        83.3%
  P(up) | historical base rate     53.5%
  expected return (ridge)          +0.36%
  80% range low                    -9.25%
  80% range high                   +11.00%
  daily volatility                 +7.86%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.568, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.533 | 0.533 | 0.517 | 0.479 | 0.249 | 0.778 | 0.779 |
| Logistic regression | 0.545 | 0.533 | 0.29 | 0.554 | 0.251 | 1.143 | 0.779 |
| Gradient boosting | 0.544 | 0.533 | 0.319 | 0.555 | 0.258 | 0.58 | 0.779 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 491.7 | 0.0 |  |  |
| Ridge regression | 494.3 | -0.0104 | 0.542 | 0.728 |
| Gradient boosting | 499.4 | -0.0313 | 0.504 | 0.944 |

Forecast for the next session:

```
  P(up) | Logistic regression      31.8%
  P(up) | Gradient boosting        40.4%
  P(up) | historical base rate     52.5%
  expected return (ridge)          -1.10%
  80% range low                    -11.48%
  80% range high                   +10.50%
  daily volatility                 +8.65%
```

Best out-of-sample AUC **0.555**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.501 | 0.25 | 0.989 | 0.99 |
| Logistic regression | 0.531 | 0.516 | 0.261 | 0.532 | 0.253 | 0.066 | 0.99 |
| Gradient boosting | 0.535 | 0.516 | 0.209 | 0.535 | 0.262 | 0.576 | 0.99 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.0 | 0.0 |  |  |
| Ridge regression | 207.2 | -0.022 | 0.515 | 0.959 |
| Gradient boosting | 212.0 | -0.0702 | 0.5 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.4%
  P(up) | Gradient boosting        58.8%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.46%
  80% range low                    -2.92%
  80% range high                   +3.96%
  daily volatility                 +2.67%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.461 | 0.25 |  | -0.098 |
| Logistic regression | 0.525 | 0.518 | 0.383 | 0.537 | 0.25 | -0.048 | -0.098 |
| Gradient boosting | 0.511 | 0.518 | 0.65 | 0.515 | 0.264 | -0.05 | -0.098 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.1 | 0.0 |  |  |
| Ridge regression | 363.6 | -0.0028 | 0.498 | 0.585 |
| Gradient boosting | 374.0 | -0.0608 | 0.505 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.2%
  P(up) | Gradient boosting        36.7%
  P(up) | historical base rate     48.9%
  expected return (ridge)          +0.88%
  80% range low                    -4.14%
  80% range high                   +6.16%
  daily volatility                 +3.98%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.473 | 0.251 | 0.236 | 0.236 |
| Logistic regression | 0.529 | 0.52 | 0.351 | 0.53 | 0.253 | 0.467 | 0.236 |
| Gradient boosting | 0.52 | 0.52 | 0.517 | 0.518 | 0.262 | 0.105 | 0.236 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 251.3 | 0.0 |  |  |
| Ridge regression | 252.5 | -0.0102 | 0.536 | 0.699 |
| Gradient boosting | 259.1 | -0.0636 | 0.505 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.4%
  P(up) | Gradient boosting        64.3%
  P(up) | historical base rate     53.9%
  expected return (ridge)          -0.26%
  80% range low                    -6.13%
  80% range high                   +5.98%
  daily volatility                 +4.74%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.487 | 0.5 | 0.739 | 0.446 | 0.25 | 0.46 | 0.701 |
| Logistic regression | 0.496 | 0.5 | 0.584 | 0.497 | 0.255 | 0.884 | 0.701 |
| Gradient boosting | 0.525 | 0.5 | 0.125 | 0.532 | 0.26 | 0.791 | 0.701 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.3 | 0.0 |  |  |
| Ridge regression | 376.6 | -0.0291 | 0.485 | 0.976 |
| Gradient boosting | 380.7 | -0.0512 | 0.513 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.5%
  P(up) | Gradient boosting        30.5%
  P(up) | historical base rate     50.7%
  expected return (ridge)          +0.37%
  80% range low                    -5.48%
  80% range high                   +6.58%
  daily volatility                 +4.69%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.467 | 0.25 | 0.582 | 0.582 |
| Logistic regression | 0.547 | 0.515 | 0.068 | 0.55 | 0.25 | 0.906 | 0.582 |
| Gradient boosting | 0.511 | 0.515 | 0.585 | 0.532 | 0.261 | 0.145 | 0.582 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.4 | 0.0 |  |  |
| Ridge regression | 216.6 | -0.0202 | 0.544 | 0.905 |
| Gradient boosting | 225.4 | -0.1051 | 0.504 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.2%
  P(up) | Gradient boosting        41.9%
  P(up) | historical base rate     51.3%
  expected return (ridge)          -0.28%
  80% range low                    -3.87%
  80% range high                   +3.44%
  daily volatility                 +2.86%
```

Best out-of-sample AUC **0.550**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.545 | 0.545 | 0.518 | 0.466 | 0.248 | 0.432 | 0.433 |
| Logistic regression | 0.542 | 0.545 | 0.585 | 0.469 | 0.254 | 0.782 | 0.433 |
| Gradient boosting | 0.498 | 0.545 | 0.988 | 0.493 | 0.267 | 0.198 | 0.433 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 255.2 | 0.0 |  |  |
| Ridge regression | 257.9 | -0.0213 | 0.536 | 0.937 |
| Gradient boosting | 261.1 | -0.0468 | 0.507 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      64.4%
  P(up) | Gradient boosting        85.0%
  P(up) | historical base rate     55.1%
  expected return (ridge)          +0.17%
  80% range low                    -2.44%
  80% range high                   +2.85%
  daily volatility                 +2.06%
```

Best out-of-sample AUC **0.493**; smallest p-value against a naive baseline 0.585, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 220 unseen days (2026-01-14 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.527 | 0.527 | 0.527 | 0.473 | 0.25 | 0.666 | 0.667 |
| Logistic regression | 0.5 | 0.527 | 0.81 | 0.507 | 0.258 | 0.389 | 0.667 |
| Gradient boosting | 0.523 | 0.527 | 0.581 | 0.52 | 0.273 | 0.852 | 0.667 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 344.1 | 0.0 |  |  |
| Ridge regression | 350.5 | -0.0374 | 0.545 | 0.794 |
| Gradient boosting | 361.0 | -0.1004 | 0.518 | 0.958 |

Forecast for the next session:

```
  P(up) | Logistic regression      39.3%
  P(up) | Gradient boosting        49.9%
  P(up) | historical base rate     54.0%
  expected return (ridge)          -0.75%
  80% range low                    -6.85%
  80% range high                   +5.74%
  daily volatility                 +4.95%
```

Best out-of-sample AUC **0.520**; smallest p-value against a naive baseline 0.581, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 517 unseen days (2024-11-05 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.518 | 0.496 | 0.251 | 0.311 | 0.312 |
| Logistic regression | 0.472 | 0.501 | 0.914 | 0.502 | 0.259 | -0.06 | 0.312 |
| Gradient boosting | 0.478 | 0.501 | 0.864 | 0.471 | 0.274 | -0.12 | 0.312 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.5 | -0.044 | 0.474 | 0.981 |
| Gradient boosting | 361.8 | -0.057 | 0.513 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.0%
  P(up) | Gradient boosting        61.0%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.28%
  80% range low                    -5.35%
  80% range high                   +5.06%
  daily volatility                 +4.07%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.864, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.486 | 0.251 | 0.558 | 0.558 |
| Logistic regression | 0.493 | 0.509 | 0.791 | 0.493 | 0.257 | 1.061 | 0.558 |
| Gradient boosting | 0.533 | 0.509 | 0.143 | 0.54 | 0.261 | 1.272 | 0.558 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 393.5 | 0.0 |  |  |
| Ridge regression | 394.6 | -0.0053 | 0.496 | 0.608 |
| Gradient boosting | 405.2 | -0.0605 | 0.498 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.4%
  P(up) | Gradient boosting        43.5%
  P(up) | historical base rate     52.6%
  expected return (ridge)          -0.04%
  80% range low                    -6.71%
  80% range high                   +7.10%
  daily volatility                 +5.39%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.466 | 0.25 | 1.041 | 1.041 |
| Logistic regression | 0.493 | 0.516 | 0.875 | 0.495 | 0.257 | -0.327 | 1.041 |
| Gradient boosting | 0.502 | 0.516 | 0.766 | 0.497 | 0.269 | 0.075 | 1.041 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.1 | 0.0 |  |  |
| Ridge regression | 429.9 | -0.0273 | 0.487 | 0.972 |
| Gradient boosting | 440.8 | -0.0804 | 0.491 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.6%
  P(up) | Gradient boosting        66.1%
  P(up) | historical base rate     51.6%
  expected return (ridge)          -0.51%
  80% range low                    -10.89%
  80% range high                   +11.06%
  daily volatility                 +8.59%
```

Best out-of-sample AUC **0.497**; smallest p-value against a naive baseline 0.766, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.531 | 0.739 | 0.461 | 0.25 | 0.884 | 1.012 |
| Logistic regression | 0.535 | 0.531 | 0.449 | 0.53 | 0.251 | 1.087 | 1.012 |
| Gradient boosting | 0.498 | 0.531 | 0.943 | 0.494 | 0.267 | 0.834 | 1.012 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.0 | 0.0 |  |  |
| Ridge regression | 272.6 | 0.0101 | 0.52 | 0.332 |
| Gradient boosting | 281.5 | -0.0557 | 0.513 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      45.4%
  P(up) | Gradient boosting        66.2%
  P(up) | historical base rate     51.6%
  expected return (ridge)          -0.49%
  80% range low                    -7.36%
  80% range high                   +6.89%
  daily volatility                 +5.58%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.332, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-19 to 2026-11-27).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.475 | 0.251 |  | 1.753 |
| Logistic regression | 0.489 | 0.511 | 0.857 | 0.461 | 0.267 | 1.161 | 1.753 |
| Gradient boosting | 0.487 | 0.511 | 0.875 | 0.471 | 0.271 | 1.057 | 1.753 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 665.8 | 0.0 |  |  |
| Ridge regression | 682.8 | -0.0519 | 0.465 | 0.998 |
| Gradient boosting | 681.4 | -0.0474 | 0.467 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.1%
  P(up) | Gradient boosting        39.8%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +1.42%
  80% range low                    -10.39%
  80% range high                   +14.79%
  daily volatility                 +9.66%
```

Best out-of-sample AUC **0.471**; smallest p-value against a naive baseline 0.857, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 1 | +0.71 | True | 428.75 | +23.7% | +33.3% | +22.7% | -1.6% | 25.0 | 420.56 | 436.63 | 402.57 | -4.3% | 23 | 9673.0 | 414.0 |  |
| LLY | 2 | +0.65 | True | 1394.32 | +25.0% | +29.2% | +29.0% | -3.4% | 27.3 | 1290.4 | 1446.39 | 1208.96 | -6.3% | 7 | 9033.0 | 570.0 |  |
| XOM | 3 | +0.63 | True | 161.50 | +62.9% | +9.5% | +26.8% | -13.2% | 12.9 | 157.66 | 178.9 | 149.99 | -4.9% | 63 | 9933.0 | 483.0 |  |
| KO | 4 | +0.59 | True | 95.94 | +30.7% | +23.5% | +17.6% | -3.6% | 27.2 | 92.65 | 99.68 | 89.05 | -3.9% | 107 | 9914.0 | 385.0 |  |
| AAPL | 5 | +0.51 | True | 354.00 | +26.1% | +15.8% | +22.3% | -1.3% | 33.5 | 349.52 | 359.26 | 333.19 | -4.7% | 28 | 9786.0 | 457.0 |  |
| JNJ | 6 | +0.49 | True | 270.96 | +34.7% | +22.4% | +25.2% | -4.7% | 23.3 | 266.73 | 284.9 | 253.78 | -4.9% | 37 | 9869.0 | 479.0 |  |
| MSFT | 7 | +0.44 | True | 487.20 | +9.9% | +6.2% | +27.9% | -12.2% | 20.1 | 471.17 | 555.84 | 439.11 | -6.8% | 21 | 9895.0 | 673.0 |  |
| PG | 8 | +0.40 | True | 172.96 | +11.5% | +25.0% | +20.7% | -0.2% | 23.3 | 169.06 | 173.58 | 163.12 | -3.5% | 59 | 9975.0 | 351.0 |  |
| LIN | 9 | +0.25 | True | 530.34 | +25.0% | +7.3% | +16.8% | -2.7% | 27.1 | 519.74 | 533.68 | 500.66 | -3.7% | 19 | 9875.0 | 363.0 |  |
| COST | 10 | +0.18 | True | 1079.73 | +10.2% | +17.7% | +19.1% | -1.6% | 43.1 | 1057.13 | 1100.01 | 1020.5 | -3.5% | 9 | 9514.0 | 330.0 |  |
| AMT | 11 | +0.06 | True | 184.57 | +6.7% | +0.4% | +30.9% | -5.3% | 26.4 | 180.11 | 195.25 | 170.4 | -5.4% | 55 | 9906.0 | 534.0 |  |
| AMZN | 12 | +0.01 | True | 258.74 | +6.4% | -1.0% | +35.1% | -8.9% | 23.7 | 258.62 | 271.41 | 238.16 | -7.9% | 38 | 9828.0 | 778.0 |  |
| GE | 13 | -0.12 | True | 331.70 | +6.1% | +2.5% | +32.5% | -12.9% | 35.7 | 325.14 | 343.44 | 304.3 | -6.4% | 30 | 9754.0 | 625.0 |  |
| TSLA | 14 | -0.39 | True | 413.73 | -5.5% | -0.5% | +53.1% | -15.5% | 191.2 | 382.68 | 414.56 | 343.69 | -10.2% | 25 | 9567.0 | 975.0 |  |
| IBM | 15 | -0.40 | True | 245.24 | -13.1% | -22.4% | +30.7% | -24.5% | 18.5 | 241.26 | 253.08 | 226.91 | -5.9% | 41 | 9892.0 | 588.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 100 trading days of history, needs 252); SPCX (only 118 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.4 | 6.6 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.5 | 0.0 | 9.0 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.6 | 2.4 | 1.4 | 5.3 | 6.2 | 4.7 | 1.6 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.2 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.4 | 3.9 | 2.1 | 4.3 | 4.8 | 4.4 |
| FSLR | 4.5 | 3.5 | 2.8 | 0.4 | 3.9 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.2 | 2.5 | 2.5 | 5.3 | 7.1 | 4.7 | 2.8 |
| TSLA | 4.5 | 3.9 | 2.5 | 0.0 | 4.6 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.0 | 2.2 | 4.3 | 4.8 | 5.7 |
| IBM | 4.5 | 3.8 | 5.4 | 2.6 | 0.9 | 1.5 | 4.8 | 2.9 |
| GEV | 4.5 | 3.3 | 2.3 | 1.1 | 5.9 | 6.3 | 4.7 | 1.3 |
| CEG | 4.5 | 3.7 | 2.7 | 1.2 | 4.3 | 5.4 | 4.7 | 1.3 |
| VST | 4.5 | 3.5 | 2.4 | 0.3 | 5.2 | 6.0 | 4.7 | 0.3 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.1 | 5.6 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.9 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.4 | 6.7 | 8.1 | 1.2 | 3.7 | 4.9 | 9.1 |
| XOM | 4.5 | 6.4 | 0.0 | 18.1 | -0.7 | -1.3 | -0.0 | 20.3 |
| UNH | 4.5 | 5.0 | 7.1 | 3.2 | 0.4 | 1.2 | 4.8 | 3.6 |
| COST | 4.5 | 8.2 | 22.5 | 18.0 | -0.9 | -1.4 | 5.1 | 20.2 |
| TLT | 4.5 | 12.7 | 18.5 | 30.0 | 0.2 | 1.5 | 5.4 | 21.4 |
| GLD | 4.5 | 6.0 | 5.1 | 4.1 | 1.9 | 4.2 | 4.8 | 4.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 29.7% | 1.75 | 12.64 | 12.9% | BE |
| Inverse volatility | 19.6% | 2.09 | 16.60 | 7.6% | TSM |
| Risk parity | 14.5% | 2.43 | 20.97 | 5.4% | TLT |
| Minimum variance | 9.1% | 2.88 | 6.81 | 21.4% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.71: they tend to fall together
- NVDA and TSM have correlation 0.70: they tend to fall together
- ETN and GEV have correlation 0.74: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-11-30):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +55.3% | +29.8% | 1.63 | -24.5% |
| Inverse volatility | +38.6% | +21.4% | 1.63 | -16.3% |
| Risk parity | +29.9% | +16.4% | 1.67 | -11.4% |
| Minimum variance | +12.9% | +10.2% | 1.25 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,071 stock-days (18 watchlist stocks, 2021-12-02 to 2026-11-30), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 811 | -5.2% | +0.31% | 50% |
| down 1-3% | 2924 | -1.7% | +0.06% | 52% |
| within 1% | 10981 | +0.0% | +0.01% | 50% |
| up 1-3% | 3389 | +1.7% | +0.08% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.18% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-02-28 to 2026-11-27 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.1% a year (worst drawdown -38.8%) against +45.5% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.01 (95% block-bootstrap CI [-0.24, +0.19]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +45.5% | 34.5% | 1.26 | -40.9% |
| Board on the pre-market price | +44.1% | 33.9% | 1.25 | -38.8% |
| Equal-weight watchlist | +42.6% | 35.7% | 1.17 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
