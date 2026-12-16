# stocklab report
Generated 2026-12-16 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-14 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| IBM | BUY | 270.75 | -1.7% | +10.7% | 4/18 | 1/15 | 253.13 | 286.76 | 233.47 | buy rank 4/18; +12% vs 200-day average; RSI rollover |
| AMZN | WATCH | 253.28 | +0.4% | -5.3% | 2/18 | 3/15 | 244.80 | 268.28 | 227.85 | +2% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | WATCH* | 146.95 | +1.5% | +5.0% | 5/18 | 2/10 | 143.40 | 147.24 | 128.09 | +2% vs 50-day average; distribution days, 20%+ off high (provisional: 128 days of history) |
| SKHY | AVOID* | 124.14 | -3.7% | -9.9% | 15/18 | 3/10 |  |  |  | -11% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 110 days of history) |
| AMD | REDUCE | 408.50 | -2.8% | -30.2% | 1/18 | 7/15 |  |  |  | -9% vs 200-day average; below 50-day, below 200-day, MACD bearish, 20%+ off high, below chandelier stop |
| DELL | REDUCE | 298.61 | -0.7% | -19.5% | 3/18 | 6/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| VST | REDUCE | 127.60 | +1.7% | -5.1% | 11/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 147.51 | -0.9% | -10.3% | 13/18 | 7/15 |  |  |  | -24% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 184.34 | -1.5% | -19.1% | 17/18 | 7/15 |  |  |  | -30% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSLA | SELL | 362.57 | +3.8% | -8.8% | 6/18 | 9/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| TSM | SELL | 323.20 | -2.3% | -20.0% | 7/18 | 11/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | SELL | 317.45 | -0.9% | -11.6% | 8/18 | 9/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| CEG | SELL | 235.70 | +4.3% | -16.4% | 9/18 | 10/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| GOOG | SELL | 263.04 | -0.7% | -10.9% | 10/18 | 10/15 |  |  |  | -21% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| GEV | SELL | 703.58 | +2.7% | -14.0% | 12/18 | 10/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| BE | SELL | 176.65 | +0.4% | -12.5% | 14/18 | 10/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 123.62 | -3.1% | -25.5% | 16/18 | 11/15 |  |  |  | -38% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 143.36 | -0.8% | -16.8% | 18/18 | 9/15 |  |  |  | -30% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-14 to 2026-12-14): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +40.4% | 34.1% | 1.17 | -37.9% | 100% | 6.7 |
| Equal-weight watchlist | +42.7% | 35.1% | 1.19 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.5% | 17.4% | 0.76 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.02, 95% block-bootstrap CI [-0.45, +0.40].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 241 | 51 | +0.6% | 55% | 0.54 |
| HOLD | 118 | 39 | -0.4% | 54% | 0.85 |
| WATCH | 179 | 51 | +2.4% | 51% | 0.11 |
| AVOID | 35 | 21 | +3.2% | 57% | 0.28 |
| REDUCE | 167 | 48 | -1.3% | 48% | 0.35 |
| SELL | 102 | 41 | -3.0% | 41% | 0.05 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 184.34 on 2026-12-14)
  RSI 42 | -61.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                263.38  (price is below, -30.0%)
    50-day SMA                 246.33  (price is below, -25.2%)
    Chandelier stop            176.81  (price is above, +4.3%)
```

```
AMD  REDUCE  (score 7/15, close 408.50 on 2026-12-14)
  RSI 42 | -37.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 507.18  (price is below, -19.5%)
    Chandelier stop            484.14  (price is below, -15.6%)
    200-day SMA                446.85  (price is below, -8.6%)
```

```
NVDA  EXIT  (score 11/15, close 123.62 on 2026-12-14)
  RSI 31 | -48.2% from 52-week high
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
    200-day SMA                199.43  (price is below, -38.0%)
    50-day SMA                 182.38  (price is below, -32.2%)
    Chandelier stop            141.86  (price is below, -12.9%)
```

```
MRVL  REDUCE  (score 7/15, close 147.51 on 2026-12-14)
  RSI 44 | -53.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                193.56  (price is below, -23.8%)
    50-day SMA                 188.79  (price is below, -21.9%)
    Chandelier stop            130.60  (price is above, +12.9%)
```

```
GOOG  EXIT  (score 10/15, close 263.04 on 2026-12-14)
  RSI 35 | -33.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                331.92  (price is below, -20.8%)
    50-day SMA                 300.35  (price is below, -12.4%)
    Chandelier stop            271.73  (price is below, -3.2%)
```

```
FSLR  EXIT  (score 9/15, close 143.36 on 2026-12-14)
  RSI 38 | -55.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                205.32  (price is below, -30.2%)
    50-day SMA                 167.06  (price is below, -14.2%)
    Chandelier stop            153.14  (price is below, -6.4%)
```

```
SKHY  WATCH  (score 3/10, close 124.14 on 2026-12-14)
  RSI 46 | -37.5% from high since listing
  Only 110 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 139.17  (price is below, -10.8%)
    Chandelier stop            113.83  (price is above, +9.1%)
```

```
ETN  EXIT  (score 9/15, close 317.45 on 2026-12-14)
  RSI 40 | -30.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                391.69  (price is below, -19.0%)
    50-day SMA                 364.17  (price is below, -12.8%)
    Chandelier stop            319.01  (price is below, -0.5%)
```

```
TSLA  EXIT  (score 9/15, close 362.57 on 2026-12-14)
  RSI 44 | -26.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 381.87  (price is below, -5.1%)
    200-day SMA                379.61  (price is below, -4.5%)
    Chandelier stop            373.13  (price is below, -2.8%)
