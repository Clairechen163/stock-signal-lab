# stocklab report
Generated 2026-12-12 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-11 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | 275.30 | -1.1% | +10.9% | 5/18 | 1/15 | 251.95 | 286.76 | 231.80 | buy rank 5/18; +14% vs 200-day average; RSI rollover |
| AMZN | WATCH | 252.39 | +1.0% | -5.2% | 2/18 | 3/15 | 243.71 | 268.28 | 226.34 | +2% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | WATCH* | 144.76 | +4.0% | +3.6% | 4/18 | 2/10 | 143.64 | 145.05 | 127.93 | +1% vs 50-day average; distribution days, 20%+ off high (provisional: 127 days of history) |
| SKHY | AVOID* | 128.85 | +3.4% | -9.4% | 15/18 | 3/10 |  |  |  | -8% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 109 days of history) |
| AMD | REDUCE | 420.28 | +3.1% | -24.0% | 1/18 | 7/15 |  |  |  | -6% vs 200-day average; below 50-day, below 200-day, MACD bearish, 20%+ off high, below chandelier stop |
| DELL | REDUCE | 300.80 | -8.8% | -19.5% | 3/18 | 8/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, distribution days, high-volume breakdown, 20%+ off high, volatility spike |
| VST | REDUCE | 125.45 | -4.7% | -6.0% | 12/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 148.86 | +2.5% | -11.8% | 13/18 | 8/15 |  |  |  | -23% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 187.07 | +4.2% | -19.0% | 17/18 | 7/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSM | SELL | 330.97 | +2.1% | -19.7% | 6/18 | 11/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| TSLA | SELL | 349.17 | +0.4% | -10.7% | 7/18 | 9/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | SELL | 320.37 | +0.1% | -11.2% | 8/18 | 9/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| CEG | SELL | 225.93 | -3.1% | -17.6% | 9/18 | 12/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, high-volume breakdown, 20%+ off high, below chandelier stop |
| GOOG | SELL | 264.80 | -1.3% | -8.8% | 10/18 | 9/15 |  |  |  | -20% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| BE | SELL | 175.94 | -2.4% | -16.0% | 11/18 | 9/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| GEV | SELL | 684.93 | -1.0% | -15.3% | 14/18 | 10/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 127.53 | +1.6% | -26.5% | 16/18 | 11/15 |  |  |  | -36% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 144.56 | +2.7% | -18.8% | 18/18 | 9/15 |  |  |  | -30% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-09 to 2026-12-11): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +31.8% | 34.6% | 0.97 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +42.2% | 35.1% | 1.18 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.8% | 17.4% | 0.78 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.21, 95% block-bootstrap CI [-0.65, +0.21].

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
ALAB  REDUCE  (score 7/15, close 187.07 on 2026-12-11)
  RSI 43 | -61.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                263.05  (price is below, -28.9%)
    50-day SMA                 249.65  (price is below, -25.1%)
    Chandelier stop            175.67  (price is above, +6.5%)
```

```
AMD  REDUCE  (score 7/15, close 420.28 on 2026-12-11)
  RSI 43 | -35.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 511.69  (price is below, -17.9%)
    Chandelier stop            482.89  (price is below, -13.0%)
    200-day SMA                445.81  (price is below, -5.7%)
```

```
NVDA  EXIT  (score 11/15, close 127.53 on 2026-12-11)
  RSI 33 | -46.6% from 52-week high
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
    200-day SMA                199.70  (price is below, -36.1%)
    50-day SMA                 184.58  (price is below, -30.9%)
    Chandelier stop            147.04  (price is below, -13.3%)
```

```
MRVL  REDUCE  (score 8/15, close 148.86 on 2026-12-11)
  RSI 45 | -52.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                193.23  (price is below, -23.0%)
    50-day SMA                 191.28  (price is below, -22.2%)
    Chandelier stop            135.47  (price is above, +9.9%)
```

```
GOOG  EXIT  (score 9/15, close 264.80 on 2026-12-11)
  RSI 36 | -33.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                332.16  (price is below, -20.3%)
    50-day SMA                 301.89  (price is below, -12.3%)
    Chandelier stop            271.43  (price is below, -2.4%)
```

```
FSLR  EXIT  (score 9/15, close 144.56 on 2026-12-11)
  RSI 39 | -54.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                205.59  (price is below, -29.7%)
    50-day SMA                 167.68  (price is below, -13.8%)
    Chandelier stop            159.64  (price is below, -9.4%)
```

```
SKHY  WATCH  (score 3/10, close 128.85 on 2026-12-11)
  RSI 49 | -35.1% from high since listing
  Only 109 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 140.59  (price is below, -8.3%)
    Chandelier stop            117.27  (price is above, +9.9%)
```

```
ETN  EXIT  (score 9/15, close 320.37 on 2026-12-11)
  RSI 41 | -30.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                391.96  (price is below, -18.3%)
    50-day SMA                 366.51  (price is below, -12.6%)
    Chandelier stop            323.21  (price is below, -0.9%)
```

```
TSLA  EXIT  (score 9/15, close 349.17 on 2026-12-11)
  RSI 39 | -28.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 382.03  (price is below, -8.6%)
    200-day SMA                379.81  (price is below, -8.1%)
    Chandelier stop            373.69  (price is below, -6.6%)
```

```
SPCX  WATCH  (score 2/10, close 144.76 on 2026-12-11)
  RSI 56 | -31.5% from high since listing
  Only 127 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 143.64  (price is above, +0.8%)
    Chandelier stop            124.04  (price is above, +16.7%)
```

```
AMZN  WATCH  (score 3/15, close 252.39 on 2026-12-11)
  RSI 47 | -11.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.49  (price is below, -1.6%)
    Chandelier stop            248.82  (price is above, +1.4%)
    200-day SMA                248.63  (price is above, +1.5%)
