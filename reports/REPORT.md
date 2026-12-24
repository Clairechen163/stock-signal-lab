# stocklab report
Generated 2026-12-24 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-23 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 273.24 | +0.2% | +7.0% | 1/9 | 1/15 | 258.20 | 273.79 | 243.07 | buy rank 1/9; +9% vs 200-day average; distribution days |
| AMD | BUY | 487.62 | +2.5% | +7.5% | 2/9 | 2/15 | 487.24 | 513.87 | 417.25 | buy rank 2/9; +7% vs 200-day average; distribution days, 20%+ off high |
| IBM | BUY | 280.08 | -0.2% | +20.2% | 3/9 | 0/15 | 268.33 | 286.76 | 250.52 | buy rank 3/9; +15% vs 200-day average; no sell warnings |
| TSLA | BUY | 394.02 | +0.5% | +2.2% | 4/9 | 0/15 | 384.83 | 425.61 | 350.61 | buy rank 4/9; +4% vs 200-day average; no sell warnings |
| SPCX | WATCH* | 150.35 | -0.9% | +17.7% | 5/9 | 2/10 | 141.55 | 154.31 | 127.14 | +6% vs 50-day average; distribution days, 20%+ off high (provisional: 134 days of history) |
| CEG | WATCH | 279.81 | -0.3% | +17.9% | 8/9 | 4/15 | 257.96 | 281.29 | 235.23 | +3% vs 200-day average; death cross, distribution days, 20%+ off high |
| VST | WATCH | 148.22 | -0.3% | +28.8% | 11/9 | 3/15 | 134.71 | 148.97 | 122.20 | +1% vs 200-day average; death cross, distribution days |
| DELL | AVOID | 348.72 | -2.0% | +25.4% | 3/9 | 5/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high |
| SKHY | AVOID* | 125.34 | -4.6% | +21.0% | 15/9 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 116 days of history) |
| TSM | REDUCE | 349.85 | +0.8% | -3.5% | 5/9 | 7/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 286.02 | +0.1% | +8.4% | 10/9 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 335.89 | +2.0% | -0.1% | 6/9 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 799.20 | -2.8% | +14.3% | 12/9 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 164.58 | +1.9% | +13.7% | 7/9 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 207.01 | -1.8% | +45.4% | 13/9 | 6/15 |  |  |  | -9% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 208.36 | -7.2% | +15.5% | 18/9 | 7/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| FSLR | REDUCE | 150.71 | -1.1% | +2.9% | 9/9 | 7/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | SELL | 140.81 | +4.4% | -14.6% | 8/9 | 9/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-22 to 2026-12-23): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +35.0% | 34.4% | 1.05 | -47.9% | 99% | 6.8 |
| Equal-weight watchlist | +43.6% | 35.2% | 1.21 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +12.7% | 17.4% | 0.78 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.16, 95% block-bootstrap CI [-0.68, +0.31].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 228 | 51 | +0.1% | 49% | 0.94 |
| HOLD | 113 | 41 | +1.1% | 54% | 0.57 |
| WATCH | 191 | 52 | -0.2% | 50% | 0.92 |
| AVOID | 32 | 21 | -0.4% | 38% | 0.89 |
| REDUCE | 191 | 51 | -0.9% | 47% | 0.52 |
| SELL | 89 | 36 | +2.2% | 64% | 0.31 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 208.36 on 2026-12-22)
  RSI 48 | -56.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                266.38  (price is below, -21.8%)
    50-day SMA                 229.51  (price is below, -9.2%)
    Chandelier stop            179.91  (price is above, +15.8%)
```

```
AMD  HOLD  (score 2/15, close 487.62 on 2026-12-23)
  RSI 53 | -24.9% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 487.24  (price is above, +0.1%)
    200-day SMA                456.70  (price is above, +6.8%)
    Chandelier stop            410.65  (price is above, +18.7%)
```

```
NVDA  EXIT  (score 9/15, close 140.81 on 2026-12-23)
  RSI 47 | -41.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                197.78  (price is below, -28.8%)
    50-day SMA                 168.60  (price is below, -16.5%)
    Chandelier stop            144.35  (price is below, -2.4%)
```

```
MRVL  REDUCE  (score 7/15, close 164.58 on 2026-12-23)
  RSI 52 | -48.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                196.43  (price is below, -16.2%)
    50-day SMA                 173.47  (price is below, -5.1%)
    Chandelier stop            140.72  (price is above, +17.0%)
```

```
GOOG  REDUCE  (score 7/15, close 286.02 on 2026-12-22)
  RSI 54 | -28.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                331.09  (price is below, -13.6%)
    50-day SMA                 291.77  (price is below, -2.0%)
    Chandelier stop            269.13  (price is above, +6.3%)
```

```
FSLR  REDUCE  (score 7/15, close 150.71 on 2026-12-23)
  RSI 48 | -52.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                203.64  (price is below, -26.0%)
    50-day SMA                 162.53  (price is below, -7.3%)
    Chandelier stop            134.50  (price is above, +12.1%)
```

```
SKHY  WATCH  (score 3/10, close 125.34 on 2026-12-22)
  RSI 47 | -36.9% from high since listing
  Only 116 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 133.45  (price is below, -6.1%)
    Chandelier stop            114.74  (price is above, +9.2%)
```

```
ETN  REDUCE  (score 7/15, close 335.89 on 2026-12-23)
  RSI 50 | -26.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.75  (price is below, -14.0%)
    50-day SMA                 349.81  (price is below, -4.0%)
    Chandelier stop            323.10  (price is above, +4.0%)