```

```
SPCX  WATCH  (score 2/10, close 146.95 on 2026-12-14)
  RSI 58 | -30.5% from high since listing
  Only 128 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 143.40  (price is above, +2.5%)
    Chandelier stop            125.87  (price is above, +16.7%)
```

```
AMZN  WATCH  (score 3/15, close 253.28 on 2026-12-14)
  RSI 47 | -10.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.53  (price is below, -1.3%)
    200-day SMA                248.85  (price is above, +1.8%)
    Chandelier stop            248.57  (price is above, +1.9%)
```

```
IBM  HOLD  (score 1/15, close 270.75 on 2026-12-14)
  RSI 60 | -16.6% from 52-week high
  Triggered:
    - [momentum] RSI was overbought (>70) in the last 5 days and has dropped below 65 (+1)
  Levels to watch:
    Chandelier stop            260.85  (price is above, +3.8%)
    50-day SMA                 245.53  (price is above, +10.3%)
    200-day SMA                242.23  (price is above, +11.8%)
```

```
GEV  EXIT  (score 10/15, close 703.58 on 2026-12-14)
  RSI 40 | -40.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                945.19  (price is below, -25.6%)
    50-day SMA                 835.47  (price is below, -15.8%)
    Chandelier stop            732.35  (price is below, -3.9%)
```

```
CEG  EXIT  (score 10/15, close 235.70 on 2026-12-14)
  RSI 43 | -35.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                273.74  (price is below, -13.9%)
    50-day SMA                 260.87  (price is below, -9.6%)
    Chandelier stop            248.54  (price is below, -5.2%)
```

```
VST  REDUCE  (score 7/15, close 127.60 on 2026-12-14)
  RSI 47 | -28.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                148.07  (price is below, -13.8%)
    50-day SMA                 137.23  (price is below, -7.0%)
    Chandelier stop            118.94  (price is above, +7.3%)
```

```
DELL  REDUCE  (score 6/15, close 298.61 on 2026-12-14)
  RSI 39 | -49.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 404.49  (price is below, -26.2%)
    200-day SMA                363.21  (price is below, -17.8%)
    Chandelier stop            296.04  (price is above, +0.9%)
```

```
TSM  EXIT  (score 11/15, close 323.20 on 2026-12-14)
  RSI 38 | -33.3% from 52-week high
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
    200-day SMA                399.87  (price is below, -19.2%)
    50-day SMA                 392.94  (price is below, -17.7%)
    Chandelier stop            357.96  (price is below, -9.7%)
