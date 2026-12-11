# stocklab report
Generated 2026-12-11 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-10 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | 278.38 | -1.8% | +13.8% | 4/18 | 0/15 | 250.42 | 286.76 | 230.31 | buy rank 4/18; +15% vs 200-day average; no sell warnings |
| AMZN | WATCH | 249.89 | -3.0% | -7.7% | 3/18 | 3/15 | 241.00 | 268.28 | 223.23 | +1% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | AVOID* | 139.22 | +0.9% | -2.7% | 5/18 | 3/10 |  |  |  | -3% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 126 days of history) |
| SKHY | AVOID* | 124.62 | -6.9% | -3.9% | 15/18 | 3/10 |  |  |  | -12% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 108 days of history) |
| DELL | REDUCE | 329.99 | -6.8% | -1.3% | 2/18 | 6/15 |  |  |  | -9% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| VST | REDUCE | 131.62 | -4.0% | +0.3% | 10/18 | 7/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 145.17 | -5.7% | -6.0% | 13/18 | 6/15 |  |  |  | -25% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| BE | REDUCE | 180.31 | -6.9% | -2.8% | 14/18 | 7/15 |  |  |  | -20% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 179.50 | -6.6% | -17.0% | 17/18 | 7/15 |  |  |  | -32% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| AMD | SELL | 407.45 | -6.9% | -20.9% | 1/18 | 9/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| TSM | SELL | 324.26 | -4.7% | -18.0% | 6/18 | 11/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| TSLA | SELL | 347.87 | -0.3% | -8.4% | 7/18 | 9/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | SELL | 319.93 | -4.9% | -9.7% | 8/18 | 9/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| CEG | SELL | 233.16 | -3.8% | -12.8% | 9/18 | 10/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| GOOG | SELL | 268.34 | -3.7% | -5.7% | 11/18 | 9/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| GEV | SELL | 691.76 | -6.7% | -13.2% | 12/18 | 10/15 |  |  |  | -27% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 125.57 | -5.5% | -25.5% | 16/18 | 11/15 |  |  |  | -37% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 140.74 | -3.8% | -22.2% | 18/18 | 9/15 |  |  |  | -32% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-09 to 2026-12-10): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +31.8% | 34.6% | 0.97 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +42.2% | 35.1% | 1.18 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.7% | 17.4% | 0.77 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.21, 95% block-bootstrap CI [-0.64, +0.22].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 264 | 55 | +0.8% | 53% | 0.26 |
| HOLD | 120 | 44 | -1.1% | 43% | 0.34 |
| WATCH | 162 | 48 | +0.4% | 54% | 0.75 |
| AVOID | 44 | 23 | -0.5% | 48% | 0.84 |
| REDUCE | 165 | 52 | +0.4% | 44% | 0.74 |
| SELL | 86 | 34 | -1.8% | 38% | 0.29 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 179.50 on 2026-12-10)
  RSI 40 | -62.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                262.74  (price is below, -31.7%)
    50-day SMA                 253.04  (price is below, -29.1%)
    Chandelier stop            173.91  (price is above, +3.2%)
```

```
AMD  EXIT  (score 9/15, close 407.45 on 2026-12-10)
  RSI 41 | -37.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 515.60  (price is below, -21.0%)
    Chandelier stop            479.36  (price is below, -15.0%)
    200-day SMA                444.73  (price is below, -8.4%)
```

```
NVDA  EXIT  (score 11/15, close 125.57 on 2026-12-10)
  RSI 31 | -47.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                199.98  (price is below, -37.2%)
    50-day SMA                 186.64  (price is below, -32.7%)
    Chandelier stop            145.88  (price is below, -13.9%)
```

```
MRVL  REDUCE  (score 6/15, close 145.17 on 2026-12-10)
  RSI 43 | -54.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 193.67  (price is below, -25.0%)
    200-day SMA                192.88  (price is below, -24.7%)
    Chandelier stop            134.46  (price is above, +8.0%)
```

```
GOOG  EXIT  (score 9/15, close 268.34 on 2026-12-10)
  RSI 38 | -32.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                332.37  (price is below, -19.3%)
    50-day SMA                 303.29  (price is below, -11.5%)
    Chandelier stop            271.26  (price is below, -1.1%)
```

```
FSLR  EXIT  (score 9/15, close 140.74 on 2026-12-10)
  RSI 34 | -55.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                205.87  (price is below, -31.6%)
    50-day SMA                 168.23  (price is below, -16.3%)
    Chandelier stop            164.63  (price is below, -14.5%)
```

```
SKHY  WATCH  (score 3/10, close 124.62 on 2026-12-10)
  RSI 46 | -37.3% from high since listing
  Only 108 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.88  (price is below, -12.2%)
    Chandelier stop            116.39  (price is above, +7.1%)
```

```
ETN  EXIT  (score 9/15, close 319.93 on 2026-12-10)
  RSI 41 | -30.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                392.21  (price is below, -18.4%)
    50-day SMA                 368.83  (price is below, -13.3%)
    Chandelier stop            321.02  (price is below, -0.3%)
```

```
TSLA  EXIT  (score 9/15, close 347.87 on 2026-12-10)
  RSI 38 | -29.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 382.13  (price is below, -9.0%)
    200-day SMA                380.11  (price is below, -8.5%)
    Chandelier stop            371.48  (price is below, -6.4%)
```

```
SPCX  WATCH  (score 3/10, close 139.22 on 2026-12-10)
  RSI 52 | -34.1% from high since listing
  Only 126 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 143.70  (price is below, -3.1%)
    Chandelier stop            124.60  (price is above, +11.7%)