```

```
TSLA  HOLD  (score 0/15, close 394.02 on 2026-12-23)
  RSI 56 | -18.9% from 52-week high
  Triggered: none
  Levels to watch:
    50-day SMA                 382.44  (price is above, +3.0%)
    Chandelier stop            379.18  (price is above, +3.9%)
    200-day SMA                378.99  (price is above, +4.0%)
```

```
SPCX  WATCH  (score 2/10, close 150.35 on 2026-12-22)
  RSI 58 | -28.9% from high since listing
  Only 134 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.55  (price is above, +6.2%)
    Chandelier stop            135.35  (price is above, +11.1%)
```

```
AMZN  HOLD  (score 1/15, close 273.24 on 2026-12-23)
  RSI 63 | -3.8% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 257.30  (price is above, +6.2%)
    Chandelier stop            250.81  (price is above, +8.9%)
    200-day SMA                250.58  (price is above, +9.0%)
```

```
IBM  HOLD  (score 0/15, close 280.08 on 2026-12-23)
  RSI 64 | -13.7% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            263.62  (price is above, +6.2%)
    50-day SMA                 252.71  (price is above, +10.8%)
    200-day SMA                243.26  (price is above, +15.1%)
```

```
GEV  REDUCE  (score 7/15, close 799.20 on 2026-12-22)
  RSI 53 | -31.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.83  (price is below, -15.3%)
    50-day SMA                 809.55  (price is below, -1.3%)
    Chandelier stop            743.41  (price is above, +7.5%)
```

```
CEG  WATCH  (score 4/15, close 279.81 on 2026-12-22)
  RSI 62 | -23.1% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                272.04  (price is above, +2.9%)
    50-day SMA                 257.96  (price is above, +8.5%)
    Chandelier stop            249.24  (price is above, +12.3%)
```

```
VST  WATCH  (score 3/15, close 148.22 on 2026-12-22)
  RSI 65 | -17.2% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    200-day SMA                147.13  (price is above, +0.7%)
    50-day SMA                 134.71  (price is above, +10.0%)
    Chandelier stop            131.00  (price is above, +13.1%)
```

```
DELL  WATCH  (score 5/15, close 348.72 on 2026-12-22)
  RSI 51 | -40.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 376.32  (price is below, -7.3%)
    200-day SMA                368.95  (price is below, -5.5%)
    Chandelier stop            308.47  (price is above, +13.0%)
```

```
TSM  REDUCE  (score 7/15, close 349.85 on 2026-12-23)
  RSI 48 | -27.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                399.76  (price is below, -12.5%)
    50-day SMA                 376.68  (price is below, -7.1%)
    Chandelier stop            337.52  (price is above, +3.7%)