```

```
IBM  HOLD  (score 1/15, close 275.30 on 2026-12-11)
  RSI 64 | -15.2% from 52-week high
  Triggered:
    - [momentum] RSI was overbought (>70) in the last 5 days and has dropped below 65 (+1)
  Levels to watch:
    Chandelier stop            260.12  (price is above, +5.8%)
    50-day SMA                 244.54  (price is above, +12.6%)
    200-day SMA                242.05  (price is above, +13.7%)
```

```
GEV  EXIT  (score 10/15, close 684.93 on 2026-12-11)
  RSI 37 | -41.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                946.04  (price is below, -27.6%)
    50-day SMA                 841.16  (price is below, -18.6%)
    Chandelier stop            731.44  (price is below, -6.4%)
```

```
CEG  EXIT  (score 12/15, close 225.93 on 2026-12-11)
  RSI 37 | -40.0% from 52-week high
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
    200-day SMA                274.21  (price is below, -17.6%)
    50-day SMA                 261.30  (price is below, -13.5%)
    Chandelier stop            249.02  (price is below, -9.3%)
```

```
VST  REDUCE  (score 7/15, close 125.45 on 2026-12-11)
  RSI 45 | -30.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                148.30  (price is below, -15.4%)
    50-day SMA                 137.48  (price is below, -8.8%)
    Chandelier stop            118.52  (price is above, +5.9%)