```

```
AMZN  WATCH  (score 3/15, close 249.89 on 2026-12-10)
  RSI 45 | -12.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.41  (price is below, -2.5%)
    200-day SMA                248.41  (price is above, +0.6%)
    Chandelier stop            248.21  (price is above, +0.7%)
```

```
IBM  HOLD  (score 0/15, close 278.38 on 2026-12-10)
  RSI 66 | -14.2% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            260.18  (price is above, +7.0%)
    50-day SMA                 243.52  (price is above, +14.3%)
    200-day SMA                241.86  (price is above, +15.1%)
```

```
GEV  EXIT  (score 10/15, close 691.76 on 2026-12-10)
  RSI 38 | -41.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                946.99  (price is below, -27.0%)
    50-day SMA                 847.20  (price is below, -18.3%)
    Chandelier stop            725.19  (price is below, -4.6%)
```

```
CEG  EXIT  (score 10/15, close 233.16 on 2026-12-10)
  RSI 40 | -38.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                274.68  (price is below, -15.1%)
    50-day SMA                 261.95  (price is below, -11.0%)
    Chandelier stop            249.42  (price is below, -6.5%)
```

```
VST  REDUCE  (score 7/15, close 131.62 on 2026-12-10)
  RSI 50 | -26.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                148.55  (price is below, -11.4%)
    50-day SMA                 137.77  (price is below, -4.5%)
    Chandelier stop            119.34  (price is above, +10.3%)
```

```
DELL  REDUCE  (score 6/15, close 329.99 on 2026-12-10)
  RSI 44 | -43.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 414.56  (price is below, -20.4%)
    200-day SMA                361.55  (price is below, -8.7%)
    Chandelier stop            293.74  (price is above, +12.3%)
```

```
TSM  EXIT  (score 11/15, close 324.26 on 2026-12-10)
  RSI 37 | -33.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                400.32  (price is below, -19.0%)
    50-day SMA                 398.44  (price is below, -18.6%)
    Chandelier stop            360.06  (price is below, -9.9%)