```

```
BE  REDUCE  (score 6/15, close 207.01 on 2026-12-22)
  RSI 54 | -40.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                227.92  (price is below, -9.2%)
    50-day SMA                 199.06  (price is above, +4.0%)
    Chandelier stop            183.74  (price is above, +12.7%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1089 | +0.41% | +0.74% | -0.33% | 0.038 | 0.635 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1076 | +2.54% | +3.01% | -0.48% | 0.115 | 0.762 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1022 | +8.68% | +9.78% | -1.10% | 0.082 | 0.680 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 539 | +0.74% | +0.67% | +0.07% | 0.604 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 21d | 528 | +2.26% | +2.74% | -0.48% | 0.202 | 0.954 | 34% | 36% | weak (not significant) |
| below_sma200 | 63d | 489 | +10.27% | +8.74% | +1.52% | 0.899 | 1.000 | 34% | 36% | no edge |
| death_cross | 5d | 162 | +1.31% | +0.73% | +0.58% | 0.874 | 1.000 | 28% | 36% | no edge |
| death_cross | 21d | 153 | +4.47% | +2.85% | +1.62% | 0.936 | 1.000 | 28% | 36% | no edge |
| death_cross | 63d | 141 | +17.61% | +9.21% | +8.40% | 1.000 | 1.000 | 28% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.82% | -0.40% | 0.067 | 0.680 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.09% | +3.35% | -0.26% | 0.322 | 0.992 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.18% | -0.48% | 0.333 | 0.992 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.80% | +1.03% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.27% | +0.37% | 0.768 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 625 | +10.32% | +11.02% | -0.70% | 0.257 | 0.992 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1642 | +0.98% | +0.77% | +0.21% | 0.918 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1618 | +3.52% | +3.14% | +0.39% | 0.871 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1534 | +10.94% | +10.34% | +0.60% | 0.807 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1051 | +0.83% | +0.77% | +0.06% | 0.618 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1043 | +2.26% | +3.14% | -0.89% | 0.015 | 0.511 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 996 | +9.56% | +10.46% | -0.89% | 0.146 | 0.803 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 764 | +1.39% | +0.75% | +0.64% | 0.997 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 757 | +3.75% | +3.00% | +0.75% | 0.935 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 682 | +12.37% | +9.71% | +2.66% | 0.996 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 412 | +1.81% | +0.89% | +0.92% | 0.993 | 1.000 | 47% | 36% | no edge |
| drawdown_20 | 21d | 405 | +3.42% | +3.70% | -0.28% | 0.361 | 0.992 | 47% | 36% | weak (not significant) |
| drawdown_20 | 63d | 380 | +14.57% | +12.36% | +2.21% | 0.911 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 5d | 360 | +1.11% | +0.81% | +0.30% | 0.809 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 354 | +2.92% | +3.31% | -0.38% | 0.301 | 0.992 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.92% | -0.18% | 0.463 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1378 | +1.02% | +0.77% | +0.25% | 0.938 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1354 | +3.64% | +3.16% | +0.49% | 0.902 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1287 | +11.77% | +10.36% | +1.41% | 0.968 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 116 trading days of history, needs 452); SPCX (only 134 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +45.0% | +20.9% | -63.2% | +99.5% | 0.69 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.5% | -74.0% | +89.4% | -0.25 | 3 | 75% | -0.94 | [-1.79, -0.25] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.6% | -66.4% | +68.3% | 0.29 | 10 | 49% | -0.40 | [-1.55, +0.63] | 0.45 |
| MACD > signal | +33.7% | +16.0% | -70.4% | +69.6% | 0.56 | 23 | 52% | -0.13 | [-1.29, +1.01] | 0.80 |
| RSI 30/70 | +6.8% | +3.4% | -50.3% | +48.0% | 0.31 | 1 | 21% | -0.38 | [-1.74, +1.03] | 0.60 |
| Trailing stop 20% | -23.7% | -12.9% | -69.1% | +70.2% | 0.16 | 10 | 53% | -0.53 | [-1.70, +0.48] | 0.32 |
| Volume breakout | +91.8% | +39.4% | -55.7% | +61.4% | 0.84 | 4 | 39% | +0.16 | [-0.99, +1.21] | 0.78 |

### AMD (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +742.5% | +66.4% | -63.0% | +59.7% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +357.1% | +43.8% | -39.1% | +51.4% | 0.96 | 1 | 68% | -0.19 | [-0.70, +0.25] | 0.46 |
| Close > 50-day SMA | +135.1% | +22.7% | -53.5% | +44.1% | 0.68 | 37 | 54% | -0.47 | [-1.05, +0.06] | 0.11 |
| MACD > signal | +286.8% | +38.1% | -42.4% | +42.3% | 0.97 | 41 | 51% | -0.18 | [-0.74, +0.38] | 0.56 |
| RSI 30/70 | +66.1% | +12.9% | -54.7% | +35.2% | 0.52 | 3 | 35% | -0.63 | [-1.51, +0.26] | 0.16 |
| Trailing stop 20% | +221.0% | +32.1% | -58.9% | +51.2% | 0.80 | 11 | 73% | -0.35 | [-0.88, +0.11] | 0.14 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.35 | [-1.01, +0.33] | 0.31 |

### NVDA (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1130.2% | +82.1% | -50.1% | +52.2% | 1.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.27 | [-0.79, +0.13] | 0.24 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.30 | [-0.96, +0.39] | 0.38 |
| MACD > signal | +127.2% | +21.7% | -54.6% | +34.5% | 0.74 | 41 | 51% | -0.67 | [-1.39, +0.03] | 0.07 |
| RSI 30/70 | +4.2% | +1.0% | -36.3% | +23.7% | 0.15 | 1 | 6% | -1.25 | [-2.20, -0.27] | 0.02 |
| Trailing stop 20% | +918.8% | +74.1% | -36.6% | +44.6% | 1.47 | 7 | 89% | +0.06 | [-0.40, +0.50] | 0.80 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.24 | [-1.15, +0.55] | 0.57 |

### MRVL (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +339.1% | +42.4% | -61.3% | +68.6% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.41 | [-0.84, -0.01] | 0.05 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.37 | [-1.00, +0.20] | 0.21 |
| MACD > signal | +194.5% | +29.4% | -62.5% | +50.7% | 0.75 | 42 | 52% | -0.10 | [-0.81, +0.60] | 0.78 |
| RSI 30/70 | +71.4% | +13.7% | -32.1% | +33.4% | 0.55 | 2 | 22% | -0.30 | [-1.19, +0.64] | 0.52 |
| Trailing stop 20% | +142.5% | +23.6% | -53.3% | +57.4% | 0.65 | 14 | 76% | -0.20 | [-0.72, +0.24] | 0.42 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.33 | [-1.19, +0.48] | 0.41 |

### GOOG (2022-10-11 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +193.8% | +29.4% | -35.0% | +32.0% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.7% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.02 | [-0.46, +0.51] | 0.95 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.22 | [-0.88, +0.44] | 0.52 |
| MACD > signal | +26.5% | +5.8% | -26.1% | +22.3% | 0.36 | 44 | 51% | -0.60 | [-1.26, +0.03] | 0.07 |
| RSI 30/70 | +51.4% | +10.4% | -19.5% | +17.7% | 0.65 | 4 | 25% | -0.32 | [-1.17, +0.64] | 0.49 |
| Trailing stop 20% | +66.9% | +13.0% | -40.4% | +29.3% | 0.56 | 6 | 90% | -0.40 | [-0.84, -0.02] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.02 | [-0.85, +0.82] | 0.96 |

### FSLR (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +18.7% | +4.2% | -60.0% | +55.4% | 0.35 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +10.8% | +2.5% | -51.1% | +41.2% | 0.26 | 4 | 56% | -0.09 | [-0.68, +0.53] | 0.74 |
| Close > 50-day SMA | +31.0% | +6.7% | -46.8% | +39.8% | 0.36 | 29 | 47% | +0.01 | [-0.58, +0.56] | 0.96 |
| MACD > signal | -60.2% | -19.8% | -74.1% | +41.0% | -0.33 | 48 | 51% | -0.68 | [-1.35, -0.04] | 0.04 |
| RSI 30/70 | +29.0% | +6.3% | -42.8% | +31.4% | 0.34 | 2 | 29% | -0.00 | [-0.91, +0.79] | 1.00 |
| Trailing stop 20% | -0.7% | -0.2% | -57.9% | +44.9% | 0.22 | 12 | 66% | -0.13 | [-0.68, +0.40] | 0.62 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.34 | [-1.25, +0.47] | 0.43 |

### ETN (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +163.1% | +26.0% | -34.5% | +34.7% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.38 | [-0.80, -0.01] | 0.06 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.34 | [-0.96, +0.31] | 0.29 |
| MACD > signal | +31.0% | +6.7% | -31.4% | +22.8% | 0.40 | 49 | 51% | -0.44 | [-1.14, +0.29] | 0.23 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.48 | [-1.50, +0.63] | 0.34 |
| Trailing stop 20% | +189.9% | +29.0% | -23.6% | +30.5% | 0.99 | 2 | 92% | +0.15 | [-0.10, +0.49] | 0.28 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.49 | [-1.32, +0.32] | 0.24 |

### TSLA (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +81.3% | +15.3% | -53.8% | +58.5% | 0.53 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -29.4% | -8.0% | -62.9% | +40.6% | -0.00 | 4 | 48% | -0.54 | [-1.38, +0.24] | 0.19 |
| Close > 50-day SMA | +39.8% | +8.3% | -41.1% | +38.9% | 0.40 | 43 | 53% | -0.13 | [-0.87, +0.66] | 0.74 |
| MACD > signal | +346.3% | +42.9% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.54 | [-0.14, +1.25] | 0.13 |
| RSI 30/70 | +57.0% | +11.4% | -52.7% | +41.5% | 0.47 | 4 | 45% | -0.07 | [-0.71, +0.62] | 0.85 |
| Trailing stop 20% | +41.3% | +8.6% | -47.9% | +46.5% | 0.41 | 11 | 73% | -0.12 | [-0.72, +0.47] | 0.68 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.09 | [-1.01, +0.92] | 0.85 |

### AMZN (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +141.9% | +23.5% | -32.2% | +34.0% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +40.5% | +8.5% | -41.4% | +28.4% | 0.43 | 2 | 76% | -0.36 | [-0.97, +0.19] | 0.21 |
| Close > 50-day SMA | +21.7% | +4.8% | -47.1% | +23.4% | 0.32 | 37 | 64% | -0.47 | [-1.16, +0.19] | 0.19 |
| MACD > signal | +1.4% | +0.3% | -27.4% | +23.0% | 0.13 | 51 | 50% | -0.66 | [-1.40, +0.04] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.05 | [-0.68, +0.75] | 0.91 |
| Trailing stop 20% | +94.8% | +17.3% | -29.6% | +30.3% | 0.68 | 3 | 88% | -0.11 | [-0.45, +0.23] | 0.48 |
| Volume breakout | +3.4% | +0.8% | -38.8% | +19.2% | 0.14 | 12 | 46% | -0.65 | [-1.53, +0.18] | 0.15 |

### IBM (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +176.2% | +27.5% | -37.5% | +32.1% | 0.92 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +72.5% | +13.9% | -28.7% | +22.8% | 0.69 | 2 | 72% | -0.23 | [-0.90, +0.44] | 0.51 |
| Close > 50-day SMA | +65.1% | +12.7% | -43.2% | +26.0% | 0.60 | 28 | 62% | -0.33 | [-0.79, +0.27] | 0.22 |
| MACD > signal | +150.5% | +24.5% | -43.1% | +24.6% | 1.02 | 29 | 52% | +0.10 | [-0.47, +0.85] | 0.77 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.42 | [-0.68, +1.32] | 0.41 |
| Trailing stop 20% | +109.7% | +19.3% | -45.9% | +30.9% | 0.73 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.09 |
| Volume breakout | +60.1% | +11.9% | -31.5% | +17.7% | 0.72 | 11 | 42% | -0.20 | [-1.14, +0.82] | 0.65 |

### GEV (2025-01-13 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +109.8% | +46.5% | -41.7% | +56.9% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +54.6% | -38.3% | +53.2% | 1.09 | 1 | 92% | +0.13 | [-0.19, +0.50] | 0.45 |
| Close > 50-day SMA | +74.0% | +33.0% | -34.6% | +42.6% | 0.89 | 15 | 60% | -0.07 | [-0.70, +0.59] | 0.82 |
| MACD > signal | +35.8% | +17.1% | -39.5% | +41.8% | 0.59 | 18 | 47% | -0.37 | [-1.24, +0.48] | 0.41 |
| RSI 30/70 | +24.4% | +11.9% | -41.7% | +37.5% | 0.49 | 1 | 35% | -0.47 | [-1.55, +0.68] | 0.37 |
| Trailing stop 20% | +40.1% | +19.0% | -47.5% | +48.7% | 0.60 | 5 | 82% | -0.36 | [-0.95, +0.20] | 0.21 |
| Volume breakout | +24.5% | +12.0% | -24.6% | +32.5% | 0.51 | 3 | 34% | -0.44 | [-1.69, +0.71] | 0.45 |

### CEG (2022-11-02 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +205.9% | +31.2% | -50.7% | +49.5% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.9% | -50.7% | +42.9% | 0.59 | 3 | 70% | -0.20 | [-0.64, +0.21] | 0.41 |
| Close > 50-day SMA | +133.2% | +22.8% | -43.6% | +36.9% | 0.74 | 49 | 56% | -0.06 | [-0.57, +0.46] | 0.84 |
| MACD > signal | +20.3% | +4.6% | -48.1% | +36.8% | 0.30 | 43 | 49% | -0.49 | [-1.15, +0.15] | 0.14 |
| RSI 30/70 | +107.3% | +19.4% | -31.6% | +33.1% | 0.70 | 3 | 39% | -0.10 | [-0.81, +0.65] | 0.81 |
| Trailing stop 20% | +98.8% | +18.2% | -58.4% | +44.1% | 0.60 | 9 | 84% | -0.20 | [-0.64, +0.21] | 0.33 |
| Volume breakout | +85.3% | +16.2% | -30.2% | +30.2% | 0.65 | 9 | 38% | -0.15 | [-0.83, +0.54] | 0.69 |

### VST (2022-10-11 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +631.8% | +60.9% | -48.8% | +52.5% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +501.6% | +53.6% | -48.8% | +43.6% | 1.21 | 3 | 66% | +0.03 | [-0.35, +0.48] | 0.86 |
| Close > 50-day SMA | +53.6% | +10.8% | -67.4% | +37.9% | 0.47 | 44 | 62% | -0.71 | [-1.35, -0.09] | 0.03 |
| MACD > signal | +92.1% | +16.9% | -49.9% | +37.6% | 0.61 | 47 | 52% | -0.57 | [-1.19, +0.11] | 0.09 |
| RSI 30/70 | +182.5% | +28.2% | -27.3% | +25.1% | 1.11 | 2 | 13% | -0.06 | [-0.95, +0.79] | 0.88 |
| Trailing stop 20% | +261.8% | +36.0% | -56.3% | +44.2% | 0.92 | 9 | 85% | -0.25 | [-0.73, +0.21] | 0.29 |
| Volume breakout | +278.5% | +37.5% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.00 | [-0.76, +0.76] | 1.00 |

### DELL (2022-10-11 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1021.2% | +78.2% | -59.6% | +60.3% | 1.25 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +428.5% | +48.9% | -52.7% | +53.7% | 1.00 | 3 | 71% | -0.25 | [-0.70, +0.20] | 0.25 |
| Close > 50-day SMA | +1326.9% | +88.8% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.23, +0.83] | 0.28 |
| MACD > signal | +194.4% | +29.5% | -57.7% | +44.2% | 0.79 | 45 | 53% | -0.46 | [-1.14, +0.21] | 0.21 |
| RSI 30/70 | +148.5% | +24.3% | -25.6% | +29.4% | 0.88 | 4 | 19% | -0.37 | [-1.36, +0.55] | 0.45 |
| Trailing stop 20% | +1103.0% | +81.2% | -55.9% | +51.1% | 1.41 | 7 | 79% | +0.16 | [-0.27, +0.65] | 0.46 |
| Volume breakout | +378.1% | +45.4% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.18 | [-0.84, +0.46] | 0.57 |