```

```
BE  EXIT  (score 10/15, close 176.65 on 2026-12-14)
  RSI 44 | -48.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                226.51  (price is below, -22.0%)
    50-day SMA                 208.59  (price is below, -15.3%)
    Chandelier stop            177.87  (price is below, -0.7%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1085 | +0.22% | +0.68% | -0.46% | 0.007 | 0.231 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1072 | +2.43% | +3.04% | -0.61% | 0.065 | 0.426 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1022 | +8.17% | +9.91% | -1.73% | 0.014 | 0.239 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 533 | +0.29% | +0.62% | -0.34% | 0.099 | 0.469 | 37% | 36% | weak (not significant) |
| below_sma200 | 21d | 521 | +1.93% | +2.76% | -0.83% | 0.077 | 0.426 | 37% | 36% | weak (not significant) |
| below_sma200 | 63d | 486 | +9.25% | +8.87% | +0.37% | 0.629 | 1.000 | 37% | 36% | no edge |
| death_cross | 5d | 158 | -0.09% | +0.66% | -0.75% | 0.061 | 0.426 | 35% | 36% | weak (not significant) |
| death_cross | 21d | 152 | +3.44% | +2.89% | +0.56% | 0.713 | 1.000 | 35% | 36% | no edge |
| death_cross | 63d | 139 | +14.73% | +9.41% | +5.31% | 0.990 | 1.000 | 35% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.76% | -0.34% | 0.114 | 0.470 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.39% | -0.30% | 0.322 | 0.815 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 490 | +10.78% | +11.27% | -0.49% | 0.346 | 0.815 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.73% | +1.10% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.31% | +0.36% | 0.753 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.17% | -0.82% | 0.213 | 0.639 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1629 | +0.82% | +0.72% | +0.10% | 0.751 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 21d | 1596 | +3.46% | +3.14% | +0.31% | 0.823 | 1.000 | 36% | 36% | no edge |
| macd_bearish | 63d | 1537 | +10.74% | +10.49% | +0.25% | 0.657 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 5d | 1058 | +1.06% | +0.71% | +0.34% | 0.969 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1050 | +2.46% | +3.17% | -0.71% | 0.035 | 0.390 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1007 | +9.90% | +10.57% | -0.67% | 0.207 | 0.639 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.21% | +0.68% | +0.53% | 0.989 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 739 | +3.42% | +3.01% | +0.41% | 0.787 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 686 | +12.43% | +9.89% | +2.53% | 0.994 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.28% | +0.83% | +0.45% | 0.884 | 1.000 | 51% | 36% | no edge |
| drawdown_20 | 21d | 403 | +3.06% | +3.73% | -0.67% | 0.201 | 0.639 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 380 | +13.33% | +12.55% | +0.79% | 0.688 | 1.000 | 51% | 36% | no edge |
| volatility_spike | 5d | 358 | +0.98% | +0.76% | +0.23% | 0.747 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.89% | +3.33% | -0.43% | 0.269 | 0.739 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 326 | +10.74% | +11.05% | -0.30% | 0.434 | 0.955 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1364 | +0.77% | +0.71% | +0.06% | 0.641 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 21d | 1336 | +3.53% | +3.17% | +0.36% | 0.847 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1284 | +11.43% | +10.53% | +0.90% | 0.888 | 1.000 | 37% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 110 trading days of history, needs 452); SPCX (only 128 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +28.3% | +13.7% | -63.2% | +99.0% | 0.63 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.9% | -74.0% | +90.0% | -0.25 | 3 | 76% | -0.88 | [-1.73, -0.20] | 0.03 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.4% | 0.40 | 10 | 49% | -0.23 | [-1.30, +0.76] | 0.67 |
| MACD > signal | +18.3% | +9.1% | -70.4% | +68.4% | 0.46 | 23 | 51% | -0.16 | [-1.34, +0.96] | 0.75 |
| RSI 30/70 | -5.5% | -2.9% | -50.3% | +45.9% | 0.16 | 1 | 20% | -0.46 | [-1.94, +1.00] | 0.54 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.3% | 0.26 | 10 | 53% | -0.36 | [-1.51, +0.61] | 0.47 |
| Volume breakout | +91.8% | +40.0% | -55.7% | +61.8% | 0.85 | 4 | 39% | +0.22 | [-0.92, +1.31] | 0.68 |

### AMD (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +501.3% | +53.6% | -63.0% | +59.6% | 1.02 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +283.0% | +37.9% | -39.1% | +50.8% | 0.88 | 1 | 67% | -0.13 | [-0.63, +0.35] | 0.58 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.31 | [-0.91, +0.24] | 0.29 |
| MACD > signal | +242.5% | +34.2% | -42.4% | +42.8% | 0.90 | 42 | 51% | -0.12 | [-0.71, +0.43] | 0.69 |
| RSI 30/70 | +39.2% | +8.2% | -54.7% | +34.3% | 0.40 | 3 | 34% | -0.62 | [-1.51, +0.36] | 0.20 |
| Trailing stop 20% | +187.8% | +28.8% | -58.9% | +51.6% | 0.75 | 11 | 73% | -0.27 | [-0.78, +0.19] | 0.26 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.21 | [-0.90, +0.45] | 0.54 |

### NVDA (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +843.3% | +71.0% | -48.2% | +51.9% | 1.29 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.8% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.15 | [-0.69, +0.31] | 0.52 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.18 | [-0.84, +0.47] | 0.64 |
| MACD > signal | +99.1% | +17.9% | -53.5% | +34.7% | 0.65 | 41 | 51% | -0.64 | [-1.43, +0.07] | 0.08 |
| RSI 30/70 | -8.5% | -2.1% | -34.0% | +22.7% | 0.01 | 1 | 5% | -1.28 | [-2.39, -0.28] | 0.02 |
| Trailing stop 20% | +789.8% | +68.6% | -36.6% | +44.8% | 1.39 | 7 | 89% | +0.10 | [-0.34, +0.58] | 0.66 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.13 | [-1.03, +0.74] | 0.77 |

### MRVL (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +218.1% | +31.9% | -61.3% | +68.6% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.6% | +9.0% | -65.2% | +59.4% | 0.44 | 2 | 70% | -0.30 | [-0.74, +0.15] | 0.17 |
| Close > 50-day SMA | +65.8% | +12.9% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.25 | [-0.86, +0.30] | 0.40 |
| MACD > signal | +113.2% | +19.8% | -62.5% | +50.6% | 0.60 | 43 | 52% | -0.14 | [-0.84, +0.55] | 0.72 |
| RSI 30/70 | +53.6% | +10.8% | -32.1% | +32.6% | 0.48 | 2 | 21% | -0.26 | [-1.16, +0.70] | 0.59 |
| Trailing stop 20% | +76.8% | +14.6% | -53.3% | +56.7% | 0.52 | 15 | 75% | -0.22 | [-0.72, +0.26] | 0.37 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.21 | [-1.10, +0.55] | 0.61 |

### GOOG (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +159.4% | +25.6% | -33.9% | +31.9% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.7% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.11 | [-0.40, +0.59] | 0.68 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.13 | [-0.84, +0.53] | 0.72 |
| MACD > signal | +23.6% | +5.2% | -25.4% | +22.3% | 0.34 | 43 | 51% | -0.54 | [-1.22, +0.11] | 0.11 |
| RSI 30/70 | +39.3% | +8.2% | -18.2% | +17.4% | 0.54 | 4 | 24% | -0.33 | [-1.22, +0.60] | 0.46 |
| Trailing stop 20% | +60.2% | +11.9% | -40.4% | +29.4% | 0.53 | 6 | 90% | -0.34 | [-0.81, +0.07] | 0.12 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.11 | [-0.71, +0.93] | 0.81 |

### FSLR (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +0.2% | +0.0% | -60.0% | +55.4% | 0.27 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -1.7% | -0.4% | -51.1% | +41.3% | 0.19 | 4 | 57% | -0.08 | [-0.69, +0.48] | 0.81 |
| Close > 50-day SMA | +16.1% | +3.6% | -46.8% | +40.0% | 0.29 | 29 | 48% | +0.01 | [-0.56, +0.53] | 0.96 |
| MACD > signal | -62.1% | -20.7% | -74.1% | +40.9% | -0.37 | 48 | 50% | -0.64 | [-1.30, -0.00] | 0.06 |
| RSI 30/70 | +22.7% | +5.0% | -42.8% | +31.2% | 0.31 | 2 | 29% | +0.03 | [-0.88, +0.80] | 0.94 |
| Trailing stop 20% | -11.9% | -3.0% | -57.9% | +45.1% | 0.15 | 12 | 67% | -0.12 | [-0.64, +0.32] | 0.64 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.27 | [-1.09, +0.51] | 0.52 |

### ETN (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +134.7% | +22.6% | -34.5% | +34.6% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.8% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.31 | [-0.73, +0.06] | 0.13 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.32 | [-0.91, +0.34] | 0.33 |
| MACD > signal | +23.6% | +5.2% | -29.0% | +22.7% | 0.34 | 48 | 51% | -0.43 | [-1.12, +0.27] | 0.23 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.40 | [-1.38, +0.72] | 0.41 |
| Trailing stop 20% | +173.7% | +27.2% | -23.6% | +30.6% | 0.94 | 2 | 93% | +0.18 | [-0.07, +0.48] | 0.20 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.41 | [-1.21, +0.47] | 0.34 |

### TSLA (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +45.3% | +9.3% | -56.7% | +58.6% | 0.44 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -35.1% | -9.8% | -62.9% | +40.6% | -0.05 | 4 | 48% | -0.50 | [-1.35, +0.29] | 0.23 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.05 | [-0.77, +0.79] | 0.91 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.63 | [-0.01, +1.34] | 0.07 |
| RSI 30/70 | +40.8% | +8.5% | -52.7% | +41.5% | 0.40 | 4 | 45% | -0.04 | [-0.75, +0.66] | 0.90 |
| Trailing stop 20% | +13.6% | +3.1% | -47.9% | +46.3% | 0.30 | 11 | 73% | -0.15 | [-0.76, +0.44] | 0.62 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.00 | [-0.90, +0.97] | 1.00 |

### AMZN (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +109.1% | +19.3% | -32.5% | +34.0% | 0.69 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +30.2% | +6.5% | -41.4% | +28.3% | 0.36 | 2 | 76% | -0.32 | [-0.95, +0.23] | 0.28 |
| Close > 50-day SMA | +17.8% | +4.0% | -47.1% | +23.4% | 0.28 | 37 | 63% | -0.40 | [-1.12, +0.25] | 0.28 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.64 | [-1.34, +0.05] | 0.08 |
| RSI 30/70 | +94.0% | +17.2% | -22.0% | +21.7% | 0.84 | 4 | 33% | +0.15 | [-0.61, +0.93] | 0.71 |
| Trailing stop 20% | +73.7% | +14.1% | -27.7% | +30.3% | 0.59 | 3 | 88% | -0.10 | [-0.44, +0.26] | 0.53 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.57 | [-1.46, +0.29] | 0.24 |

### IBM (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +150.1% | +24.5% | -37.5% | +32.1% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +66.8% | +13.0% | -28.7% | +22.7% | 0.65 | 2 | 71% | -0.20 | [-0.86, +0.52] | 0.59 |
| Close > 50-day SMA | +59.6% | +11.8% | -43.2% | +26.0% | 0.57 | 28 | 61% | -0.28 | [-0.75, +0.30] | 0.27 |
| MACD > signal | +133.0% | +22.4% | -43.1% | +24.6% | 0.95 | 30 | 51% | +0.10 | [-0.50, +0.84] | 0.77 |
| RSI 30/70 | +142.2% | +23.6% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.49 | [-0.67, +1.43] | 0.33 |
| Trailing stop 20% | +89.9% | +16.6% | -45.9% | +30.9% | 0.66 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.09 |
| Volume breakout | +54.7% | +11.0% | -30.9% | +17.6% | 0.68 | 11 | 41% | -0.17 | [-1.08, +0.74] | 0.70 |

### GEV (2025-01-13 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +84.7% | +37.7% | -41.7% | +56.7% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.5% | -38.3% | +53.6% | 1.09 | 1 | 93% | +0.24 | [+0.00, +0.63] | 0.10 |
| Close > 50-day SMA | +79.1% | +35.5% | -32.7% | +42.8% | 0.93 | 15 | 60% | +0.08 | [-0.56, +0.72] | 0.81 |
| MACD > signal | +36.9% | +17.8% | -39.0% | +42.0% | 0.60 | 18 | 47% | -0.25 | [-0.99, +0.60] | 0.55 |
| RSI 30/70 | +9.5% | +4.9% | -41.7% | +37.0% | 0.31 | 1 | 34% | -0.54 | [-1.65, +0.62] | 0.33 |
| Trailing stop 20% | +44.2% | +21.0% | -45.9% | +48.9% | 0.64 | 5 | 83% | -0.21 | [-0.83, +0.33] | 0.44 |
| Volume breakout | +24.5% | +12.1% | -24.6% | +32.7% | 0.52 | 3 | 34% | -0.33 | [-1.51, +0.81] | 0.60 |

### CEG (2022-11-02 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +157.7% | +26.0% | -50.7% | +49.5% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.0% | -50.7% | +43.0% | 0.60 | 3 | 71% | -0.12 | [-0.55, +0.28] | 0.59 |
| Close > 50-day SMA | +128.2% | +22.3% | -43.6% | +37.0% | 0.73 | 49 | 56% | +0.01 | [-0.49, +0.54] | 0.96 |
| MACD > signal | +15.3% | +3.5% | -48.1% | +36.9% | 0.28 | 43 | 49% | -0.44 | [-1.07, +0.25] | 0.18 |
| RSI 30/70 | +74.6% | +14.6% | -31.6% | +32.9% | 0.57 | 3 | 38% | -0.14 | [-0.84, +0.58] | 0.74 |
| Trailing stop 20% | +67.5% | +13.4% | -58.4% | +44.1% | 0.50 | 9 | 84% | -0.21 | [-0.66, +0.20] | 0.32 |
| Volume breakout | +86.0% | +16.4% | -30.0% | +30.3% | 0.65 | 9 | 38% | -0.06 | [-0.75, +0.66] | 0.86 |

### VST (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +487.9% | +52.7% | -48.8% | +52.4% | 1.08 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +462.2% | +51.1% | -48.8% | +43.7% | 1.17 | 3 | 66% | +0.09 | [-0.24, +0.57] | 0.64 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.61 | [-1.25, +0.02] | 0.07 |
| MACD > signal | +65.1% | +12.7% | -49.9% | +37.4% | 0.51 | 47 | 51% | -0.56 | [-1.18, +0.17] | 0.09 |
| RSI 30/70 | +142.8% | +23.6% | -27.3% | +24.8% | 0.98 | 2 | 12% | -0.10 | [-1.02, +0.75] | 0.82 |
| Trailing stop 20% | +239.3% | +33.9% | -56.3% | +44.3% | 0.89 | 9 | 86% | -0.19 | [-0.65, +0.25] | 0.40 |
| Volume breakout | +278.5% | +37.5% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.10 | [-0.68, +0.97] | 0.79 |

### DELL (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +765.5% | +67.5% | -59.6% | +60.1% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +352.5% | +43.5% | -52.7% | +53.4% | 0.93 | 3 | 71% | -0.22 | [-0.70, +0.26] | 0.33 |
| Close > 50-day SMA | +1326.9% | +88.8% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.37 | [-0.13, +0.89] | 0.15 |
| MACD > signal | +127.3% | +21.7% | -57.7% | +44.0% | 0.66 | 45 | 53% | -0.49 | [-1.17, +0.17] | 0.15 |
| RSI 30/70 | +112.8% | +19.8% | -25.6% | +28.9% | 0.77 | 4 | 18% | -0.39 | [-1.32, +0.56] | 0.41 |
| Trailing stop 20% | +984.5% | +76.8% | -55.9% | +51.3% | 1.36 | 7 | 80% | +0.21 | [-0.19, +0.64] | 0.35 |
| Volume breakout | +378.1% | +45.4% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.08 | [-0.80, +0.57] | 0.79 |

### TSM (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +372.7% | +45.0% | -36.8% | +40.6% | 1.12 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.8% | -36.8% | +37.6% | 0.71 | 3 | 83% | -0.41 | [-0.90, +0.06] | 0.10 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.15 | [-0.78, +0.47] | 0.65 |
| MACD > signal | +95.1% | +17.3% | -32.1% | +29.0% | 0.70 | 46 | 50% | -0.42 | [-0.99, +0.16] | 0.16 |
| RSI 30/70 | +19.1% | +4.3% | -23.0% | +19.8% | 0.31 | 3 | 14% | -0.81 | [-1.71, +0.14] | 0.09 |
| Trailing stop 20% | +310.8% | +40.2% | -30.6% | +37.0% | 1.10 | 5 | 91% | -0.02 | [-0.40, +0.35] | 0.91 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.47 | [-1.36, +0.36] | 0.24 |

### BE (2022-10-03 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +706.2% | +64.7% | -66.5% | +91.7% | 0.98 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +380.3% | +45.5% | -67.6% | +76.6% | 0.87 | 5 | 62% | -0.12 | [-0.74, +0.47] | 0.70 |
| Close > 50-day SMA | +373.0% | +45.0% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.12 | [-0.65, +0.38] | 0.64 |
| MACD > signal | +119.3% | +20.7% | -60.0% | +66.3% | 0.59 | 42 | 51% | -0.39 | [-1.14, +0.22] | 0.24 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.1% | 0.69 | 4 | 48% | -0.29 | [-1.13, +0.56] | 0.52 |
| Trailing stop 20% | +88.8% | +16.4% | -66.5% | +74.0% | 0.56 | 20 | 60% | -0.43 | [-0.95, +0.08] | 0.10 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.24 | [-0.97, +0.41] | 0.53 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 110 trading days of history, needs 452); SPCX (only 128 trading days of history, needs 452).