```

```
BE  REDUCE  (score 7/15, close 180.31 on 2026-12-10)
  RSI 45 | -47.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                226.36  (price is below, -20.3%)
    50-day SMA                 212.87  (price is below, -15.3%)
    Chandelier stop            174.24  (price is above, +3.5%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1082 | +0.47% | +0.69% | -0.22% | 0.131 | 0.676 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1072 | +2.33% | +3.07% | -0.74% | 0.030 | 0.335 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1012 | +8.38% | +9.93% | -1.55% | 0.028 | 0.335 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 531 | +0.79% | +0.64% | +0.15% | 0.720 | 1.000 | 37% | 36% | no edge |
| below_sma200 | 21d | 521 | +1.72% | +2.80% | -1.08% | 0.024 | 0.335 | 37% | 36% | weak (not significant) |
| below_sma200 | 63d | 483 | +9.17% | +8.87% | +0.30% | 0.614 | 1.000 | 37% | 36% | no edge |
| death_cross | 5d | 158 | +1.15% | +0.69% | +0.46% | 0.827 | 1.000 | 35% | 36% | no edge |
| death_cross | 21d | 152 | +3.06% | +2.99% | +0.07% | 0.539 | 1.000 | 35% | 36% | no edge |
| death_cross | 63d | 139 | +14.24% | +9.46% | +4.78% | 0.979 | 1.000 | 35% | 36% | no edge |
| rsi_divergence | 5d | 505 | +0.43% | +0.78% | -0.35% | 0.101 | 0.666 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 502 | +3.11% | +3.44% | -0.33% | 0.282 | 0.870 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.31% | -0.48% | 0.356 | 0.980 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.77% | +1.07% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.36% | +0.31% | 0.719 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.18% | -0.83% | 0.207 | 0.856 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1632 | +0.99% | +0.73% | +0.25% | 0.950 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1600 | +3.42% | +3.19% | +0.23% | 0.757 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1532 | +10.88% | +10.48% | +0.40% | 0.734 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1063 | +0.87% | +0.72% | +0.15% | 0.776 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1055 | +2.56% | +3.20% | -0.64% | 0.057 | 0.474 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1008 | +10.08% | +10.59% | -0.51% | 0.270 | 0.870 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 776 | +1.24% | +0.69% | +0.55% | 0.993 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 746 | +3.47% | +3.05% | +0.41% | 0.803 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 690 | +12.50% | +9.88% | +2.62% | 0.993 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.82% | +0.84% | +0.98% | 0.998 | 1.000 | 50% | 36% | no edge |
| drawdown_20 | 21d | 404 | +2.90% | +3.74% | -0.84% | 0.143 | 0.676 | 50% | 36% | weak (not significant) |
| drawdown_20 | 63d | 378 | +13.32% | +12.60% | +0.73% | 0.680 | 1.000 | 50% | 36% | no edge |
| volatility_spike | 5d | 359 | +0.99% | +0.77% | +0.23% | 0.745 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.95% | +3.36% | -0.41% | 0.290 | 0.870 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.12% | -0.37% | 0.413 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1364 | +1.00% | +0.73% | +0.27% | 0.939 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1338 | +3.52% | +3.19% | +0.33% | 0.805 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1281 | +11.55% | +10.55% | +1.00% | 0.921 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 108 trading days of history, needs 452); SPCX (only 126 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +24.9% | +12.2% | -63.2% | +99.1% | 0.61 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -47.0% | -74.0% | +90.2% | -0.25 | 3 | 76% | -0.86 | [-1.72, -0.16] | 0.03 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.5% | 0.40 | 10 | 50% | -0.21 | [-1.35, +0.72] | 0.68 |
| MACD > signal | +15.2% | +7.6% | -70.4% | +68.5% | 0.45 | 23 | 51% | -0.17 | [-1.26, +0.93] | 0.79 |
| RSI 30/70 | -8.0% | -4.2% | -50.3% | +45.9% | 0.13 | 1 | 20% | -0.48 | [-2.02, +1.05] | 0.50 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.4% | 0.26 | 10 | 53% | -0.35 | [-1.44, +0.59] | 0.50 |
| Volume breakout | +91.8% | +40.2% | -55.7% | +61.9% | 0.85 | 4 | 40% | +0.24 | [-0.91, +1.34] | 0.67 |

### AMD (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +534.9% | +55.5% | -63.0% | +59.6% | 1.04 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +282.0% | +37.7% | -39.1% | +50.8% | 0.88 | 1 | 67% | -0.15 | [-0.66, +0.31] | 0.52 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.33 | [-0.89, +0.20] | 0.22 |
| MACD > signal | +232.4% | +33.2% | -42.4% | +42.7% | 0.88 | 41 | 51% | -0.15 | [-0.73, +0.38] | 0.58 |
| RSI 30/70 | +25.2% | +5.5% | -54.7% | +34.9% | 0.33 | 3 | 35% | -0.71 | [-1.64, +0.25] | 0.14 |
| Trailing stop 20% | +204.7% | +30.5% | -58.9% | +51.7% | 0.77 | 11 | 73% | -0.26 | [-0.74, +0.18] | 0.26 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.23 | [-0.93, +0.47] | 0.49 |

### NVDA (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +932.4% | +74.7% | -47.5% | +51.9% | 1.33 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.19 | [-0.66, +0.23] | 0.38 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.22 | [-0.90, +0.41] | 0.54 |
| MACD > signal | +114.5% | +20.0% | -53.5% | +34.8% | 0.70 | 41 | 52% | -0.63 | [-1.39, +0.07] | 0.09 |
| RSI 30/70 | -7.1% | -1.7% | -33.1% | +22.6% | 0.03 | 1 | 5% | -1.30 | [-2.36, -0.30] | 0.02 |
| Trailing stop 20% | +858.8% | +71.6% | -36.6% | +44.9% | 1.43 | 7 | 90% | +0.10 | [-0.34, +0.54] | 0.67 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.17 | [-1.04, +0.62] | 0.71 |

### MRVL (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +243.5% | +34.3% | -61.3% | +68.6% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +41.3% | +8.6% | -65.2% | +59.4% | 0.43 | 2 | 70% | -0.33 | [-0.78, +0.08] | 0.12 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.28 | [-0.92, +0.30] | 0.36 |
| MACD > signal | +109.8% | +19.4% | -62.5% | +50.6% | 0.60 | 43 | 51% | -0.17 | [-0.87, +0.50] | 0.66 |
| RSI 30/70 | +51.1% | +10.4% | -32.1% | +32.5% | 0.47 | 2 | 21% | -0.30 | [-1.16, +0.60] | 0.54 |
| Trailing stop 20% | +94.0% | +17.2% | -53.3% | +56.8% | 0.56 | 15 | 75% | -0.21 | [-0.73, +0.28] | 0.40 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.24 | [-1.07, +0.59] | 0.56 |

### GOOG (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +176.2% | +27.5% | -33.8% | +32.0% | 0.92 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.06 | [-0.45, +0.51] | 0.80 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.17 | [-0.86, +0.48] | 0.62 |
| MACD > signal | +26.1% | +5.7% | -25.4% | +22.3% | 0.36 | 43 | 51% | -0.56 | [-1.25, +0.13] | 0.11 |
| RSI 30/70 | +24.0% | +5.3% | -20.4% | +19.0% | 0.37 | 4 | 26% | -0.55 | [-1.28, +0.32] | 0.17 |
| Trailing stop 20% | +67.3% | +13.1% | -40.4% | +29.5% | 0.57 | 6 | 90% | -0.35 | [-0.81, +0.04] | 0.11 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.06 | [-0.75, +0.86] | 0.89 |

### FSLR (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +7.4% | +1.7% | -60.0% | +55.4% | 0.30 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +7.4% | +1.7% | -51.1% | +41.4% | 0.24 | 4 | 57% | -0.06 | [-0.69, +0.53] | 0.86 |
| Close > 50-day SMA | +26.9% | +5.9% | -46.8% | +40.0% | 0.34 | 29 | 48% | +0.04 | [-0.54, +0.58] | 0.90 |
| MACD > signal | -62.8% | -21.1% | -74.1% | +40.8% | -0.38 | 48 | 50% | -0.68 | [-1.35, -0.08] | 0.04 |
| RSI 30/70 | +20.4% | +4.5% | -42.8% | +31.2% | 0.29 | 2 | 29% | -0.01 | [-0.93, +0.74] | 0.98 |
| Trailing stop 20% | -3.8% | -0.9% | -57.9% | +45.1% | 0.20 | 12 | 67% | -0.10 | [-0.63, +0.36] | 0.71 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.30 | [-1.10, +0.47] | 0.46 |

### ETN (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +153.0% | +24.8% | -34.5% | +34.7% | 0.81 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.36 | [-0.77, +0.01] | 0.07 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.37 | [-0.96, +0.30] | 0.24 |
| MACD > signal | +24.5% | +5.4% | -28.4% | +22.7% | 0.35 | 48 | 51% | -0.47 | [-1.21, +0.23] | 0.20 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.45 | [-1.40, +0.68] | 0.35 |
| Trailing stop 20% | +192.8% | +29.2% | -23.6% | +30.7% | 0.99 | 2 | 93% | +0.18 | [-0.06, +0.46] | 0.20 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.46 | [-1.30, +0.42] | 0.27 |

### TSLA (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +29.6% | +6.4% | -59.7% | +58.7% | 0.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -37.7% | -10.7% | -62.9% | +40.5% | -0.08 | 4 | 47% | -0.48 | [-1.34, +0.35] | 0.26 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.00 | [-0.75, +0.79] | 1.00 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.67 | [+0.03, +1.37] | 0.05 |
| RSI 30/70 | +35.1% | +7.4% | -52.7% | +41.4% | 0.38 | 4 | 44% | -0.02 | [-0.80, +0.67] | 0.96 |
| Trailing stop 20% | +18.1% | +4.1% | -47.9% | +45.7% | 0.32 | 11 | 71% | -0.08 | [-0.70, +0.56] | 0.80 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.05 | [-0.90, +1.00] | 0.93 |

### AMZN (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +117.6% | +20.4% | -32.4% | +34.1% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +28.5% | +6.2% | -41.4% | +28.3% | 0.35 | 2 | 75% | -0.36 | [-0.97, +0.20] | 0.22 |
| Close > 50-day SMA | +16.7% | +3.8% | -47.1% | +23.4% | 0.27 | 36 | 63% | -0.44 | [-1.14, +0.23] | 0.23 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.66 | [-1.34, -0.00] | 0.05 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.12 | [-0.60, +0.84] | 0.75 |
| Trailing stop 20% | +80.8% | +15.2% | -27.6% | +30.4% | 0.62 | 3 | 88% | -0.10 | [-0.44, +0.23] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.59 | [-1.44, +0.25] | 0.20 |

### IBM (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +165.4% | +26.3% | -37.5% | +32.1% | 0.89 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +71.6% | +13.8% | -28.7% | +22.7% | 0.68 | 2 | 71% | -0.21 | [-0.87, +0.52] | 0.54 |
| Close > 50-day SMA | +64.1% | +12.6% | -43.2% | +25.9% | 0.59 | 28 | 61% | -0.30 | [-0.75, +0.26] | 0.24 |
| MACD > signal | +139.6% | +23.2% | -43.1% | +24.6% | 0.98 | 30 | 51% | +0.09 | [-0.50, +0.85] | 0.79 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.59 | [-0.44, +1.54] | 0.24 |
| Trailing stop 20% | +101.5% | +18.2% | -45.9% | +30.9% | 0.70 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.10 |
| Volume breakout | +59.1% | +11.7% | -30.9% | +17.6% | 0.72 | 11 | 41% | -0.17 | [-1.10, +0.77] | 0.72 |

### GEV (2025-01-13 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +81.6% | +36.7% | -41.1% | +56.8% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.8% | -38.3% | +53.7% | 1.10 | 1 | 94% | +0.26 | [+0.00, +0.62] | 0.08 |
| Close > 50-day SMA | +79.1% | +35.7% | -32.7% | +42.9% | 0.93 | 15 | 61% | +0.09 | [-0.57, +0.70] | 0.78 |
| MACD > signal | +38.3% | +18.5% | -38.3% | +42.1% | 0.62 | 17 | 47% | -0.22 | [-1.00, +0.64] | 0.60 |
| RSI 30/70 | +7.7% | +4.0% | -41.1% | +37.0% | 0.29 | 1 | 34% | -0.55 | [-1.65, +0.59] | 0.34 |
| Trailing stop 20% | +44.2% | +21.1% | -45.9% | +49.0% | 0.64 | 5 | 84% | -0.20 | [-0.82, +0.34] | 0.47 |
| Volume breakout | +24.5% | +12.2% | -24.6% | +32.8% | 0.52 | 3 | 34% | -0.32 | [-1.50, +0.85] | 0.61 |

### CEG (2022-11-02 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +154.9% | +25.7% | -50.7% | +49.4% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.0% | -50.7% | +43.1% | 0.60 | 3 | 71% | -0.11 | [-0.56, +0.31] | 0.60 |
| Close > 50-day SMA | +128.2% | +22.4% | -43.6% | +37.0% | 0.73 | 49 | 56% | +0.02 | [-0.49, +0.54] | 0.95 |
| MACD > signal | +15.3% | +3.5% | -48.1% | +37.0% | 0.28 | 43 | 49% | -0.43 | [-1.06, +0.20] | 0.18 |
| RSI 30/70 | +72.7% | +14.3% | -29.4% | +32.9% | 0.57 | 3 | 38% | -0.14 | [-0.86, +0.60] | 0.72 |
| Trailing stop 20% | +65.7% | +13.1% | -57.1% | +44.0% | 0.50 | 9 | 84% | -0.21 | [-0.63, +0.20] | 0.32 |
| Volume breakout | +86.0% | +16.4% | -30.0% | +30.3% | 0.65 | 9 | 38% | -0.06 | [-0.74, +0.65] | 0.85 |

### VST (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +550.7% | +56.4% | -48.8% | +52.4% | 1.12 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +503.2% | +53.6% | -48.8% | +43.8% | 1.20 | 3 | 66% | +0.08 | [-0.24, +0.57] | 0.67 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.65 | [-1.29, -0.03] | 0.04 |
| MACD > signal | +70.3% | +13.6% | -49.0% | +37.3% | 0.53 | 47 | 51% | -0.59 | [-1.22, +0.06] | 0.08 |
| RSI 30/70 | +214.7% | +31.5% | -27.3% | +27.6% | 1.13 | 3 | 22% | +0.01 | [-0.81, +0.80] | 0.99 |
| Trailing stop 20% | +264.1% | +36.2% | -56.3% | +44.4% | 0.92 | 9 | 86% | -0.20 | [-0.66, +0.24] | 0.40 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.06 | [-0.68, +0.93] | 0.90 |

### DELL (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +947.9% | +75.3% | -59.6% | +60.0% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +400.1% | +46.9% | -52.7% | +53.2% | 0.98 | 3 | 70% | -0.25 | [-0.72, +0.19] | 0.27 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.30 | [-0.19, +0.82] | 0.24 |
| MACD > signal | +151.2% | +24.6% | -57.7% | +43.7% | 0.71 | 45 | 53% | -0.52 | [-1.20, +0.18] | 0.14 |
| RSI 30/70 | +171.6% | +27.0% | -25.6% | +30.7% | 0.93 | 4 | 28% | -0.30 | [-1.19, +0.59] | 0.51 |
| Trailing stop 20% | +1088.2% | +80.6% | -55.9% | +51.3% | 1.40 | 7 | 80% | +0.17 | [-0.22, +0.62] | 0.42 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.16 | [-0.90, +0.44] | 0.66 |

### TSM (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +398.4% | +46.8% | -36.8% | +40.6% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +123.3% | +21.2% | -36.8% | +37.5% | 0.70 | 2 | 83% | -0.45 | [-0.96, -0.03] | 0.06 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.18 | [-0.82, +0.43] | 0.53 |
| MACD > signal | +91.3% | +16.8% | -32.1% | +28.9% | 0.68 | 45 | 50% | -0.47 | [-1.08, +0.14] | 0.14 |
| RSI 30/70 | +25.5% | +5.6% | -23.0% | +19.9% | 0.37 | 3 | 14% | -0.78 | [-1.65, +0.13] | 0.09 |
| Trailing stop 20% | +331.8% | +41.8% | -30.6% | +37.1% | 1.13 | 5 | 91% | -0.02 | [-0.39, +0.35] | 0.91 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.50 | [-1.38, +0.30] | 0.22 |

### BE (2022-09-28 to 2026-12-10)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +792.6% | +68.7% | -66.5% | +91.7% | 1.01 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +420.9% | +48.3% | -67.6% | +76.6% | 0.89 | 5 | 62% | -0.12 | [-0.75, +0.44] | 0.69 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.15 | [-0.67, +0.40] | 0.59 |
| MACD > signal | +123.9% | +21.2% | -60.0% | +66.2% | 0.60 | 42 | 51% | -0.41 | [-1.19, +0.19] | 0.24 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.32 | [-1.22, +0.55] | 0.47 |
| Trailing stop 20% | +110.0% | +19.4% | -66.5% | +74.1% | 0.59 | 19 | 60% | -0.42 | [-0.94, +0.08] | 0.10 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.27 | [-1.03, +0.44] | 0.48 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 108 trading days of history, needs 452); SPCX (only 126 trading days of history, needs 452).