### TSM (2022-10-11 to 2026-12-23)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +481.1% | +52.2% | -36.8% | +40.5% | 1.24 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.53 | [-1.02, -0.11] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.28 | [-0.84, +0.25] | 0.32 |
| MACD > signal | +125.4% | +21.4% | -32.1% | +28.6% | 0.82 | 45 | 50% | -0.42 | [-1.02, +0.22] | 0.18 |
| RSI 30/70 | +46.4% | +9.5% | -23.0% | +19.7% | 0.56 | 3 | 14% | -0.68 | [-1.54, +0.22] | 0.12 |
| Trailing stop 20% | +366.6% | +44.5% | -30.6% | +36.7% | 1.19 | 5 | 90% | -0.05 | [-0.44, +0.31] | 0.75 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.59 | [-1.35, +0.16] | 0.11 |

### BE (2022-10-11 to 2026-12-22)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1141.9% | +82.6% | -66.5% | +91.7% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +531.3% | +55.4% | -67.6% | +76.3% | 0.95 | 5 | 61% | -0.14 | [-0.76, +0.40] | 0.63 |
| Close > 50-day SMA | +359.7% | +44.0% | -49.4% | +69.6% | 0.85 | 31 | 51% | -0.25 | [-0.77, +0.26] | 0.33 |
| MACD > signal | +115.6% | +20.2% | -60.0% | +66.3% | 0.59 | 43 | 52% | -0.51 | [-1.28, +0.12] | 0.15 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.1% | 0.69 | 4 | 48% | -0.41 | [-1.31, +0.42] | 0.34 |
| Trailing stop 20% | +201.4% | +30.2% | -60.6% | +74.9% | 0.71 | 19 | 62% | -0.39 | [-0.88, +0.14] | 0.14 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.11, +0.32] | 0.34 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 116 trading days of history, needs 452); SPCX (only 134 trading days of history, needs 452).