### ALAB

Walk-forward test on 235 unseen days (2026-01-07 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.526 | 0.465 | 0.25 | 0.636 | 0.636 |
| Logistic regression | 0.494 | 0.515 | 0.764 | 0.502 | 0.257 | 0.247 | 0.636 |
| Gradient boosting | 0.494 | 0.515 | 0.764 | 0.483 | 0.277 | 0.628 | 0.636 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 669.3 | 0.0 |  |  |
| Ridge regression | 683.4 | -0.0424 | 0.472 | 0.904 |
| Gradient boosting | 699.6 | -0.0924 | 0.46 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        79.1%
  P(up) | historical base rate     51.5%
  expected return (ridge)          +2.18%
  80% range low                    -8.39%
  80% range high                   +13.97%
  daily volatility                 +8.52%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.764, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.525 | 0.681 | 0.486 | 0.25 | 0.999 | 0.926 |
| Logistic regression | 0.486 | 0.525 | 0.967 | 0.475 | 0.258 | 0.438 | 0.926 |
| Gradient boosting | 0.501 | 0.525 | 0.876 | 0.512 | 0.264 | 0.568 | 0.926 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 420.7 | 0.0 |  |  |
| Ridge regression | 425.4 | -0.0225 | 0.479 | 0.877 |
| Gradient boosting | 429.2 | -0.041 | 0.499 | 0.979 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.8%
  P(up) | Gradient boosting        54.8%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.54%
  80% range low                    -7.32%
  80% range high                   +9.06%
  daily volatility                 +6.35%
```

Best out-of-sample AUC **0.512**; smallest p-value against a naive baseline 0.876, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.517 | 0.251 | 0.24 | 0.241 |
| Logistic regression | 0.495 | 0.51 | 0.766 | 0.51 | 0.258 | 0.198 | 0.241 |
| Gradient boosting | 0.494 | 0.51 | 0.791 | 0.485 | 0.271 | 0.164 | 0.241 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.9 | 0.0 |  |  |
| Ridge regression | 314.5 | -0.0105 | 0.503 | 0.618 |
| Gradient boosting | 320.2 | -0.0474 | 0.512 | 0.815 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.0%
  P(up) | Gradient boosting        50.3%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.78%
  80% range low                    -8.74%
  80% range high                   +11.30%
  daily volatility                 +7.74%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.46 | 0.249 | 0.801 | 0.801 |
| Logistic regression | 0.517 | 0.536 | 0.816 | 0.541 | 0.253 | 0.538 | 0.801 |
| Gradient boosting | 0.523 | 0.536 | 0.74 | 0.541 | 0.261 | 0.641 | 0.801 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 494.4 | 0.0 |  |  |
| Ridge regression | 498.5 | -0.0165 | 0.534 | 0.81 |
| Gradient boosting | 505.5 | -0.0453 | 0.505 | 0.966 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        59.3%
  P(up) | historical base rate     52.6%
  expected return (ridge)          +0.90%
  80% range low                    -7.27%
  80% range high                   +9.79%
  daily volatility                 +6.59%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.740, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.506 | 0.251 | 0.797 | 0.798 |
| Logistic regression | 0.55 | 0.508 | 0.027 | 0.538 | 0.254 | 0.501 | 0.798 |
| Gradient boosting | 0.503 | 0.508 | 0.618 | 0.533 | 0.263 | 0.204 | 0.798 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.4 | 0.0 |  |  |
| Ridge regression | 209.1 | -0.0269 | 0.517 | 0.976 |
| Gradient boosting | 211.9 | -0.0543 | 0.512 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.6%
  P(up) | Gradient boosting        72.3%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.46%
  80% range low                    -2.97%
  80% range high                   +4.02%
  daily volatility                 +2.71%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.027, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.517 | 0.469 | 0.25 |  | -0.092 |
| Logistic regression | 0.536 | 0.517 | 0.209 | 0.542 | 0.249 | 0.224 | -0.092 |
| Gradient boosting | 0.515 | 0.517 | 0.551 | 0.532 | 0.259 | 0.387 | -0.092 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.1 | 0.0 |  |  |
| Ridge regression | 363.4 | -0.0017 | 0.505 | 0.553 |
| Gradient boosting | 373.4 | -0.0574 | 0.528 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.4%
  P(up) | Gradient boosting        51.7%
  P(up) | historical base rate     48.7%
  expected return (ridge)          -0.27%
  80% range low                    -4.78%
  80% range high                   +4.45%
  daily volatility                 +3.61%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.521 | 0.521 | 0.517 | 0.469 | 0.251 | 0.178 | 0.179 |
| Logistic regression | 0.536 | 0.521 | 0.261 | 0.534 | 0.253 | 0.539 | 0.179 |
| Gradient boosting | 0.537 | 0.521 | 0.234 | 0.546 | 0.257 | 0.585 | 0.179 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 254.9 | 0.0 |  |  |
| Ridge regression | 256.9 | -0.0158 | 0.528 | 0.809 |
| Gradient boosting | 260.5 | -0.0451 | 0.49 | 0.932 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.5%
  P(up) | Gradient boosting        65.2%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +0.39%
  80% range low                    -4.12%
  80% range high                   +5.12%
  daily volatility                 +3.59%
```

Best out-of-sample AUC **0.546**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.499 | 0.501 | 0.551 | 0.436 | 0.251 | 0.58 | 0.581 |
| Logistic regression | 0.512 | 0.501 | 0.319 | 0.497 | 0.255 | 0.379 | 0.581 |
| Gradient boosting | 0.521 | 0.501 | 0.185 | 0.516 | 0.266 | 0.826 | 0.581 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.8 | 0.0 |  |  |
| Ridge regression | 380.6 | -0.0365 | 0.506 | 0.986 |
| Gradient boosting | 383.0 | -0.0497 | 0.505 | 0.985 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.3%
  P(up) | Gradient boosting        67.3%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +0.50%
  80% range low                    -5.13%
  80% range high                   +6.47%
  daily volatility                 +4.50%
```

Best out-of-sample AUC **0.516**; smallest p-value against a naive baseline 0.185, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.517 | 0.445 | 0.25 | 0.577 | 0.578 |
| Logistic regression | 0.541 | 0.517 | 0.143 | 0.554 | 0.25 | 0.931 | 0.578 |
| Gradient boosting | 0.512 | 0.517 | 0.618 | 0.522 | 0.263 | -0.132 | 0.578 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.8 | 0.0 |  |  |
| Ridge regression | 217.5 | -0.0255 | 0.552 | 0.934 |
| Gradient boosting | 226.7 | -0.1138 | 0.517 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.9%
  P(up) | Gradient boosting        80.7%
  P(up) | historical base rate     51.5%
  expected return (ridge)          +0.54%
  80% range low                    -2.56%
  80% range high                   +3.74%
  daily volatility                 +2.44%
```

Best out-of-sample AUC **0.554**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.537 | 0.537 | 0.517 | 0.471 | 0.249 | 0.482 | 0.483 |
| Logistic regression | 0.546 | 0.537 | 0.35 | 0.499 | 0.253 | 0.929 | 0.483 |
| Gradient boosting | 0.526 | 0.537 | 0.711 | 0.519 | 0.26 | 0.601 | 0.483 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.6 | 0.0 |  |  |
| Ridge regression | 262.4 | -0.0217 | 0.539 | 0.937 |
| Gradient boosting | 264.4 | -0.0371 | 0.539 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.1%
  P(up) | Gradient boosting        63.6%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.40%
  80% range low                    -4.25%
  80% range high                   +3.61%
  daily volatility                 +3.08%
```

Best out-of-sample AUC **0.519**; smallest p-value against a naive baseline 0.350, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 230 unseen days (2026-01-14 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.53 | 0.53 | 0.527 | 0.47 | 0.25 | 0.453 | 0.454 |
| Logistic regression | 0.5 | 0.53 | 0.839 | 0.506 | 0.259 | 0.101 | 0.454 |
| Gradient boosting | 0.53 | 0.53 | 0.527 | 0.527 | 0.27 | 0.859 | 0.454 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 347.9 | 0.0 |  |  |
| Ridge regression | 357.2 | -0.0542 | 0.539 | 0.887 |
| Gradient boosting | 362.7 | -0.0868 | 0.522 | 0.94 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.1%
  P(up) | Gradient boosting        50.5%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +0.99%
  80% range low                    -4.57%
  80% range high                   +6.89%
  daily volatility                 +4.42%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 527 unseen days (2024-11-05 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.517 | 0.497 | 0.251 | 0.296 | 0.297 |
| Logistic regression | 0.469 | 0.501 | 0.936 | 0.494 | 0.26 | -0.14 | 0.297 |
| Gradient boosting | 0.476 | 0.501 | 0.88 | 0.472 | 0.274 | -0.189 | 0.297 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.9 | -0.046 | 0.471 | 0.987 |
| Gradient boosting | 361.5 | -0.0554 | 0.503 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.1%
  P(up) | Gradient boosting        67.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.68%
  80% range low                    -3.71%
  80% range high                   +5.27%
  daily volatility                 +3.48%
```

Best out-of-sample AUC **0.494**; smallest p-value against a naive baseline 0.880, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.517 | 0.473 | 0.252 | 0.255 | 0.256 |
| Logistic regression | 0.492 | 0.503 | 0.71 | 0.486 | 0.262 | 0.922 | 0.256 |
| Gradient boosting | 0.534 | 0.503 | 0.079 | 0.535 | 0.268 | 0.971 | 0.256 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.3 | 0.0 |  |  |
| Ridge regression | 393.6 | -0.0329 | 0.488 | 0.915 |
| Gradient boosting | 400.1 | -0.067 | 0.501 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.1%
  P(up) | Gradient boosting        66.6%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.35%
  80% range low                    -3.94%
  80% range high                   +4.84%
  daily volatility                 +3.41%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.079, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.472 | 0.25 | 0.961 | 0.961 |
| Logistic regression | 0.494 | 0.515 | 0.857 | 0.512 | 0.255 | -0.013 | 0.961 |
| Gradient boosting | 0.503 | 0.515 | 0.739 | 0.505 | 0.267 | 0.037 | 0.961 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 428.8 | 0.0 |  |  |
| Ridge regression | 435.5 | -0.0313 | 0.497 | 0.99 |
| Gradient boosting | 443.8 | -0.0709 | 0.51 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.1%
  P(up) | Gradient boosting        53.6%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.44%
  80% range low                    -8.65%
  80% range high                   +10.43%
  daily volatility                 +7.40%
```

Best out-of-sample AUC **0.512**; smallest p-value against a naive baseline 0.739, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.526 | 0.526 | 0.517 | 0.473 | 0.25 | 0.855 | 0.855 |
| Logistic regression | 0.545 | 0.526 | 0.208 | 0.536 | 0.251 | 0.987 | 0.855 |
| Gradient boosting | 0.536 | 0.526 | 0.351 | 0.548 | 0.254 | 1.182 | 0.855 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 275.5 | 0.0 |  |  |
| Ridge regression | 275.6 | -0.0006 | 0.523 | 0.51 |
| Gradient boosting | 283.0 | -0.0552 | 0.494 | 0.958 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.6%
  P(up) | Gradient boosting        59.4%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.67%
  80% range low                    -5.34%
  80% range high                   +7.07%
  daily volatility                 +4.81%
```

Best out-of-sample AUC **0.548**; smallest p-value against a naive baseline 0.208, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 549 unseen days (2024-10-04 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.49 | 0.51 | 0.837 | 0.469 | 0.251 |  | 1.69 |
| Logistic regression | 0.485 | 0.51 | 0.892 | 0.465 | 0.267 | 0.975 | 1.69 |
| Gradient boosting | 0.472 | 0.51 | 0.967 | 0.468 | 0.27 | 0.617 | 1.69 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.3 | 0.0 |  |  |
| Ridge regression | 689.3 | -0.0541 | 0.457 | 0.998 |
| Gradient boosting | 686.2 | -0.0447 | 0.472 | 0.993 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.2%
  P(up) | Gradient boosting        38.5%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +0.40%
  80% range low                    -10.12%
  80% range high                   +12.16%
  daily volatility                 +8.64%
```

Best out-of-sample AUC **0.468**; smallest p-value against a naive baseline 0.892, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.86 | True | 1363.35 | +42.1% | +21.0% | +30.0% | -5.6% | 26.4 | 1336.69 | 1434.53 | 1261.26 | -5.6% | 7 | 9357.0 | 528.0 |  |
| KO | 2 | +0.83 | True | 93.43 | +43.7% | +16.8% | +18.0% | -5.6% | 26.4 | 91.74 | 99.13 | 88.37 | -3.7% | 109 | 10000.0 | 368.0 |  |
| V | 3 | +0.77 | True | 428.69 | +22.6% | +32.9% | +22.5% | -2.5% | 24.3 | 424.51 | 440.6 | 408.4 | -3.8% | 23 | 9764.0 | 370.0 |  |
| AAPL | 4 | +0.62 | True | 332.67 | +28.1% | +12.4% | +21.4% | -7.2% | 31.0 | 325.19 | 359.26 | 310.24 | -4.6% | 30 | 9756.0 | 449.0 |  |
| PG | 5 | +0.60 | True | 172.72 | +22.8% | +16.4% | +20.4% | -2.5% | 23.1 | 164.75 | 177.43 | 159.41 | -3.2% | 60 | 9885.0 | 320.0 |  |
| JNJ | 6 | +0.57 | True | 259.54 | +37.2% | +11.2% | +25.8% | -8.7% | 22.7 | 253.12 | 281.71 | 240.29 | -5.1% | 39 | 9872.0 | 500.0 |  |
| LIN | 7 | +0.40 | True | 500.69 | +30.8% | -3.4% | +17.3% | -7.8% | 24.9 | 491.47 | 532.04 | 473.04 | -3.8% | 20 | 9829.0 | 369.0 |  |
| COST | 8 | +0.40 | True | 1036.56 | +24.2% | +9.1% | +19.1% | -6.2% | 40.3 | 1018.45 | 1107.25 | 981.09 | -3.7% | 9 | 9166.0 | 336.0 |  |
| AMT | 9 | +0.25 | True | 189.51 | +8.7% | +3.1% | +30.8% | -2.7% | 27.4 | 185.4 | 191.12 | 176.81 | -4.6% | 53 | 9826.0 | 455.0 |  |
| AMZN | 10 | +0.22 | True | 253.28 | +16.1% | +3.0% | +35.2% | -10.8% | 22.9 | 244.8 | 268.28 | 227.85 | -6.9% | 40 | 9792.0 | 678.0 |  |
| GE | 11 | +0.08 | True | 338.40 | +15.3% | -0.9% | +33.3% | -11.1% | 35.3 | 330.23 | 346.88 | 310.26 | -6.0% | 30 | 9907.0 | 599.0 |  |
| IBM | 12 | -0.17 | True | 270.75 | -19.1% | +2.2% | +36.0% | -16.6% | 20.0 | 253.13 | 286.76 | 233.47 | -7.8% | 39 | 9872.0 | 767.0 |  |
| XOM | 13 | +0.68 | False | 151.23 | +44.9% | +8.7% | +27.5% | -18.7% | 11.9 | 147.53 | 167.54 | 140.13 | -5.0% | 67 | 9884.0 | 496.0 | below 200-day SMA |
| DELL | 14 | +0.63 | False | 298.61 | +170.6% | -26.8% | +96.9% | -49.2% | 8.5 | 268.13 | 376.93 | 207.16 | -22.7% | 16 | 4290.0 | 975.0 | below 200-day SMA |
| AMD | 15 | +0.56 | False | 408.50 | +164.3% | -25.4% | +94.5% | -37.1% | 23.6 | 371.88 | 531.2 | 298.64 | -19.7% | 13 | 4834.0 | 952.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 110 trading days of history, needs 252); SPCX (only 128 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.1 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.2 | 0.8 | 5.4 | 6.3 | 4.7 | 0.9 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 3.8 | 2.1 | 4.3 | 4.8 | 4.4 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.7 | 3.9 | 4.6 | 4.7 | 0.8 |
| ETN | 4.5 | 4.1 | 2.5 | 2.1 | 5.3 | 7.1 | 4.7 | 2.5 |
| TSLA | 4.5 | 3.8 | 2.5 | 0.3 | 4.5 | 5.9 | 4.7 | 0.4 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.4 | 2.1 | 4.2 | 4.8 | 6.3 |
| IBM | 4.5 | 3.7 | 5.1 | 2.4 | 1.0 | 1.6 | 4.8 | 2.8 |
| GEV | 4.5 | 3.4 | 2.2 | 1.5 | 5.9 | 6.4 | 4.7 | 1.7 |
| CEG | 4.5 | 3.7 | 2.6 | 1.2 | 4.3 | 5.4 | 4.7 | 1.4 |
| VST | 4.5 | 3.5 | 2.4 | 0.1 | 5.1 | 5.9 | 4.7 | 0.1 |
| DELL | 4.5 | 2.2 | 1.5 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.0 | 0.0 | 5.8 | 7.6 | 4.6 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.8 | 6.7 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.7 | 8.4 | 1.2 | 3.7 | 4.9 | 9.7 |
| XOM | 4.5 | 6.4 | 0.0 | 18.0 | -0.6 | -1.2 | -0.0 | 20.7 |
| UNH | 4.5 | 5.0 | 7.1 | 3.5 | 0.4 | 1.3 | 4.8 | 4.0 |
| COST | 4.5 | 8.3 | 21.9 | 17.9 | -0.8 | -1.2 | 5.2 | 20.6 |
| TLT | 4.5 | 12.9 | 20.1 | 30.0 | 0.1 | 1.2 | 5.5 | 19.3 |
| GLD | 4.5 | 6.0 | 5.0 | 3.8 | 1.8 | 4.2 | 4.8 | 4.4 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.5% | 1.72 | 12.70 | 12.8% | BE |
| Inverse volatility | 20.0% | 2.06 | 16.66 | 7.6% | TSM |
| Risk parity | 14.6% | 2.39 | 20.96 | 5.5% | TLT |
| Minimum variance | 9.1% | 2.86 | 6.97 | 20.7% | XOM |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-14):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +48.9% | +30.0% | 1.48 | -24.5% |
| Inverse volatility | +33.9% | +21.5% | 1.47 | -16.3% |
| Risk parity | +26.7% | +16.5% | 1.52 | -11.4% |
| Minimum variance | +10.7% | +10.2% | 1.04 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,108 stock-days (18 watchlist stocks, 2021-12-17 to 2026-12-14), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2949 | -1.7% | +0.05% | 52% |
| within 1% | 10957 | +0.0% | +0.02% | 51% |
| up 1-3% | 3400 | +1.7% | +0.10% | 52% |
| gap up 3%+ | 965 | +5.6% | -0.16% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-15 to 2026-12-11 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +34.3% a year (worst drawdown -41.1%) against +38.3% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.07 (95% block-bootstrap CI [-0.23, +0.09]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +38.3% | 35.3% | 1.10 | -42.1% |
| Board on the pre-market price | +34.3% | 34.5% | 1.03 | -41.1% |
| Equal-weight watchlist | +43.6% | 35.7% | 1.19 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