### ALAB

Walk-forward test on 233 unseen days (2026-01-07 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.526 | 0.464 | 0.25 | 0.611 | 0.612 |
| Logistic regression | 0.494 | 0.515 | 0.765 | 0.499 | 0.257 | 0.215 | 0.612 |
| Gradient boosting | 0.489 | 0.515 | 0.803 | 0.478 | 0.278 | 0.581 | 0.612 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.6 | 0.0 |  |  |
| Ridge regression | 686.0 | -0.0433 | 0.472 | 0.908 |
| Gradient boosting | 702.0 | -0.0927 | 0.459 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.4%
  P(up) | Gradient boosting        65.8%
  P(up) | historical base rate     51.5%
  expected return (ridge)          +4.30%
  80% range low                    -6.60%
  80% range high                   +16.46%
  daily volatility                 +8.61%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.765, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.527 | 0.681 | 0.475 | 0.25 | 1.014 | 0.969 |
| Logistic regression | 0.491 | 0.527 | 0.96 | 0.48 | 0.257 | 0.505 | 0.969 |
| Gradient boosting | 0.511 | 0.527 | 0.791 | 0.508 | 0.262 | 1.084 | 0.969 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 420.5 | 0.0 |  |  |
| Ridge regression | 424.0 | -0.0168 | 0.476 | 0.801 |
| Gradient boosting | 428.6 | -0.0391 | 0.485 | 0.973 |

Forecast for the next session:

```
  P(up) | Logistic regression      68.3%
  P(up) | Gradient boosting        57.3%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +1.83%
  80% range low                    -6.58%
  80% range high                   +11.01%
  daily volatility                 +6.73%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.791, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.524 | 0.251 | 0.314 | 0.314 |
| Logistic regression | 0.493 | 0.513 | 0.837 | 0.51 | 0.257 | 0.234 | 0.314 |
| Gradient boosting | 0.48 | 0.513 | 0.943 | 0.481 | 0.27 | 0.027 | 0.314 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.7 | 0.0 |  |  |
| Ridge regression | 314.2 | -0.0096 | 0.504 | 0.609 |
| Gradient boosting | 321.3 | -0.0557 | 0.518 | 0.837 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.8%
  P(up) | Gradient boosting        52.9%
  P(up) | historical base rate     53.3%
  expected return (ridge)          +0.61%
  80% range low                    -8.95%
  80% range high                   +11.18%
  daily volatility                 +7.79%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.609, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.452 | 0.249 | 0.816 | 0.816 |
| Logistic regression | 0.522 | 0.538 | 0.792 | 0.542 | 0.254 | 0.772 | 0.816 |
| Gradient boosting | 0.529 | 0.538 | 0.681 | 0.53 | 0.265 | 0.591 | 0.816 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 494.0 | 0.0 |  |  |
| Ridge regression | 497.9 | -0.0159 | 0.533 | 0.78 |
| Gradient boosting | 503.1 | -0.0373 | 0.513 | 0.931 |

Forecast for the next session:

```
  P(up) | Logistic regression      69.6%
  P(up) | Gradient boosting        72.0%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +2.68%
  80% range low                    -6.01%
  80% range high                   +12.17%
  daily volatility                 +6.90%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.681, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.502 | 0.251 | 0.825 | 0.826 |
| Logistic regression | 0.551 | 0.509 | 0.027 | 0.537 | 0.254 | 0.278 | 0.826 |
| Gradient boosting | 0.511 | 0.509 | 0.483 | 0.533 | 0.263 | 0.187 | 0.826 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.2 | 0.0 |  |  |
| Ridge regression | 208.6 | -0.0243 | 0.509 | 0.965 |
| Gradient boosting | 210.3 | -0.0407 | 0.531 | 0.952 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.5%
  P(up) | Gradient boosting        27.0%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.29%
  80% range low                    -3.24%
  80% range high                   +3.95%
  daily volatility                 +2.79%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.027, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.463 | 0.25 |  | -0.139 |
| Logistic regression | 0.524 | 0.518 | 0.416 | 0.536 | 0.25 | -0.15 | -0.139 |
| Gradient boosting | 0.5 | 0.518 | 0.815 | 0.518 | 0.262 | -0.168 | -0.139 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.8 | 0.0 |  |  |
| Ridge regression | 363.1 | -0.0011 | 0.511 | 0.535 |
| Gradient boosting | 370.9 | -0.0448 | 0.511 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.7%
  P(up) | Gradient boosting        54.2%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -0.33%
  80% range low                    -4.76%
  80% range high                   +4.31%
  daily volatility                 +3.55%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.469 | 0.251 | 0.206 | 0.206 |
| Logistic regression | 0.524 | 0.522 | 0.483 | 0.529 | 0.254 | 0.354 | 0.206 |
| Gradient boosting | 0.527 | 0.522 | 0.416 | 0.535 | 0.26 | 0.343 | 0.206 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 254.7 | 0.0 |  |  |
| Ridge regression | 256.6 | -0.0148 | 0.524 | 0.763 |
| Gradient boosting | 260.2 | -0.0437 | 0.511 | 0.933 |

Forecast for the next session:

```
  P(up) | Logistic regression      69.2%
  P(up) | Gradient boosting        62.5%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +1.19%
  80% range low                    -3.41%
  80% range high                   +6.00%
  daily volatility                 +3.63%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.495 | 0.504 | 0.68 | 0.445 | 0.25 | 0.554 | 0.524 |
| Logistic regression | 0.496 | 0.504 | 0.649 | 0.499 | 0.255 | 0.261 | 0.524 |
| Gradient boosting | 0.525 | 0.504 | 0.163 | 0.527 | 0.263 | 0.521 | 0.524 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 374.1 | 0.0 |  |  |
| Ridge regression | 379.9 | -0.031 | 0.502 | 0.975 |
| Gradient boosting | 381.3 | -0.0389 | 0.515 | 0.923 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.1%
  P(up) | Gradient boosting        51.7%
  P(up) | historical base rate     50.6%
  expected return (ridge)          +0.40%
  80% range low                    -5.21%
  80% range high                   +6.35%
  daily volatility                 +4.49%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.456 | 0.25 | 0.569 | 0.569 |
| Logistic regression | 0.547 | 0.515 | 0.068 | 0.556 | 0.249 | 1.037 | 0.569 |
| Gradient boosting | 0.522 | 0.515 | 0.383 | 0.524 | 0.263 | -0.035 | 0.569 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 216.9 | -0.0188 | 0.558 | 0.884 |
| Gradient boosting | 225.1 | -0.0973 | 0.516 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.6%
  P(up) | Gradient boosting        68.9%
  P(up) | historical base rate     51.3%
  expected return (ridge)          +0.66%
  80% range low                    -2.45%
  80% range high                   +3.86%
  daily volatility                 +2.45%
```

Best out-of-sample AUC **0.556**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.542 | 0.542 | 0.518 | 0.475 | 0.249 | 0.547 | 0.548 |
| Logistic regression | 0.549 | 0.542 | 0.383 | 0.489 | 0.253 | 0.504 | 0.548 |
| Gradient boosting | 0.542 | 0.542 | 0.518 | 0.518 | 0.263 | 1.19 | 0.548 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.4 | 0.0 |  |  |
| Ridge regression | 262.1 | -0.0215 | 0.536 | 0.924 |
| Gradient boosting | 264.6 | -0.0406 | 0.525 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      36.7%
  P(up) | Gradient boosting        24.9%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.61%
  80% range low                    -4.43%
  80% range high                   +3.36%
  daily volatility                 +3.06%
```

Best out-of-sample AUC **0.518**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 228 unseen days (2026-01-14 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.531 | 0.531 | 0.527 | 0.47 | 0.25 | 0.421 | 0.422 |
| Logistic regression | 0.5 | 0.531 | 0.84 | 0.507 | 0.258 | 0.064 | 0.422 |
| Gradient boosting | 0.531 | 0.531 | 0.527 | 0.529 | 0.27 | 0.824 | 0.422 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 348.9 | 0.0 |  |  |
| Ridge regression | 357.7 | -0.051 | 0.539 | 0.875 |
| Gradient boosting | 363.4 | -0.0848 | 0.522 | 0.935 |

Forecast for the next session:

```
  P(up) | Logistic regression      78.6%
  P(up) | Gradient boosting        58.5%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +2.53%
  80% range low                    -3.10%
  80% range high                   +8.48%
  daily volatility                 +4.41%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 525 unseen days (2024-11-05 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.517 | 0.497 | 0.251 | 0.287 | 0.288 |
| Logistic regression | 0.47 | 0.501 | 0.925 | 0.496 | 0.26 | -0.11 | 0.288 |
| Gradient boosting | 0.478 | 0.501 | 0.862 | 0.471 | 0.274 | -0.141 | 0.288 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.8 | -0.0454 | 0.47 | 0.985 |
| Gradient boosting | 361.4 | -0.0552 | 0.509 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      63.1%
  P(up) | Gradient boosting        62.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +1.08%
  80% range low                    -3.26%
  80% range high                   +5.61%
  daily volatility                 +3.42%
```

Best out-of-sample AUC **0.496**; smallest p-value against a naive baseline 0.862, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.477 | 0.251 | 0.372 | 0.372 |
| Logistic regression | 0.489 | 0.505 | 0.791 | 0.492 | 0.259 | 0.934 | 0.372 |
| Gradient boosting | 0.527 | 0.505 | 0.163 | 0.532 | 0.265 | 0.832 | 0.372 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.6 | 0.0 |  |  |
| Ridge regression | 391.3 | -0.0193 | 0.498 | 0.797 |
| Gradient boosting | 395.6 | -0.0414 | 0.507 | 0.958 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.6%
  P(up) | Gradient boosting        56.3%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.86%
  80% range low                    -3.26%
  80% range high                   +5.15%
  daily volatility                 +3.25%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.475 | 0.25 | 1.068 | 1.069 |
| Logistic regression | 0.495 | 0.52 | 0.892 | 0.509 | 0.255 | -0.095 | 1.069 |
| Gradient boosting | 0.515 | 0.52 | 0.618 | 0.506 | 0.267 | 0.301 | 1.069 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 427.0 | 0.0 |  |  |
| Ridge regression | 433.2 | -0.0293 | 0.493 | 0.971 |
| Gradient boosting | 443.1 | -0.0767 | 0.522 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.4%
  P(up) | Gradient boosting        67.5%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.48%
  80% range low                    -8.85%
  80% range high                   +10.76%
  daily volatility                 +7.60%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.529 | 0.529 | 0.517 | 0.459 | 0.25 | 0.911 | 0.912 |
| Logistic regression | 0.527 | 0.529 | 0.551 | 0.534 | 0.251 | 0.884 | 0.912 |
| Gradient boosting | 0.518 | 0.529 | 0.711 | 0.521 | 0.261 | 0.995 | 0.912 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 275.3 | 0.0 |  |  |
| Ridge regression | 274.5 | 0.0054 | 0.529 | 0.412 |
| Gradient boosting | 282.6 | -0.0542 | 0.507 | 0.969 |

Forecast for the next session:

```
  P(up) | Logistic regression      67.1%
  P(up) | Gradient boosting        69.2%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.56%
  80% range low                    -4.61%
  80% range high                   +8.13%
  daily volatility                 +4.89%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.412, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-01 to 2026-12-09).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.467 | 0.251 |  | 1.721 |
| Logistic regression | 0.475 | 0.511 | 0.96 | 0.454 | 0.268 | 0.794 | 1.721 |
| Gradient boosting | 0.476 | 0.511 | 0.952 | 0.475 | 0.27 | 0.871 | 1.721 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.0 | 0.0 |  |  |
| Ridge regression | 689.7 | -0.0566 | 0.462 | 0.998 |
| Gradient boosting | 683.5 | -0.0376 | 0.484 | 0.979 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.3%
  P(up) | Gradient boosting        31.3%
  P(up) | historical base rate     49.2%
  expected return (ridge)          +0.49%
  80% range low                    -10.57%
  80% range high                   +12.92%
  daily volatility                 +9.10%
```

Best out-of-sample AUC **0.475**; smallest p-value against a naive baseline 0.952, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.93 | True | 1369.98 | +46.5% | +18.3% | +30.1% | -5.1% | 26.9 | 1327.72 | 1446.39 | 1248.1 | -6.0% | 7 | 9294.0 | 557.0 |  |
| V | 2 | +0.85 | True | 430.51 | +30.6% | +35.4% | +22.6% | -2.1% | 25.1 | 423.91 | 440.6 | 407.11 | -4.0% | 23 | 9750.0 | 386.0 |  |
| KO | 3 | +0.81 | True | 95.18 | +41.0% | +17.4% | +17.9% | -3.8% | 26.9 | 93.5 | 99.13 | 90.08 | -3.7% | 106 | 9910.0 | 362.0 |  |
| XOM | 4 | +0.71 | True | 161.01 | +41.9% | +11.2% | +25.9% | -13.5% | 13.0 | 157.63 | 169.86 | 150.88 | -4.3% | 63 | 9931.0 | 425.0 |  |
| AAPL | 5 | +0.63 | True | 341.43 | +26.1% | +15.7% | +21.0% | -4.8% | 32.3 | 333.84 | 359.26 | 318.66 | -4.5% | 29 | 9681.0 | 440.0 |  |
| JNJ | 6 | +0.61 | True | 257.19 | +42.7% | +9.0% | +25.7% | -9.5% | 22.8 | 250.83 | 284.9 | 238.12 | -5.1% | 39 | 9782.0 | 496.0 |  |
| PG | 7 | +0.60 | True | 173.73 | +24.3% | +18.8% | +20.3% | -1.9% | 23.3 | 172.63 | 177.43 | 167.21 | -3.1% | 57 | 9840.0 | 309.0 |  |
| LIN | 8 | +0.45 | True | 507.98 | +35.0% | -0.8% | +17.2% | -6.5% | 26.0 | 498.54 | 532.04 | 479.66 | -3.8% | 20 | 9971.0 | 378.0 |  |
| COST | 9 | +0.37 | True | 1066.32 | +20.7% | +12.7% | +19.2% | -3.5% | 42.6 | 1012.4 | 1107.25 | 976.06 | -3.6% | 9 | 9112.0 | 327.0 |  |
| AMZN | 10 | +0.22 | True | 249.89 | +18.8% | +3.5% | +35.5% | -12.0% | 22.9 | 241.0 | 268.28 | 223.23 | -7.4% | 41 | 9881.0 | 729.0 |  |
| AMT | 11 | +0.21 | True | 188.02 | +10.3% | +1.4% | +30.8% | -3.5% | 26.9 | 185.53 | 192.02 | 176.54 | -4.8% | 53 | 9833.0 | 476.0 |  |
| GE | 12 | +0.09 | True | 335.00 | +19.1% | +1.0% | +33.3% | -12.0% | 35.9 | 329.14 | 346.81 | 309.68 | -5.9% | 30 | 9874.0 | 584.0 |  |
| IBM | 13 | -0.23 | True | 278.38 | -19.1% | +2.7% | +36.0% | -14.2% | 21.0 | 250.42 | 286.76 | 230.31 | -8.0% | 39 | 9766.0 | 784.0 |  |
| DELL | 14 | +0.68 | False | 329.99 | +144.5% | -15.4% | +96.1% | -43.8% | 9.5 | 298.74 | 376.93 | 236.24 | -20.9% | 15 | 4481.0 | 938.0 | below 200-day SMA |
| AMD | 15 | +0.56 | False | 407.45 | +132.5% | -16.6% | +94.6% | -37.3% | 23.1 | 369.24 | 586.47 | 292.81 | -20.7% | 13 | 4800.0 | 994.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 108 trading days of history, needs 252); SPCX (only 126 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.1 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 0.9 | 5.4 | 6.3 | 4.7 | 1.1 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 4.2 | 2.1 | 4.2 | 4.8 | 4.9 |
| FSLR | 4.5 | 3.4 | 2.7 | 0.4 | 3.9 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.6 | 5.3 | 7.1 | 4.7 | 2.9 |
| TSLA | 4.5 | 3.8 | 2.5 | 0.2 | 4.5 | 6.0 | 4.7 | 0.3 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.1 | 2.2 | 4.3 | 4.8 | 5.8 |
| IBM | 4.5 | 3.7 | 5.2 | 2.5 | 1.0 | 1.6 | 4.8 | 2.8 |
| GEV | 4.5 | 3.3 | 2.2 | 0.8 | 6.0 | 6.3 | 4.7 | 0.9 |
| CEG | 4.5 | 3.7 | 2.6 | 1.0 | 4.3 | 5.4 | 4.7 | 1.1 |
| VST | 4.5 | 3.5 | 2.4 | 0.6 | 5.1 | 5.9 | 4.7 | 0.6 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.6 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.7 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.6 | 8.1 | 1.2 | 3.8 | 4.9 | 9.3 |
| XOM | 4.5 | 6.5 | 0.0 | 18.4 | -0.6 | -1.2 | -0.0 | 21.1 |
| UNH | 4.5 | 5.0 | 7.0 | 3.3 | 0.4 | 1.3 | 4.8 | 3.8 |
| COST | 4.5 | 8.3 | 22.2 | 18.2 | -0.8 | -1.3 | 5.2 | 20.9 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 1.3 | 5.5 | 19.8 |
| GLD | 4.5 | 6.0 | 5.0 | 3.7 | 1.8 | 4.2 | 4.8 | 4.3 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.6% | 1.72 | 12.73 | 12.7% | BE |
| Inverse volatility | 20.0% | 2.06 | 16.65 | 7.6% | TSM |
| Risk parity | 14.6% | 2.39 | 20.96 | 5.5% | TLT |
| Minimum variance | 9.1% | 2.86 | 6.82 | 21.1% | XOM |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.76: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-10):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +50.1% | +30.1% | 1.50 | -24.5% |
| Inverse volatility | +35.0% | +21.5% | 1.50 | -16.3% |
| Risk parity | +27.7% | +16.5% | 1.56 | -11.4% |
| Minimum variance | +11.9% | +10.2% | 1.15 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,111 stock-days (18 watchlist stocks, 2021-12-14 to 2026-12-10), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2956 | -1.7% | +0.05% | 52% |
| within 1% | 10955 | +0.0% | +0.02% | 51% |
| up 1-3% | 3398 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-10 to 2026-12-09 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.6% a year (worst drawdown -35.9%) against +36.1% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.14 (95% block-bootstrap CI [-0.06, +0.36]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +36.1% | 34.8% | 1.06 | -41.3% |
| Board on the pre-market price | +42.6% | 34.6% | 1.20 | -35.9% |
| Equal-weight watchlist | +43.0% | 35.7% | 1.18 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