```

```
DELL  REDUCE  (score 8/15, close 300.80 on 2026-12-11)
  RSI 40 | -48.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [volume] Down day closing below the 50-day average on 1.5x+ average volume (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 409.75  (price is below, -26.6%)
    200-day SMA                362.45  (price is below, -17.0%)
    Chandelier stop            292.94  (price is above, +2.7%)
```

```
TSM  EXIT  (score 11/15, close 330.97 on 2026-12-11)
  RSI 40 | -31.7% from 52-week high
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
    200-day SMA                400.11  (price is below, -17.3%)
    50-day SMA                 395.90  (price is below, -16.4%)
    Chandelier stop            361.82  (price is below, -8.5%)
```

```
BE  EXIT  (score 9/15, close 175.94 on 2026-12-11)
  RSI 44 | -49.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                226.40  (price is below, -22.3%)
    50-day SMA                 210.84  (price is below, -16.6%)
    Chandelier stop            176.28  (price is below, -0.2%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1084 | +0.46% | +0.69% | -0.22% | 0.110 | 0.607 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1072 | +2.33% | +3.05% | -0.72% | 0.042 | 0.467 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1020 | +8.14% | +9.97% | -1.82% | 0.011 | 0.379 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 533 | +0.72% | +0.63% | +0.09% | 0.627 | 1.000 | 37% | 36% | no edge |
| below_sma200 | 21d | 521 | +1.72% | +2.79% | -1.07% | 0.029 | 0.467 | 37% | 36% | weak (not significant) |
| below_sma200 | 63d | 486 | +9.06% | +8.86% | +0.20% | 0.569 | 1.000 | 37% | 36% | no edge |
| death_cross | 5d | 158 | +1.15% | +0.69% | +0.47% | 0.829 | 1.000 | 35% | 36% | no edge |
| death_cross | 21d | 152 | +3.06% | +2.91% | +0.15% | 0.577 | 1.000 | 35% | 36% | no edge |
| death_cross | 63d | 139 | +14.24% | +9.46% | +4.78% | 0.978 | 1.000 | 35% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.78% | -0.36% | 0.097 | 0.607 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.43% | -0.33% | 0.286 | 0.936 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.30% | -0.47% | 0.347 | 0.954 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.76% | +1.07% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.32% | +0.35% | 0.746 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.19% | -0.85% | 0.217 | 0.858 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1633 | +0.98% | +0.73% | +0.26% | 0.955 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 21d | 1601 | +3.42% | +3.17% | +0.24% | 0.767 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 63d | 1541 | +10.72% | +10.52% | +0.20% | 0.619 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 5d | 1064 | +0.87% | +0.72% | +0.15% | 0.805 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1055 | +2.56% | +3.18% | -0.62% | 0.068 | 0.561 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1012 | +9.96% | +10.59% | -0.63% | 0.234 | 0.858 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 776 | +1.24% | +0.70% | +0.55% | 0.992 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 746 | +3.47% | +3.03% | +0.43% | 0.808 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 692 | +12.40% | +9.91% | +2.49% | 0.991 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.82% | +0.82% | +1.00% | 0.995 | 1.000 | 50% | 36% | no edge |
| drawdown_20 | 21d | 404 | +2.90% | +3.71% | -0.81% | 0.156 | 0.737 | 50% | 36% | weak (not significant) |
| drawdown_20 | 63d | 381 | +13.14% | +12.56% | +0.58% | 0.647 | 1.000 | 50% | 36% | no edge |
| volatility_spike | 5d | 359 | +0.99% | +0.75% | +0.24% | 0.759 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.95% | +3.35% | -0.39% | 0.312 | 0.936 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.06% | -0.31% | 0.439 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1366 | +0.99% | +0.72% | +0.27% | 0.943 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 21d | 1338 | +3.52% | +3.19% | +0.33% | 0.814 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1286 | +11.41% | +10.56% | +0.85% | 0.872 | 1.000 | 37% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 109 trading days of history, needs 452); SPCX (only 127 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +30.2% | +14.6% | -63.2% | +99.1% | 0.63 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -47.0% | -74.0% | +90.1% | -0.25 | 3 | 76% | -0.88 | [-1.74, -0.20] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.4% | 0.40 | 10 | 49% | -0.23 | [-1.35, +0.75] | 0.66 |
| MACD > signal | +20.0% | +9.9% | -70.4% | +68.5% | 0.48 | 23 | 51% | -0.16 | [-1.30, +0.97] | 0.79 |
| RSI 30/70 | -4.1% | -2.1% | -50.3% | +46.0% | 0.18 | 1 | 20% | -0.45 | [-1.95, +1.03] | 0.54 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.3% | 0.26 | 10 | 53% | -0.37 | [-1.48, +0.65] | 0.48 |
| Volume breakout | +91.8% | +40.1% | -55.7% | +61.8% | 0.85 | 4 | 39% | +0.22 | [-0.95, +1.30] | 0.69 |

### AMD (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +554.9% | +56.6% | -63.0% | +59.5% | 1.05 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +294.0% | +38.7% | -39.1% | +50.7% | 0.90 | 1 | 67% | -0.15 | [-0.66, +0.31] | 0.52 |
| Close > 50-day SMA | +147.4% | +24.1% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.34 | [-0.91, +0.17] | 0.20 |
| MACD > signal | +242.7% | +34.2% | -42.4% | +42.8% | 0.90 | 41 | 51% | -0.15 | [-0.72, +0.39] | 0.60 |
| RSI 30/70 | +29.1% | +6.3% | -54.7% | +35.0% | 0.35 | 3 | 35% | -0.70 | [-1.61, +0.23] | 0.15 |
| Trailing stop 20% | +204.7% | +30.5% | -58.9% | +51.6% | 0.77 | 11 | 73% | -0.28 | [-0.76, +0.17] | 0.23 |
| Volume breakout | +161.9% | +25.8% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.25 | [-0.92, +0.45] | 0.46 |

### NVDA (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +948.5% | +75.2% | -47.5% | +51.9% | 1.33 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.20 | [-0.66, +0.22] | 0.36 |
| Close > 50-day SMA | +346.8% | +42.9% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.23 | [-0.89, +0.41] | 0.52 |
| MACD > signal | +114.5% | +20.0% | -53.5% | +34.8% | 0.70 | 41 | 52% | -0.64 | [-1.39, +0.04] | 0.08 |
| RSI 30/70 | -5.6% | -1.4% | -33.1% | +22.6% | 0.04 | 1 | 5% | -1.29 | [-2.34, -0.23] | 0.02 |
| Trailing stop 20% | +858.8% | +71.5% | -36.6% | +44.9% | 1.42 | 7 | 90% | +0.09 | [-0.35, +0.53] | 0.70 |
| Volume breakout | +211.5% | +31.1% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.17 | [-1.06, +0.63] | 0.68 |

### MRVL (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +252.3% | +35.1% | -61.3% | +68.6% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +44.9% | +9.2% | -65.2% | +59.3% | 0.44 | 2 | 70% | -0.33 | [-0.78, +0.11] | 0.12 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 57% | -0.29 | [-0.90, +0.26] | 0.34 |
| MACD > signal | +115.1% | +20.1% | -62.5% | +50.6% | 0.61 | 43 | 52% | -0.17 | [-0.86, +0.52] | 0.66 |
| RSI 30/70 | +55.0% | +11.0% | -32.1% | +32.5% | 0.48 | 2 | 21% | -0.29 | [-1.18, +0.63] | 0.56 |
| Trailing stop 20% | +94.0% | +17.1% | -53.3% | +56.8% | 0.56 | 15 | 75% | -0.22 | [-0.73, +0.28] | 0.38 |
| Volume breakout | +76.0% | +14.4% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.25 | [-1.13, +0.57] | 0.53 |

### GOOG (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +172.6% | +27.0% | -33.8% | +32.0% | 0.91 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.07 | [-0.45, +0.54] | 0.75 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.16 | [-0.86, +0.49] | 0.63 |
| MACD > signal | +24.5% | +5.4% | -25.4% | +22.3% | 0.35 | 43 | 51% | -0.56 | [-1.23, +0.10] | 0.10 |
| RSI 30/70 | +22.4% | +4.9% | -20.4% | +19.0% | 0.35 | 4 | 27% | -0.56 | [-1.33, +0.32] | 0.18 |
| Trailing stop 20% | +67.3% | +13.1% | -40.4% | +29.4% | 0.56 | 6 | 90% | -0.34 | [-0.80, +0.06] | 0.12 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.07 | [-0.72, +0.87] | 0.87 |

### FSLR (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +10.4% | +2.4% | -60.0% | +55.4% | 0.31 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +7.4% | +1.7% | -51.1% | +41.4% | 0.24 | 4 | 57% | -0.07 | [-0.71, +0.54] | 0.82 |
| Close > 50-day SMA | +26.9% | +5.9% | -46.8% | +40.0% | 0.34 | 29 | 48% | +0.02 | [-0.55, +0.57] | 0.93 |
| MACD > signal | -61.8% | -20.5% | -74.1% | +40.8% | -0.36 | 48 | 50% | -0.67 | [-1.39, -0.04] | 0.05 |
| RSI 30/70 | +23.7% | +5.2% | -42.8% | +31.2% | 0.31 | 2 | 29% | -0.00 | [-0.92, +0.73] | 1.00 |
| Trailing stop 20% | -3.8% | -0.9% | -57.9% | +45.1% | 0.20 | 12 | 67% | -0.11 | [-0.63, +0.34] | 0.69 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.31 | [-1.12, +0.47] | 0.46 |

### ETN (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +153.4% | +24.8% | -34.5% | +34.7% | 0.81 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.6% | 0.46 | 3 | 84% | -0.36 | [-0.77, +0.02] | 0.07 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 64% | -0.37 | [-0.98, +0.30] | 0.24 |
| MACD > signal | +24.7% | +5.4% | -28.4% | +22.7% | 0.35 | 48 | 51% | -0.47 | [-1.16, +0.26] | 0.21 |
| RSI 30/70 | +15.7% | +3.5% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.46 | [-1.38, +0.71] | 0.36 |
| Trailing stop 20% | +192.8% | +29.2% | -23.6% | +30.7% | 0.99 | 2 | 93% | +0.18 | [-0.07, +0.46] | 0.19 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.47 | [-1.25, +0.42] | 0.27 |

### TSLA (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +30.1% | +6.5% | -59.7% | +58.7% | 0.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -37.5% | -10.6% | -62.9% | +40.5% | -0.08 | 4 | 47% | -0.48 | [-1.38, +0.35] | 0.26 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.00 | [-0.74, +0.78] | 0.99 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.67 | [+0.04, +1.36] | 0.05 |
| RSI 30/70 | +35.6% | +7.5% | -52.7% | +41.4% | 0.38 | 4 | 44% | -0.02 | [-0.79, +0.69] | 0.95 |
| Trailing stop 20% | +18.6% | +4.2% | -47.9% | +45.7% | 0.32 | 11 | 71% | -0.08 | [-0.69, +0.56] | 0.80 |
| Volume breakout | +40.5% | +8.4% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.04 | [-0.89, +0.97] | 0.95 |

### AMZN (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +119.7% | +20.7% | -32.4% | +34.1% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +29.8% | +6.4% | -41.4% | +28.3% | 0.36 | 2 | 75% | -0.36 | [-0.97, +0.20] | 0.23 |
| Close > 50-day SMA | +17.9% | +4.0% | -47.1% | +23.4% | 0.28 | 36 | 63% | -0.44 | [-1.14, +0.25] | 0.23 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.67 | [-1.37, +0.02] | 0.06 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.12 | [-0.60, +0.87] | 0.77 |
| Trailing stop 20% | +82.6% | +15.4% | -27.6% | +30.4% | 0.62 | 3 | 88% | -0.10 | [-0.42, +0.24] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.60 | [-1.46, +0.25] | 0.18 |

### IBM (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.4% | +25.9% | -37.5% | +32.1% | 0.88 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +69.6% | +13.4% | -28.7% | +22.7% | 0.67 | 2 | 71% | -0.21 | [-0.87, +0.51] | 0.56 |
| Close > 50-day SMA | +62.3% | +12.3% | -43.2% | +25.9% | 0.58 | 28 | 61% | -0.30 | [-0.76, +0.25] | 0.23 |
| MACD > signal | +137.0% | +22.9% | -43.1% | +24.6% | 0.97 | 30 | 51% | +0.08 | [-0.49, +0.85] | 0.81 |
| RSI 30/70 | +175.4% | +27.3% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.60 | [-0.46, +1.54] | 0.24 |
| Trailing stop 20% | +99.2% | +17.9% | -45.9% | +30.9% | 0.69 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.10 |
| Volume breakout | +57.3% | +11.4% | -30.9% | +17.6% | 0.70 | 11 | 41% | -0.18 | [-1.09, +0.74] | 0.71 |

### GEV (2025-01-13 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +79.8% | +35.9% | -41.7% | +56.8% | 0.83 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.6% | -38.3% | +53.6% | 1.10 | 1 | 93% | +0.27 | [+0.00, +0.65] | 0.09 |
| Close > 50-day SMA | +79.1% | +35.6% | -32.7% | +42.9% | 0.93 | 15 | 61% | +0.10 | [-0.53, +0.74] | 0.76 |
| MACD > signal | +37.0% | +17.9% | -38.9% | +42.0% | 0.60 | 17 | 48% | -0.22 | [-1.00, +0.72] | 0.59 |
| RSI 30/70 | +6.6% | +3.4% | -41.7% | +37.0% | 0.28 | 1 | 34% | -0.55 | [-1.63, +0.58] | 0.33 |
| Trailing stop 20% | +44.2% | +21.1% | -45.9% | +49.0% | 0.64 | 5 | 83% | -0.19 | [-0.79, +0.38] | 0.50 |
| Volume breakout | +24.5% | +12.1% | -24.6% | +32.8% | 0.52 | 3 | 34% | -0.31 | [-1.49, +0.84] | 0.62 |

### CEG (2022-11-02 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +147.0% | +24.7% | -50.7% | +49.4% | 0.69 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.0% | -50.7% | +43.1% | 0.60 | 3 | 71% | -0.09 | [-0.56, +0.33] | 0.65 |
| Close > 50-day SMA | +128.2% | +22.3% | -43.6% | +37.0% | 0.73 | 49 | 56% | +0.04 | [-0.49, +0.58] | 0.89 |
| MACD > signal | +15.3% | +3.5% | -48.1% | +36.9% | 0.28 | 43 | 49% | -0.42 | [-1.04, +0.23] | 0.20 |
| RSI 30/70 | +67.4% | +13.4% | -31.6% | +32.9% | 0.54 | 3 | 38% | -0.15 | [-0.88, +0.60] | 0.72 |
| Trailing stop 20% | +60.5% | +12.3% | -58.4% | +44.0% | 0.48 | 9 | 84% | -0.21 | [-0.66, +0.20] | 0.31 |
| Volume breakout | +86.0% | +16.4% | -30.0% | +30.3% | 0.65 | 9 | 38% | -0.04 | [-0.75, +0.71] | 0.93 |

### VST (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +520.2% | +54.6% | -48.8% | +52.4% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +503.2% | +53.6% | -48.8% | +43.8% | 1.20 | 3 | 66% | +0.11 | [-0.21, +0.57] | 0.58 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.63 | [-1.26, +0.01] | 0.06 |
| MACD > signal | +62.3% | +12.3% | -49.9% | +37.4% | 0.50 | 47 | 51% | -0.60 | [-1.22, +0.11] | 0.08 |
| RSI 30/70 | +199.9% | +30.0% | -27.3% | +27.7% | 1.08 | 3 | 22% | -0.01 | [-0.84, +0.80] | 0.97 |
| Trailing stop 20% | +264.1% | +36.1% | -56.3% | +44.4% | 0.92 | 9 | 86% | -0.18 | [-0.62, +0.28] | 0.46 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.08 | [-0.66, +0.93] | 0.83 |

### DELL (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +855.2% | +71.4% | -59.6% | +60.2% | 1.19 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +355.8% | +43.6% | -52.7% | +53.3% | 0.94 | 3 | 70% | -0.25 | [-0.74, +0.19] | 0.26 |
| Close > 50-day SMA | +1326.9% | +88.6% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.33 | [-0.16, +0.86] | 0.20 |
| MACD > signal | +129.0% | +21.9% | -57.7% | +43.9% | 0.66 | 45 | 53% | -0.53 | [-1.18, +0.17] | 0.14 |
| RSI 30/70 | +147.6% | +24.2% | -25.6% | +31.0% | 0.85 | 4 | 28% | -0.34 | [-1.25, +0.56] | 0.46 |
| Trailing stop 20% | +1088.2% | +80.5% | -55.9% | +51.3% | 1.40 | 7 | 80% | +0.21 | [-0.20, +0.65] | 0.35 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.12 | [-0.84, +0.50] | 0.71 |

### TSM (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +408.7% | +47.4% | -36.8% | +40.6% | 1.16 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.9% | +21.7% | -36.8% | +37.5% | 0.71 | 2 | 83% | -0.45 | [-0.96, -0.02] | 0.06 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.5% | 0.96 | 37 | 68% | -0.20 | [-0.81, +0.39] | 0.50 |
| MACD > signal | +95.2% | +17.3% | -32.1% | +28.9% | 0.70 | 45 | 50% | -0.46 | [-1.07, +0.12] | 0.13 |
| RSI 30/70 | +28.1% | +6.1% | -23.0% | +19.9% | 0.40 | 3 | 14% | -0.76 | [-1.59, +0.14] | 0.09 |
| Trailing stop 20% | +331.8% | +41.8% | -30.6% | +37.1% | 1.13 | 5 | 91% | -0.03 | [-0.40, +0.31] | 0.85 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.51 | [-1.39, +0.33] | 0.21 |

### BE (2022-09-28 to 2026-12-11)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +771.0% | +67.6% | -66.5% | +91.7% | 1.00 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +420.9% | +48.3% | -67.6% | +76.6% | 0.89 | 5 | 62% | -0.11 | [-0.75, +0.47] | 0.71 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.14 | [-0.64, +0.39] | 0.59 |
| MACD > signal | +118.5% | +20.5% | -60.0% | +66.2% | 0.59 | 42 | 51% | -0.41 | [-1.14, +0.18] | 0.24 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.31 | [-1.15, +0.57] | 0.49 |
| Trailing stop 20% | +104.9% | +18.7% | -66.5% | +74.0% | 0.58 | 19 | 60% | -0.42 | [-0.91, +0.10] | 0.10 |
| Volume breakout | +224.4% | +32.4% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.26 | [-0.98, +0.43] | 0.50 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 109 trading days of history, needs 452); SPCX (only 127 trading days of history, needs 452).

### ALAB

Walk-forward test on 234 unseen days (2026-01-07 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.526 | 0.463 | 0.25 | 0.652 | 0.653 |
| Logistic regression | 0.496 | 0.517 | 0.764 | 0.503 | 0.257 | 0.265 | 0.653 |
| Gradient boosting | 0.491 | 0.517 | 0.802 | 0.482 | 0.277 | 0.63 | 0.653 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.7 | 0.0 |  |  |
| Ridge regression | 684.5 | -0.0416 | 0.474 | 0.899 |
| Gradient boosting | 700.5 | -0.0909 | 0.462 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.5%
  P(up) | Gradient boosting        49.0%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +1.58%
  80% range low                    -8.93%
  80% range high                   +13.29%
  daily volatility                 +8.52%
```

Best out-of-sample AUC **0.503**; smallest p-value against a naive baseline 0.764, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.528 | 0.681 | 0.476 | 0.25 | 1.035 | 0.989 |
| Logistic regression | 0.492 | 0.528 | 0.96 | 0.482 | 0.257 | 0.53 | 0.989 |
| Gradient boosting | 0.508 | 0.528 | 0.837 | 0.51 | 0.262 | 1.062 | 0.989 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 420.3 | 0.0 |  |  |
| Ridge regression | 423.6 | -0.0158 | 0.477 | 0.788 |
| Gradient boosting | 428.4 | -0.039 | 0.486 | 0.973 |

Forecast for the next session:

```
  P(up) | Logistic regression      62.8%
  P(up) | Gradient boosting        71.6%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.11%
  80% range low                    -7.03%
  80% range high                   +9.95%
  daily volatility                 +6.54%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.788, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.514 | 0.514 | 0.517 | 0.522 | 0.251 | 0.328 | 0.328 |
| Logistic regression | 0.494 | 0.514 | 0.837 | 0.51 | 0.257 | 0.248 | 0.328 |
| Gradient boosting | 0.479 | 0.514 | 0.952 | 0.481 | 0.27 | 0.02 | 0.328 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.5 | 0.0 |  |  |
| Ridge regression | 313.9 | -0.0092 | 0.505 | 0.604 |
| Gradient boosting | 320.8 | -0.0537 | 0.517 | 0.832 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.3%
  P(up) | Gradient boosting        41.3%
  P(up) | historical base rate     53.4%
  expected return (ridge)          -0.36%
  80% range low                    -9.80%
  80% range high                   +10.07%
  daily volatility                 +7.76%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.604, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.539 | 0.539 | 0.517 | 0.453 | 0.249 | 0.83 | 0.83 |
| Logistic regression | 0.523 | 0.539 | 0.792 | 0.543 | 0.253 | 0.791 | 0.83 |
| Gradient boosting | 0.534 | 0.539 | 0.618 | 0.528 | 0.265 | 0.668 | 0.83 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 493.6 | 0.0 |  |  |
| Ridge regression | 497.5 | -0.0155 | 0.534 | 0.773 |
| Gradient boosting | 502.6 | -0.0368 | 0.512 | 0.927 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.7%
  P(up) | Gradient boosting        70.6%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +0.38%
  80% range low                    -7.77%
  80% range high                   +9.24%
  daily volatility                 +6.61%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.504 | 0.251 | 0.806 | 0.807 |
| Logistic regression | 0.552 | 0.508 | 0.023 | 0.538 | 0.254 | 0.278 | 0.807 |
| Gradient boosting | 0.508 | 0.508 | 0.517 | 0.535 | 0.263 | 0.1 | 0.807 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.0 | 0.0 |  |  |
| Ridge regression | 208.6 | -0.0247 | 0.508 | 0.968 |
| Gradient boosting | 209.9 | -0.0379 | 0.535 | 0.941 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.2%
  P(up) | Gradient boosting        54.7%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.32%
  80% range low                    -3.16%
  80% range high                   +3.92%
  daily volatility                 +2.75%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.023, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.517 | 0.464 | 0.25 |  | -0.117 |
| Logistic regression | 0.525 | 0.517 | 0.383 | 0.537 | 0.25 | -0.123 | -0.117 |
| Gradient boosting | 0.501 | 0.517 | 0.791 | 0.52 | 0.261 | -0.138 | -0.117 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.7 | 0.0 |  |  |
| Ridge regression | 362.9 | -0.0014 | 0.51 | 0.541 |
| Gradient boosting | 371.3 | -0.0481 | 0.506 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.9%
  P(up) | Gradient boosting        40.8%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -1.11%
  80% range low                    -5.63%
  80% range high                   +3.62%
  daily volatility                 +3.65%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.523 | 0.523 | 0.517 | 0.468 | 0.25 | 0.207 | 0.208 |
| Logistic regression | 0.525 | 0.523 | 0.483 | 0.531 | 0.254 | 0.356 | 0.208 |
| Gradient boosting | 0.525 | 0.523 | 0.483 | 0.535 | 0.26 | 0.374 | 0.208 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 254.5 | 0.0 |  |  |
| Ridge regression | 256.4 | -0.0151 | 0.525 | 0.769 |
| Gradient boosting | 260.0 | -0.0437 | 0.512 | 0.932 |

Forecast for the next session:

```
  P(up) | Logistic regression      66.6%
  P(up) | Gradient boosting        57.3%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +0.87%
  80% range low                    -3.67%
  80% range high                   +5.62%
  daily volatility                 +3.59%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.495 | 0.503 | 0.649 | 0.445 | 0.25 | 0.557 | 0.527 |
| Logistic regression | 0.497 | 0.503 | 0.617 | 0.499 | 0.255 | 0.265 | 0.527 |
| Gradient boosting | 0.526 | 0.503 | 0.143 | 0.53 | 0.262 | 0.557 | 0.527 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.8 | 0.0 |  |  |
| Ridge regression | 379.5 | -0.031 | 0.503 | 0.975 |
| Gradient boosting | 381.3 | -0.0408 | 0.508 | 0.933 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.0%
  P(up) | Gradient boosting        32.8%
  P(up) | historical base rate     50.6%
  expected return (ridge)          +0.48%
  80% range low                    -5.06%
  80% range high                   +6.35%
  daily volatility                 +4.43%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.455 | 0.25 | 0.581 | 0.582 |
| Logistic regression | 0.548 | 0.515 | 0.068 | 0.557 | 0.249 | 1.052 | 0.582 |
| Gradient boosting | 0.523 | 0.515 | 0.383 | 0.525 | 0.263 | -0.017 | 0.582 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.7 | 0.0 |  |  |
| Ridge regression | 216.7 | -0.0184 | 0.559 | 0.879 |
| Gradient boosting | 224.9 | -0.0969 | 0.517 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.5%
  P(up) | Gradient boosting        69.1%
  P(up) | historical base rate     51.4%
  expected return (ridge)          +0.63%
  80% range low                    -2.47%
  80% range high                   +3.84%
  daily volatility                 +2.44%
```

Best out-of-sample AUC **0.557**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.541 | 0.541 | 0.518 | 0.477 | 0.249 | 0.534 | 0.535 |
| Logistic regression | 0.55 | 0.541 | 0.351 | 0.491 | 0.253 | 0.504 | 0.535 |
| Gradient boosting | 0.539 | 0.541 | 0.551 | 0.52 | 0.263 | 1.175 | 0.535 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.2 | 0.0 |  |  |
| Ridge regression | 261.9 | -0.0212 | 0.537 | 0.921 |
| Gradient boosting | 264.6 | -0.042 | 0.532 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      38.2%
  P(up) | Gradient boosting        42.2%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.38%
  80% range low                    -4.22%
  80% range high                   +3.62%
  daily volatility                 +3.07%
```

Best out-of-sample AUC **0.520**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 229 unseen days (2026-01-14 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.528 | 0.528 | 0.527 | 0.472 | 0.25 | 0.401 | 0.402 |
| Logistic regression | 0.498 | 0.528 | 0.84 | 0.502 | 0.26 | 0.043 | 0.402 |
| Gradient boosting | 0.528 | 0.528 | 0.527 | 0.525 | 0.271 | 0.798 | 0.402 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 348.2 | 0.0 |  |  |
| Ridge regression | 357.9 | -0.0567 | 0.537 | 0.897 |
| Gradient boosting | 363.2 | -0.0883 | 0.52 | 0.943 |

Forecast for the next session:

```
  P(up) | Logistic regression      71.2%
  P(up) | Gradient boosting        64.0%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +1.32%
  80% range low                    -4.21%
  80% range high                   +7.17%
  daily volatility                 +4.38%
```

Best out-of-sample AUC **0.525**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 526 unseen days (2024-11-05 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.499 | 0.251 | 0.26 | 0.261 |
| Logistic regression | 0.47 | 0.5 | 0.925 | 0.495 | 0.26 | -0.14 | 0.261 |
| Gradient boosting | 0.477 | 0.5 | 0.862 | 0.471 | 0.274 | -0.171 | 0.261 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.8 | 0.0 |  |  |
| Ridge regression | 359.9 | -0.0466 | 0.47 | 0.987 |
| Gradient boosting | 361.4 | -0.0557 | 0.508 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.1%
  P(up) | Gradient boosting        50.3%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.30%
  80% range low                    -3.96%
  80% range high                   +4.74%
  daily volatility                 +3.38%
```

Best out-of-sample AUC **0.495**; smallest p-value against a naive baseline 0.862, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.479 | 0.251 | 0.335 | 0.336 |
| Logistic regression | 0.488 | 0.505 | 0.791 | 0.49 | 0.259 | 0.884 | 0.336 |
| Gradient boosting | 0.526 | 0.505 | 0.164 | 0.532 | 0.266 | 0.787 | 0.336 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.8 | 0.0 |  |  |
| Ridge regression | 391.7 | -0.0203 | 0.497 | 0.81 |
| Gradient boosting | 396.2 | -0.0436 | 0.505 | 0.966 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.5%
  P(up) | Gradient boosting        67.3%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.40%
  80% range low                    -3.87%
  80% range high                   +4.85%
  daily volatility                 +3.39%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.164, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.517 | 0.474 | 0.25 | 1.005 | 1.005 |
| Logistic regression | 0.494 | 0.519 | 0.892 | 0.509 | 0.255 | -0.172 | 1.005 |
| Gradient boosting | 0.514 | 0.519 | 0.617 | 0.505 | 0.267 | 0.218 | 1.005 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 428.5 | 0.0 |  |  |
| Ridge regression | 435.0 | -0.0305 | 0.492 | 0.976 |
| Gradient boosting | 445.5 | -0.0812 | 0.521 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.9%
  P(up) | Gradient boosting        68.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.50%
  80% range low                    -9.50%
  80% range high                   +9.40%
  daily volatility                 +7.40%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.617, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.53 | 0.53 | 0.517 | 0.46 | 0.25 | 0.932 | 0.932 |
| Logistic regression | 0.528 | 0.53 | 0.551 | 0.536 | 0.25 | 0.909 | 0.932 |
| Gradient boosting | 0.517 | 0.53 | 0.739 | 0.521 | 0.261 | 0.977 | 0.932 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 275.2 | 0.0 |  |  |
| Ridge regression | 274.3 | 0.0064 | 0.53 | 0.396 |
| Gradient boosting | 282.5 | -0.0542 | 0.51 | 0.969 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.9%
  P(up) | Gradient boosting        65.1%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.58%
  80% range low                    -5.43%
  80% range high                   +6.96%
  daily volatility                 +4.80%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.396, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 551 unseen days (2024-10-01 to 2026-12-10).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.49 | 0.51 | 0.836 | 0.467 | 0.251 |  | 1.709 |
| Logistic regression | 0.474 | 0.51 | 0.96 | 0.454 | 0.268 | 0.779 | 1.709 |
| Gradient boosting | 0.477 | 0.51 | 0.943 | 0.477 | 0.27 | 0.87 | 1.709 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.5 | 0.0 |  |  |
| Ridge regression | 689.3 | -0.0568 | 0.461 | 0.998 |
| Gradient boosting | 683.3 | -0.0387 | 0.485 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.3%
  P(up) | Gradient boosting        45.3%
  P(up) | historical base rate     49.2%
  expected return (ridge)          +0.39%
  80% range low                    -10.16%
  80% range high                   +12.17%
  daily volatility                 +8.66%
```

Best out-of-sample AUC **0.477**; smallest p-value against a naive baseline 0.943, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.86 | True | 1374.86 | +45.3% | +21.7% | +29.9% | -4.8% | 27.0 | 1332.25 | 1446.39 | 1254.27 | -5.9% | 7 | 9326.0 | 546.0 |  |
| V | 2 | +0.83 | True | 429.40 | +31.7% | +33.7% | +22.5% | -2.3% | 25.1 | 424.36 | 440.6 | 407.58 | -4.0% | 23 | 9760.0 | 386.0 |  |
| KO | 3 | +0.76 | True | 94.18 | +41.7% | +16.1% | +18.0% | -4.8% | 26.7 | 93.67 | 99.13 | 90.28 | -3.6% | 106 | 9929.0 | 359.0 |  |
| AAPL | 4 | +0.62 | True | 338.65 | +27.9% | +16.5% | +21.1% | -5.5% | 32.0 | 331.3 | 359.26 | 316.61 | -4.4% | 30 | 9939.0 | 441.0 |  |
| PG | 5 | +0.57 | True | 173.06 | +23.4% | +17.3% | +20.4% | -2.3% | 23.3 | 172.89 | 177.43 | 167.52 | -3.1% | 57 | 9854.0 | 306.0 |  |
| JNJ | 6 | +0.51 | True | 258.48 | +37.9% | +8.4% | +25.7% | -9.1% | 22.9 | 252.23 | 284.9 | 239.73 | -5.0% | 39 | 9837.0 | 488.0 |  |
| LIN | 7 | +0.40 | True | 504.56 | +35.4% | -3.0% | +17.2% | -7.1% | 25.8 | 495.23 | 532.04 | 476.56 | -3.8% | 20 | 9905.0 | 373.0 |  |
| COST | 8 | +0.37 | True | 1048.88 | +25.1% | +10.1% | +19.4% | -5.1% | 41.7 | 1015.61 | 1107.25 | 978.29 | -3.7% | 9 | 9140.0 | 336.0 |  |
| AMT | 9 | +0.23 | True | 189.20 | +9.8% | +2.2% | +30.8% | -2.9% | 27.0 | 185.5 | 192.02 | 176.67 | -4.8% | 53 | 9832.0 | 468.0 |  |
| AMZN | 10 | +0.20 | True | 252.39 | +14.8% | +5.8% | +35.5% | -11.1% | 23.1 | 243.71 | 268.28 | 226.34 | -7.1% | 41 | 9992.0 | 712.0 |  |
| GE | 11 | +0.13 | True | 346.19 | +21.5% | +3.5% | +33.7% | -9.1% | 37.1 | 329.9 | 346.88 | 309.82 | -6.1% | 30 | 9897.0 | 603.0 |  |
| IBM | 12 | -0.16 | True | 275.30 | -18.4% | +2.6% | +35.9% | -15.2% | 20.8 | 251.95 | 286.76 | 231.8 | -8.0% | 39 | 9826.0 | 786.0 |  |
| DELL | 13 | +0.67 | False | 300.80 | +168.5% | -23.7% | +97.0% | -48.8% | 8.6 | 269.28 | 376.93 | 206.25 | -23.4% | 15 | 4039.0 | 946.0 | below 200-day SMA |
| AMD | 14 | +0.64 | False | 420.28 | +149.7% | -17.8% | +94.5% | -35.3% | 23.9 | 383.24 | 535.13 | 309.17 | -19.3% | 13 | 4982.0 | 963.0 | below 200-day SMA |
| XOM | 15 | +0.58 | False | 152.54 | +42.3% | +5.1% | +28.0% | -18.0% | 12.4 | 148.78 | 169.86 | 141.26 | -5.1% | 67 | 9968.0 | 504.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 109 trading days of history, needs 252); SPCX (only 127 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.1 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 0.9 | 5.4 | 6.3 | 4.7 | 1.0 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.0 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 3.9 | 2.1 | 4.2 | 4.8 | 4.5 |
| FSLR | 4.5 | 3.4 | 2.7 | 0.7 | 3.9 | 4.6 | 4.7 | 0.8 |
| ETN | 4.5 | 4.1 | 2.5 | 2.3 | 5.3 | 7.1 | 4.7 | 2.7 |
| TSLA | 4.5 | 3.8 | 2.5 | 0.2 | 4.5 | 6.0 | 4.7 | 0.2 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.4 | 2.1 | 4.2 | 4.8 | 6.2 |
| IBM | 4.5 | 3.7 | 5.2 | 2.5 | 1.0 | 1.5 | 4.8 | 2.9 |
| GEV | 4.5 | 3.4 | 2.3 | 1.4 | 5.9 | 6.4 | 4.7 | 1.7 |
| CEG | 4.5 | 3.7 | 2.6 | 1.0 | 4.3 | 5.4 | 4.7 | 1.1 |
| VST | 4.5 | 3.4 | 2.4 | 0.1 | 5.1 | 5.9 | 4.7 | 0.1 |
| DELL | 4.5 | 2.2 | 1.5 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.8 | 6.7 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.7 | 8.5 | 1.2 | 3.7 | 4.9 | 9.8 |
| XOM | 4.5 | 6.4 | 0.0 | 18.0 | -0.6 | -1.2 | -0.0 | 20.7 |
| UNH | 4.5 | 5.0 | 7.0 | 3.4 | 0.4 | 1.3 | 4.8 | 3.9 |
| COST | 4.5 | 8.3 | 21.9 | 17.9 | -0.8 | -1.2 | 5.2 | 20.6 |
| TLT | 4.5 | 12.9 | 20.1 | 30.0 | 0.1 | 1.2 | 5.5 | 19.4 |
| GLD | 4.5 | 6.0 | 5.0 | 3.8 | 1.8 | 4.2 | 4.8 | 4.4 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.5% | 1.72 | 12.70 | 12.8% | BE |
| Inverse volatility | 20.0% | 2.06 | 16.66 | 7.6% | TSM |
| Risk parity | 14.6% | 2.39 | 20.96 | 5.5% | TLT |
| Minimum variance | 9.1% | 2.86 | 6.94 | 20.7% | XOM |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-11):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +49.4% | +30.0% | 1.49 | -24.5% |
| Inverse volatility | +34.3% | +21.5% | 1.48 | -16.3% |
| Risk parity | +27.2% | +16.5% | 1.54 | -11.4% |
| Minimum variance | +11.0% | +10.2% | 1.08 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,129 stock-days (18 watchlist stocks, 2021-12-14 to 2026-12-11), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2957 | -1.7% | +0.05% | 52% |
| within 1% | 10968 | +0.0% | +0.02% | 51% |
| up 1-3% | 3401 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-10 to 2026-12-10 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.0% a year (worst drawdown -35.9%) against +35.7% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.14 (95% block-bootstrap CI [-0.06, +0.34]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +35.7% | 34.8% | 1.05 | -41.3% |
| Board on the pre-market price | +42.0% | 34.6% | 1.19 | -35.9% |
| Equal-weight watchlist | +41.9% | 35.7% | 1.16 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