### ALAB

Walk-forward test on 241 unseen days (2026-01-07 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.526 | 0.464 | 0.25 | 0.755 | 0.756 |
| Logistic regression | 0.494 | 0.519 | 0.799 | 0.499 | 0.257 | 0.3 | 0.756 |
| Gradient boosting | 0.494 | 0.519 | 0.799 | 0.487 | 0.276 | 0.641 | 0.756 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 673.2 | 0.0 |  |  |
| Ridge regression | 683.9 | -0.032 | 0.481 | 0.842 |
| Gradient boosting | 702.2 | -0.0878 | 0.461 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.6%
  P(up) | Gradient boosting        77.7%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.94%
  80% range low                    -11.28%
  80% range high                   +10.59%
  daily volatility                 +8.60%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.799, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.527 | 0.585 | 0.489 | 0.25 | 1.169 | 1.064 |
| Logistic regression | 0.495 | 0.527 | 0.943 | 0.476 | 0.259 | 0.818 | 1.064 |
| Gradient boosting | 0.513 | 0.527 | 0.766 | 0.505 | 0.265 | 0.897 | 1.064 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 425.1 | 0.0 |  |  |
| Ridge regression | 428.2 | -0.0148 | 0.493 | 0.763 |
| Gradient boosting | 433.5 | -0.0401 | 0.476 | 0.957 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.8%
  P(up) | Gradient boosting        61.8%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.55%
  80% range low                    -6.58%
  80% range high                   +8.23%
  daily volatility                 +5.74%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.763, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.512 | 0.252 | 0.271 | 0.271 |
| Logistic regression | 0.504 | 0.511 | 0.65 | 0.506 | 0.259 | 0.282 | 0.271 |
| Gradient boosting | 0.525 | 0.511 | 0.261 | 0.497 | 0.269 | 0.424 | 0.271 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 317.3 | 0.0 |  |  |
| Ridge regression | 320.2 | -0.018 | 0.493 | 0.703 |
| Gradient boosting | 323.9 | -0.0418 | 0.533 | 0.804 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.9%
  P(up) | Gradient boosting        60.9%
  P(up) | historical base rate     53.6%
  expected return (ridge)          -1.06%
  80% range low                    -6.60%
  80% range high                   +4.81%
  daily volatility                 +4.50%
```

Best out-of-sample AUC **0.506**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.467 | 0.249 | 0.83 | 0.83 |
| Logistic regression | 0.533 | 0.536 | 0.585 | 0.545 | 0.252 | 0.716 | 0.83 |
| Gradient boosting | 0.522 | 0.536 | 0.766 | 0.551 | 0.259 | 0.228 | 0.83 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.5 | 0.0 |  |  |
| Ridge regression | 501.4 | -0.0159 | 0.549 | 0.792 |
| Gradient boosting | 512.9 | -0.0631 | 0.476 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      39.5%
  P(up) | Gradient boosting        51.6%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.23%
  80% range low                    -6.19%
  80% range high                   +7.08%
  daily volatility                 +5.16%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.585, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 549 unseen days (2024-10-14 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.503 | 0.251 | 0.929 | 0.93 |
| Logistic regression | 0.537 | 0.51 | 0.108 | 0.537 | 0.254 | 0.36 | 0.93 |
| Gradient boosting | 0.503 | 0.51 | 0.65 | 0.532 | 0.262 | 0.168 | 0.93 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.5 | 0.0 |  |  |
| Ridge regression | 210.2 | -0.0259 | 0.499 | 0.974 |
| Gradient boosting | 213.7 | -0.0605 | 0.523 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.6%
  P(up) | Gradient boosting        23.8%
  P(up) | historical base rate     53.2%
  expected return (ridge)          -0.11%
  80% range low                    -3.59%
  80% range high                   +3.49%
  daily volatility                 +2.76%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.467 | 0.25 |  | 0.022 |
| Logistic regression | 0.536 | 0.515 | 0.163 | 0.549 | 0.249 | 0.182 | 0.022 |
| Gradient boosting | 0.5 | 0.515 | 0.766 | 0.521 | 0.262 | -0.509 | 0.022 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 361.4 | 0.0 |  |  |
| Ridge regression | 361.6 | -0.0011 | 0.511 | 0.534 |
| Gradient boosting | 369.5 | -0.0454 | 0.536 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.8%
  P(up) | Gradient boosting        49.7%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -0.14%
  80% range low                    -3.26%
  80% range high                   +3.09%
  daily volatility                 +2.48%
```

Best out-of-sample AUC **0.549**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.457 | 0.251 | 0.202 | 0.202 |
| Logistic regression | 0.52 | 0.52 | 0.517 | 0.534 | 0.254 | 0.291 | 0.202 |
| Gradient boosting | 0.535 | 0.52 | 0.261 | 0.544 | 0.259 | 0.288 | 0.202 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.5 | 0.0 |  |  |
| Ridge regression | 257.5 | -0.0077 | 0.515 | 0.651 |
| Gradient boosting | 263.4 | -0.0544 | 0.505 | 0.973 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.8%
  P(up) | Gradient boosting        58.1%
  P(up) | historical base rate     54.3%
  expected return (ridge)          -0.12%
  80% range low                    -4.05%
  80% range high                   +3.98%
  daily volatility                 +3.13%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.459 | 0.25 | 0.745 | 0.746 |
| Logistic regression | 0.509 | 0.504 | 0.416 | 0.497 | 0.255 | 0.959 | 0.746 |
| Gradient boosting | 0.52 | 0.504 | 0.234 | 0.536 | 0.262 | 0.676 | 0.746 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.8 | 0.0 |  |  |
| Ridge regression | 376.9 | -0.0279 | 0.498 | 0.974 |
| Gradient boosting | 379.3 | -0.0407 | 0.507 | 0.971 |

Forecast for the next session:

```
  P(up) | Logistic regression      45.5%
  P(up) | Gradient boosting        40.6%
  P(up) | historical base rate     51.1%
  expected return (ridge)          -0.33%
  80% range low                    -4.69%
  80% range high                   +4.24%
  daily volatility                 +3.49%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.455 | 0.25 | 0.67 | 0.671 |
| Logistic regression | 0.529 | 0.518 | 0.32 | 0.542 | 0.251 | 0.726 | 0.671 |
| Gradient boosting | 0.533 | 0.518 | 0.261 | 0.529 | 0.264 | 0.686 | 0.671 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.5 | -0.0243 | 0.531 | 0.924 |
| Gradient boosting | 226.1 | -0.1073 | 0.516 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.9%
  P(up) | Gradient boosting        52.7%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -0.09%
  80% range low                    -2.47%
  80% range high                   +2.34%
  daily volatility                 +1.88%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.475 | 0.25 | 0.474 | 0.475 |
| Logistic regression | 0.533 | 0.535 | 0.551 | 0.508 | 0.252 | 0.577 | 0.475 |
| Gradient boosting | 0.513 | 0.535 | 0.857 | 0.534 | 0.259 | 0.489 | 0.475 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.6 | 0.0 |  |  |
| Ridge regression | 261.8 | -0.0174 | 0.538 | 0.887 |
| Gradient boosting | 261.9 | -0.0178 | 0.535 | 0.84 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        71.7%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.58%
  80% range low                    -3.94%
  80% range high                   +2.90%
  daily volatility                 +2.68%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.551, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 236 unseen days (2026-01-14 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.527 | 0.46 | 0.249 | 0.694 | 0.695 |
| Logistic regression | 0.504 | 0.538 | 0.866 | 0.511 | 0.257 | 0.386 | 0.695 |
| Gradient boosting | 0.534 | 0.538 | 0.578 | 0.531 | 0.268 | 1.092 | 0.695 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 349.7 | 0.0 |  |  |
| Ridge regression | 359.5 | -0.0566 | 0.538 | 0.903 |
| Gradient boosting | 364.5 | -0.0866 | 0.517 | 0.945 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.0%
  P(up) | Gradient boosting        22.2%
  P(up) | historical base rate     54.5%
  expected return (ridge)          -0.59%
  80% range low                    -6.11%
  80% range high                   +5.24%
  daily volatility                 +4.45%
```

Best out-of-sample AUC **0.531**; smallest p-value against a naive baseline 0.578, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 533 unseen days (2024-11-05 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.489 | 0.251 | 0.441 | 0.441 |
| Logistic regression | 0.471 | 0.505 | 0.946 | 0.491 | 0.261 | -0.016 | 0.441 |
| Gradient boosting | 0.48 | 0.505 | 0.879 | 0.472 | 0.274 | -0.001 | 0.441 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.8 | -0.0455 | 0.473 | 0.986 |
| Gradient boosting | 360.9 | -0.0522 | 0.51 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.1%
  P(up) | Gradient boosting        40.5%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.22%
  80% range low                    -4.60%
  80% range high                   +4.36%
  daily volatility                 +3.50%
```

Best out-of-sample AUC **0.491**; smallest p-value against a naive baseline 0.879, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 549 unseen days (2024-10-14 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.483 | 0.251 | 0.405 | 0.406 |
| Logistic regression | 0.492 | 0.508 | 0.791 | 0.488 | 0.258 | 0.815 | 0.406 |
| Gradient boosting | 0.517 | 0.508 | 0.351 | 0.534 | 0.266 | 1.044 | 0.406 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.2 | 0.0 |  |  |
| Ridge regression | 389.7 | -0.0131 | 0.501 | 0.725 |
| Gradient boosting | 398.5 | -0.0597 | 0.508 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.3%
  P(up) | Gradient boosting        54.7%
  P(up) | historical base rate     53.2%
  expected return (ridge)          -1.11%
  80% range low                    -5.04%
  80% range high                   +3.00%
  daily volatility                 +3.17%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 549 unseen days (2024-10-14 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.514 | 0.514 | 0.517 | 0.464 | 0.25 | 1.019 | 1.02 |
| Logistic regression | 0.497 | 0.514 | 0.791 | 0.51 | 0.255 | -0.077 | 1.02 |
| Gradient boosting | 0.517 | 0.514 | 0.449 | 0.513 | 0.266 | 0.244 | 1.02 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.3 | 0.0 |  |  |
| Ridge regression | 437.8 | -0.0303 | 0.499 | 0.984 |
| Gradient boosting | 446.9 | -0.0739 | 0.546 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.5%
  P(up) | Gradient boosting        55.5%
  P(up) | historical base rate     52.0%
  expected return (ridge)          -0.35%
  80% range low                    -8.86%
  80% range high                   +8.97%
  daily volatility                 +6.97%
```

Best out-of-sample AUC **0.513**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-14 to 2026-12-22).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.524 | 0.517 | 0.464 | 0.25 | 0.871 | 0.871 |
| Logistic regression | 0.536 | 0.524 | 0.29 | 0.533 | 0.251 | 0.867 | 0.871 |
| Gradient boosting | 0.516 | 0.524 | 0.65 | 0.53 | 0.258 | 1.018 | 0.871 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.7 | 0.0 |  |  |
| Ridge regression | 277.6 | 0.0005 | 0.515 | 0.493 |
| Gradient boosting | 285.4 | -0.0564 | 0.5 | 0.968 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.5%
  P(up) | Gradient boosting        35.5%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.16%
  80% range low                    -4.09%
  80% range high                   +4.60%
  daily volatility                 +3.38%
```

Best out-of-sample AUC **0.533**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 549 unseen days (2024-10-14 to 2026-12-21).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.477 | 0.514 | 0.96 | 0.467 | 0.251 | 0.012 | 1.77 |
| Logistic regression | 0.49 | 0.514 | 0.875 | 0.466 | 0.266 | 1.268 | 1.77 |
| Gradient boosting | 0.53 | 0.514 | 0.234 | 0.492 | 0.267 | 1.86 | 1.77 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.5 | 0.0 |  |  |
| Ridge regression | 690.1 | -0.0529 | 0.468 | 0.999 |
| Gradient boosting | 687.3 | -0.0445 | 0.488 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.4%
  P(up) | Gradient boosting        41.9%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +1.13%
  80% range low                    -8.50%
  80% range high                   +11.79%
  daily volatility                 +7.81%
```

Best out-of-sample AUC **0.492**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.85 | True | 93.59 | +39.2% | +17.7% | +17.5% | -5.4% | 26.5 | 92.08 | 97.24 | 89.06 | -3.3% | 108 | 9945.0 | 326.0 |  |
| V | 2 | +0.79 | True | 440.76 | +17.2% | +33.8% | +22.6% | +0.0% | 25.7 | 430.07 | 441.64 | 414.55 | -3.6% | 23 | 9892.0 | 357.0 |  |
| AAPL | 3 | +0.75 | True | 342.43 | +29.3% | +24.7% | +22.1% | -4.5% | 32.4 | 335.55 | 359.26 | 321.8 | -4.1% | 29 | 9731.0 | 399.0 |  |
| LLY | 4 | +0.74 | True | 1329.23 | +27.5% | +18.2% | +29.6% | -7.9% | 26.1 | 1296.06 | 1431.4 | 1229.71 | -5.1% | 7 | 9072.0 | 464.0 |  |
| XOM | 5 | +0.71 | True | 159.18 | +36.3% | +17.2% | +27.6% | -14.5% | 13.1 | 157.66 | 163.64 | 150.66 | -4.4% | 63 | 9933.0 | 442.0 |  |
| PG | 6 | +0.68 | True | 175.13 | +22.3% | +19.6% | +20.2% | -1.1% | 23.5 | 173.96 | 177.43 | 168.71 | -3.0% | 57 | 9916.0 | 299.0 |  |
| COST | 7 | +0.54 | True | 1046.57 | +29.9% | +14.5% | +20.3% | -5.3% | 41.8 | 1034.27 | 1107.25 | 997.49 | -3.6% | 9 | 9308.0 | 331.0 |  |
| JNJ | 8 | +0.54 | True | 256.17 | +32.4% | +5.7% | +25.9% | -9.9% | 22.8 | 250.69 | 276.06 | 239.74 | -4.4% | 39 | 9777.0 | 427.0 |  |
| AMD | 9 | +0.53 | True | 487.62 | +111.0% | -8.4% | +96.6% | -24.9% | 27.6 | 487.24 | 513.87 | 417.25 | -14.4% | 14 | 6821.0 | 980.0 |  |
| MSFT | 10 | +0.46 | True | 460.21 | +2.4% | +30.9% | +33.0% | -17.0% | 19.0 | 457.8 | 493.84 | 429.58 | -6.2% | 21 | 9614.0 | 593.0 |  |
| AMT | 11 | +0.42 | True | 201.18 | +8.2% | +20.5% | +30.1% | +0.0% | 28.8 | 190.21 | 201.58 | 182.44 | -4.1% | 52 | 9891.0 | 404.0 |  |
| LIN | 12 | +0.38 | True | 504.70 | +23.3% | -2.8% | +17.8% | -7.1% | 25.8 | 496.2 | 532.04 | 479.2 | -3.4% | 20 | 9924.0 | 340.0 |  |
| AMZN | 13 | +0.35 | True | 273.24 | +11.8% | +20.4% | +35.5% | -3.8% | 25.0 | 258.2 | 273.79 | 243.07 | -5.9% | 38 | 9812.0 | 575.0 |  |
| GE | 14 | -0.01 | True | 356.07 | +2.6% | -3.9% | +35.7% | -6.5% | 38.2 | 336.55 | 356.78 | 317.11 | -5.8% | 29 | 9760.0 | 564.0 |  |
| AVGO | 15 | -0.04 | True | 399.65 | -7.7% | +5.9% | +63.6% | -16.6% | 13.0 | 345.49 | 400.59 | 308.46 | -10.7% | 27 | 9328.0 | 1000.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 116 trading days of history, needs 252); SPCX (only 134 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.2 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.2 | 5.6 | 6.3 | 4.5 | 0.2 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.2 | 6.7 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.9 | 3.7 | 2.1 | 4.3 | 4.5 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.4 | 0.6 | 3.9 | 4.6 | 4.5 | 0.8 |
| ETN | 4.5 | 4.1 | 2.1 | 2.0 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.1 | 0.0 | 4.5 | 5.9 | 4.5 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.6 | 2.1 | 4.2 | 4.5 | 6.6 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 3.0 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.3 |
| CEG | 4.5 | 3.7 | 2.3 | 1.3 | 4.2 | 5.3 | 4.5 | 1.6 |
| VST | 4.5 | 3.5 | 2.1 | 0.1 | 5.0 | 5.8 | 4.5 | 0.1 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.2 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.9 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.4 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.3 | 8.0 | 1.3 | 3.9 | 4.5 | 9.4 |
| XOM | 4.5 | 6.4 | 14.1 | 17.6 | -0.5 | -0.9 | 4.5 | 20.6 |
| UNH | 4.5 | 5.0 | 5.7 | 3.7 | 0.5 | 1.4 | 4.5 | 4.3 |
| COST | 4.5 | 8.3 | 16.3 | 17.9 | -0.7 | -1.1 | 4.5 | 20.9 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.2 | 4.8 | 1.8 | 4.2 | 4.5 | 5.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.82 | 12.4% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.82 | 7.5% | TSM |
| Risk parity | 12.7% | 2.69 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.81 | 7.09 | 20.9% | COST |

Concentration warnings:

- ALAB and MRVL have correlation 0.70: they tend to fall together
- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.73: they tend to fall together
- ETN and GEV have correlation 0.76: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-22):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +54.9% | +30.2% | 1.60 | -24.5% |
| Inverse volatility | +37.6% | +21.6% | 1.59 | -16.3% |
| Risk parity | +29.0% | +16.5% | 1.62 | -11.4% |
| Minimum variance | +11.8% | +10.3% | 1.13 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,147 stock-days (18 watchlist stocks, 2021-12-28 to 2026-12-23), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 847 | -5.3% | +0.32% | 50% |
| down 1-3% | 2946 | -1.7% | +0.05% | 52% |
| within 1% | 10953 | +0.0% | +0.02% | 51% |
| up 1-3% | 3417 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-23 to 2026-12-22 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +38.5% a year (worst drawdown -38.3%) against +30.6% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.18 (95% block-bootstrap CI [-0.03, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +30.6% | 35.6% | 0.93 | -46.4% |
| Board on the pre-market price | +38.5% | 35.1% | 1.10 | -38.3% |
| Equal-weight watchlist | +43.0% | 35.8% | 1.18 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
