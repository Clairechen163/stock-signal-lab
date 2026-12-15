# stocklab report
Generated 2026-12-15 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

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

**Trading the labels** (2022-03-11 to 2026-12-14): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +46.2% | 33.6% | 1.30 | -38.6% | 99% | 6.6 |
| Equal-weight watchlist | +43.6% | 35.1% | 1.21 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.0% | 17.4% | 0.79 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.09, 95% block-bootstrap CI [-0.37, +0.52].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 267 | 55 | +1.1% | 58% | 0.20 |
| HOLD | 124 | 43 | -0.6% | 44% | 0.75 |
| WATCH | 163 | 52 | +1.3% | 58% | 0.26 |
| AVOID | 39 | 17 | -2.7% | 47% | 0.20 |
| REDUCE | 167 | 51 | -0.9% | 41% | 0.55 |
| SELL | 82 | 33 | -2.3% | 45% | 0.16 |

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
| below_sma50 | 5d | 1085 | +0.40% | +0.68% | -0.28% | 0.062 | 0.734 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1072 | +2.56% | +3.04% | -0.48% | 0.110 | 0.734 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1022 | +8.35% | +9.89% | -1.55% | 0.021 | 0.693 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 533 | +0.61% | +0.62% | -0.01% | 0.477 | 1.000 | 35% | 36% | weak (not significant) |
| below_sma200 | 21d | 521 | +2.14% | +2.77% | -0.63% | 0.133 | 0.734 | 35% | 36% | weak (not significant) |
| below_sma200 | 63d | 486 | +9.55% | +8.85% | +0.70% | 0.735 | 1.000 | 35% | 36% | no edge |
| death_cross | 5d | 158 | +0.81% | +0.69% | +0.13% | 0.609 | 1.000 | 32% | 36% | no edge |
| death_cross | 21d | 152 | +4.10% | +2.92% | +1.18% | 0.860 | 1.000 | 32% | 36% | no edge |
| death_cross | 63d | 139 | +15.60% | +9.48% | +6.12% | 0.995 | 1.000 | 32% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.76% | -0.34% | 0.114 | 0.734 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.41% | -0.31% | 0.305 | 0.932 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 490 | +10.78% | +11.28% | -0.50% | 0.339 | 0.932 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.74% | +1.09% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.31% | +0.36% | 0.761 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.16% | -0.81% | 0.226 | 0.932 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1630 | +0.91% | +0.71% | +0.21% | 0.924 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1597 | +3.51% | +3.16% | +0.35% | 0.859 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1538 | +10.82% | +10.47% | +0.35% | 0.712 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1059 | +1.08% | +0.72% | +0.36% | 0.969 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1051 | +2.58% | +3.17% | -0.60% | 0.077 | 0.734 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1008 | +9.92% | +10.56% | -0.64% | 0.232 | 0.932 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.21% | +0.67% | +0.53% | 0.990 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 739 | +3.42% | +2.99% | +0.44% | 0.817 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 686 | +12.43% | +9.88% | +2.55% | 0.993 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 409 | +1.66% | +0.82% | +0.84% | 0.991 | 1.000 | 49% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.32% | +3.71% | -0.39% | 0.323 | 0.932 | 49% | 36% | weak (not significant) |
| drawdown_20 | 63d | 381 | +13.68% | +12.55% | +1.13% | 0.764 | 1.000 | 49% | 36% | no edge |
| volatility_spike | 5d | 359 | +0.99% | +0.74% | +0.26% | 0.773 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 348 | +2.93% | +3.32% | -0.39% | 0.304 | 0.932 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.05% | -0.30% | 0.431 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1365 | +0.92% | +0.71% | +0.22% | 0.894 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1337 | +3.62% | +3.16% | +0.46% | 0.882 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1285 | +11.52% | +10.52% | +1.01% | 0.907 | 1.000 | 36% | 36% | no edge |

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

### AMD (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +517.6% | +54.5% | -63.0% | +59.6% | 1.03 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +283.0% | +37.8% | -39.1% | +50.8% | 0.88 | 1 | 67% | -0.14 | [-0.63, +0.35] | 0.55 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.32 | [-0.91, +0.23] | 0.25 |
| MACD > signal | +242.5% | +34.2% | -42.4% | +42.8% | 0.90 | 42 | 51% | -0.13 | [-0.71, +0.43] | 0.67 |
| RSI 30/70 | +21.8% | +4.8% | -54.7% | +34.9% | 0.31 | 3 | 35% | -0.72 | [-1.65, +0.22] | 0.14 |
| Trailing stop 20% | +195.6% | +29.6% | -58.9% | +51.6% | 0.76 | 11 | 73% | -0.27 | [-0.77, +0.18] | 0.27 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.22 | [-0.91, +0.45] | 0.51 |

### NVDA (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +892.7% | +73.0% | -48.2% | +52.0% | 1.31 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.17 | [-0.69, +0.26] | 0.44 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.20 | [-0.86, +0.43] | 0.58 |
| MACD > signal | +109.5% | +19.3% | -53.5% | +34.8% | 0.68 | 41 | 51% | -0.63 | [-1.40, +0.05] | 0.09 |
| RSI 30/70 | -8.5% | -2.1% | -34.0% | +22.7% | 0.01 | 1 | 5% | -1.30 | [-2.40, -0.25] | 0.02 |
| Trailing stop 20% | +836.4% | +70.6% | -36.6% | +44.9% | 1.41 | 7 | 89% | +0.10 | [-0.34, +0.57] | 0.66 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.15 | [-1.03, +0.71] | 0.73 |

### MRVL (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +236.3% | +33.6% | -61.3% | +68.6% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.6% | +9.0% | -65.2% | +59.4% | 0.44 | 2 | 70% | -0.32 | [-0.78, +0.09] | 0.14 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.27 | [-0.87, +0.25] | 0.37 |
| MACD > signal | +113.2% | +19.8% | -62.5% | +50.6% | 0.60 | 43 | 52% | -0.16 | [-0.85, +0.50] | 0.68 |
| RSI 30/70 | +53.6% | +10.8% | -32.1% | +32.6% | 0.48 | 2 | 21% | -0.28 | [-1.16, +0.67] | 0.58 |
| Trailing stop 20% | +86.9% | +16.1% | -53.3% | +56.8% | 0.54 | 15 | 75% | -0.22 | [-0.71, +0.26] | 0.38 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.23 | [-1.14, +0.56] | 0.57 |

### GOOG (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +167.5% | +26.5% | -33.9% | +31.9% | 0.90 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.08 | [-0.44, +0.55] | 0.73 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.15 | [-0.89, +0.51] | 0.67 |
| MACD > signal | +23.6% | +5.2% | -25.4% | +22.3% | 0.34 | 43 | 51% | -0.56 | [-1.22, +0.07] | 0.08 |
| RSI 30/70 | +21.6% | +4.8% | -20.4% | +19.0% | 0.34 | 4 | 27% | -0.55 | [-1.33, +0.30] | 0.18 |
| Trailing stop 20% | +65.3% | +12.7% | -40.4% | +29.4% | 0.56 | 6 | 90% | -0.34 | [-0.80, +0.07] | 0.12 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.09 | [-0.75, +0.92] | 0.85 |

### FSLR (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +4.9% | +1.1% | -60.0% | +55.4% | 0.29 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +2.9% | +0.7% | -51.1% | +41.4% | 0.22 | 4 | 57% | -0.07 | [-0.70, +0.49] | 0.81 |
| Close > 50-day SMA | +21.6% | +4.8% | -46.8% | +40.0% | 0.31 | 29 | 48% | +0.02 | [-0.56, +0.55] | 0.94 |
| MACD > signal | -62.1% | -20.7% | -74.1% | +40.8% | -0.37 | 48 | 50% | -0.66 | [-1.33, -0.01] | 0.05 |
| RSI 30/70 | +22.7% | +5.0% | -42.8% | +31.2% | 0.31 | 2 | 29% | +0.01 | [-0.95, +0.80] | 0.98 |
| Trailing stop 20% | -7.8% | -1.9% | -57.9% | +45.1% | 0.18 | 12 | 67% | -0.11 | [-0.62, +0.34] | 0.66 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.29 | [-1.10, +0.49] | 0.50 |

### ETN (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +144.4% | +23.8% | -34.5% | +34.6% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.33 | [-0.74, +0.04] | 0.10 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.35 | [-0.96, +0.29] | 0.27 |
| MACD > signal | +23.6% | +5.2% | -29.0% | +22.7% | 0.34 | 48 | 51% | -0.45 | [-1.15, +0.26] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.43 | [-1.38, +0.69] | 0.39 |
| Trailing stop 20% | +185.0% | +28.4% | -23.6% | +30.6% | 0.97 | 2 | 93% | +0.18 | [-0.06, +0.49] | 0.21 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.44 | [-1.24, +0.45] | 0.32 |

### TSLA (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +49.5% | +10.1% | -56.7% | +58.6% | 0.46 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -35.1% | -9.8% | -62.9% | +40.5% | -0.05 | 4 | 48% | -0.51 | [-1.36, +0.30] | 0.21 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.06 | [-0.77, +0.72] | 0.90 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.61 | [-0.04, +1.30] | 0.08 |
| RSI 30/70 | +40.8% | +8.5% | -52.7% | +41.4% | 0.40 | 4 | 45% | -0.05 | [-0.78, +0.65] | 0.87 |
| Trailing stop 20% | +34.0% | +7.2% | -47.9% | +45.9% | 0.38 | 11 | 71% | -0.07 | [-0.69, +0.52] | 0.82 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.01 | [-0.95, +0.94] | 0.98 |

### AMZN (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +118.5% | +20.5% | -32.4% | +34.0% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +30.2% | +6.5% | -41.4% | +28.3% | 0.36 | 2 | 76% | -0.35 | [-0.95, +0.20] | 0.22 |
| Close > 50-day SMA | +17.8% | +4.0% | -47.1% | +23.4% | 0.28 | 37 | 63% | -0.43 | [-1.12, +0.28] | 0.24 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.67 | [-1.37, +0.03] | 0.06 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.12 | [-0.62, +0.86] | 0.75 |
| Trailing stop 20% | +81.5% | +15.3% | -27.6% | +30.4% | 0.62 | 3 | 88% | -0.10 | [-0.45, +0.26] | 0.54 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.60 | [-1.51, +0.29] | 0.20 |

### IBM (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +158.3% | +25.4% | -37.5% | +32.1% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +66.8% | +13.0% | -28.7% | +22.7% | 0.65 | 2 | 71% | -0.22 | [-0.90, +0.51] | 0.55 |
| Close > 50-day SMA | +59.6% | +11.8% | -43.2% | +26.0% | 0.56 | 28 | 61% | -0.31 | [-0.78, +0.28] | 0.23 |
| MACD > signal | +133.0% | +22.4% | -43.1% | +24.6% | 0.95 | 30 | 51% | +0.08 | [-0.50, +0.81] | 0.82 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.61 | [-0.47, +1.51] | 0.23 |
| Trailing stop 20% | +96.1% | +17.5% | -45.9% | +30.9% | 0.68 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.10 |
| Volume breakout | +54.7% | +11.0% | -30.9% | +17.6% | 0.68 | 11 | 41% | -0.19 | [-1.10, +0.70] | 0.67 |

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

### VST (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +528.2% | +55.1% | -48.8% | +52.4% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +500.7% | +53.5% | -48.8% | +43.8% | 1.20 | 3 | 66% | +0.10 | [-0.22, +0.57] | 0.59 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.64 | [-1.27, -0.02] | 0.04 |
| MACD > signal | +65.1% | +12.7% | -49.9% | +37.4% | 0.51 | 47 | 51% | -0.59 | [-1.23, +0.14] | 0.08 |
| RSI 30/70 | +198.4% | +29.8% | -27.3% | +27.7% | 1.08 | 3 | 22% | -0.02 | [-0.91, +0.81] | 0.95 |
| Trailing stop 20% | +262.6% | +36.0% | -56.3% | +44.4% | 0.92 | 9 | 86% | -0.18 | [-0.65, +0.27] | 0.43 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.07 | [-0.68, +0.93] | 0.84 |

### DELL (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +803.6% | +69.2% | -59.6% | +60.1% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +352.5% | +43.4% | -52.7% | +53.4% | 0.93 | 3 | 71% | -0.23 | [-0.73, +0.23] | 0.30 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.36 | [-0.15, +0.86] | 0.16 |
| MACD > signal | +127.3% | +21.7% | -57.7% | +43.9% | 0.66 | 45 | 53% | -0.51 | [-1.21, +0.17] | 0.14 |
| RSI 30/70 | +134.1% | +22.5% | -25.6% | +30.9% | 0.81 | 4 | 28% | -0.36 | [-1.23, +0.54] | 0.43 |
| Trailing stop 20% | +1032.2% | +78.5% | -55.9% | +51.3% | 1.38 | 7 | 80% | +0.21 | [-0.19, +0.65] | 0.36 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.10 | [-0.83, +0.55] | 0.76 |

### TSM (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +397.0% | +46.7% | -36.8% | +40.6% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.43 | [-0.93, -0.00] | 0.07 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.18 | [-0.79, +0.45] | 0.57 |
| MACD > signal | +95.1% | +17.3% | -32.1% | +29.0% | 0.70 | 46 | 50% | -0.45 | [-1.04, +0.15] | 0.14 |
| RSI 30/70 | +25.2% | +5.5% | -23.0% | +19.9% | 0.37 | 3 | 14% | -0.78 | [-1.65, +0.16] | 0.09 |
| Trailing stop 20% | +332.0% | +41.8% | -30.6% | +37.1% | 1.13 | 5 | 91% | -0.02 | [-0.40, +0.36] | 0.93 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.50 | [-1.38, +0.30] | 0.20 |

### BE (2022-09-30 to 2026-12-14)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +751.3% | +66.8% | -66.5% | +91.7% | 1.00 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +407.2% | +47.4% | -67.6% | +76.6% | 0.88 | 5 | 62% | -0.11 | [-0.74, +0.47] | 0.71 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.14 | [-0.67, +0.39] | 0.60 |
| MACD > signal | +119.3% | +20.6% | -60.0% | +66.3% | 0.59 | 42 | 51% | -0.40 | [-1.13, +0.19] | 0.26 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.31 | [-1.13, +0.58] | 0.50 |
| Trailing stop 20% | +99.4% | +17.9% | -66.5% | +74.0% | 0.57 | 20 | 60% | -0.43 | [-0.93, +0.07] | 0.10 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.26 | [-0.99, +0.42] | 0.50 |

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

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.525 | 0.681 | 0.485 | 0.25 | 1.043 | 0.958 |
| Logistic regression | 0.487 | 0.525 | 0.967 | 0.476 | 0.258 | 0.291 | 0.958 |
| Gradient boosting | 0.516 | 0.525 | 0.681 | 0.509 | 0.265 | 0.822 | 0.958 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 420.8 | 0.0 |  |  |
| Ridge regression | 424.9 | -0.0196 | 0.489 | 0.848 |
| Gradient boosting | 429.3 | -0.0408 | 0.498 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.9%
  P(up) | Gradient boosting        57.3%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.56%
  80% range low                    -7.30%
  80% range high                   +9.08%
  daily volatility                 +6.35%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.681, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.518 | 0.251 | 0.255 | 0.256 |
| Logistic regression | 0.495 | 0.511 | 0.791 | 0.506 | 0.258 | 0.213 | 0.256 |
| Gradient boosting | 0.48 | 0.511 | 0.932 | 0.477 | 0.273 | -0.028 | 0.256 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.6 | 0.0 |  |  |
| Ridge regression | 314.3 | -0.0107 | 0.502 | 0.622 |
| Gradient boosting | 320.5 | -0.051 | 0.507 | 0.848 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.4%
  P(up) | Gradient boosting        48.2%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.80%
  80% range low                    -8.72%
  80% range high                   +11.32%
  daily volatility                 +7.74%
```

Best out-of-sample AUC **0.506**; smallest p-value against a naive baseline 0.622, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.458 | 0.249 | 0.81 | 0.81 |
| Logistic regression | 0.52 | 0.536 | 0.792 | 0.541 | 0.254 | 0.559 | 0.81 |
| Gradient boosting | 0.525 | 0.536 | 0.711 | 0.539 | 0.263 | 0.656 | 0.81 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 494.0 | 0.0 |  |  |
| Ridge regression | 500.1 | -0.0249 | 0.527 | 0.887 |
| Gradient boosting | 502.5 | -0.0347 | 0.507 | 0.929 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.8%
  P(up) | Gradient boosting        62.9%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +0.91%
  80% range low                    -7.26%
  80% range high                   +9.81%
  daily volatility                 +6.59%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.711, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.512 | 0.251 | 0.807 | 0.808 |
| Logistic regression | 0.547 | 0.509 | 0.04 | 0.539 | 0.253 | 0.205 | 0.808 |
| Gradient boosting | 0.507 | 0.509 | 0.551 | 0.523 | 0.265 | 0.168 | 0.808 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.2 | 0.0 |  |  |
| Ridge regression | 209.1 | -0.0279 | 0.502 | 0.979 |
| Gradient boosting | 210.8 | -0.0449 | 0.527 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.8%
  P(up) | Gradient boosting        70.3%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.47%
  80% range low                    -2.96%
  80% range high                   +4.03%
  daily volatility                 +2.71%
```

Best out-of-sample AUC **0.539**; smallest p-value against a naive baseline 0.040, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.457 | 0.25 |  | -0.105 |
| Logistic regression | 0.529 | 0.518 | 0.32 | 0.538 | 0.25 | -0.167 | -0.105 |
| Gradient boosting | 0.533 | 0.518 | 0.261 | 0.533 | 0.259 | 0.162 | -0.105 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.9 | 0.0 |  |  |
| Ridge regression | 363.2 | -0.0021 | 0.507 | 0.564 |
| Gradient boosting | 373.0 | -0.0565 | 0.535 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.3%
  P(up) | Gradient boosting        43.5%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -0.27%
  80% range low                    -4.78%
  80% range high                   +4.45%
  daily volatility                 +3.61%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.471 | 0.25 | 0.199 | 0.2 |
| Logistic regression | 0.533 | 0.522 | 0.32 | 0.534 | 0.253 | 0.566 | 0.2 |
| Gradient boosting | 0.529 | 0.522 | 0.383 | 0.545 | 0.256 | 0.454 | 0.2 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 254.7 | 0.0 |  |  |
| Ridge regression | 257.0 | -0.0174 | 0.522 | 0.839 |
| Gradient boosting | 260.5 | -0.0454 | 0.515 | 0.937 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.6%
  P(up) | Gradient boosting        61.1%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +0.40%
  80% range low                    -4.12%
  80% range high                   +5.13%
  daily volatility                 +3.59%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.448 | 0.25 | 0.609 | 0.61 |
| Logistic regression | 0.511 | 0.5 | 0.32 | 0.499 | 0.255 | 0.651 | 0.61 |
| Gradient boosting | 0.531 | 0.5 | 0.08 | 0.53 | 0.262 | 0.876 | 0.61 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.9 | 0.0 |  |  |
| Ridge regression | 379.9 | -0.0327 | 0.505 | 0.976 |
| Gradient boosting | 384.2 | -0.0558 | 0.509 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.9%
  P(up) | Gradient boosting        64.0%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +0.44%
  80% range low                    -5.20%
  80% range high                   +6.40%
  daily volatility                 +4.50%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.449 | 0.25 | 0.61 | 0.61 |
| Logistic regression | 0.542 | 0.518 | 0.143 | 0.555 | 0.249 | 0.869 | 0.61 |
| Gradient boosting | 0.513 | 0.518 | 0.618 | 0.517 | 0.264 | 0.017 | 0.61 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.8 | 0.0 |  |  |
| Ridge regression | 217.4 | -0.0239 | 0.549 | 0.922 |
| Gradient boosting | 226.8 | -0.114 | 0.516 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.0%
  P(up) | Gradient boosting        78.7%
  P(up) | historical base rate     51.5%
  expected return (ridge)          +0.55%
  80% range low                    -2.55%
  80% range high                   +3.74%
  daily volatility                 +2.44%
```

Best out-of-sample AUC **0.555**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.477 | 0.249 | 0.498 | 0.499 |
| Logistic regression | 0.547 | 0.538 | 0.351 | 0.496 | 0.253 | 0.842 | 0.499 |
| Gradient boosting | 0.52 | 0.538 | 0.815 | 0.527 | 0.26 | 0.628 | 0.499 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.4 | 0.0 |  |  |
| Ridge regression | 261.9 | -0.0192 | 0.533 | 0.915 |
| Gradient boosting | 264.4 | -0.0384 | 0.529 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.1%
  P(up) | Gradient boosting        64.6%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.40%
  80% range low                    -4.25%
  80% range high                   +3.61%
  daily volatility                 +3.08%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 230 unseen days (2026-01-14 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.53 | 0.53 | 0.527 | 0.47 | 0.25 | 0.453 | 0.454 |
| Logistic regression | 0.5 | 0.53 | 0.839 | 0.506 | 0.259 | 0.101 | 0.454 |
| Gradient boosting | 0.53 | 0.53 | 0.527 | 0.526 | 0.27 | 0.859 | 0.454 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 347.9 | 0.0 |  |  |
| Ridge regression | 357.2 | -0.0542 | 0.539 | 0.887 |
| Gradient boosting | 362.9 | -0.0885 | 0.517 | 0.943 |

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

Best out-of-sample AUC **0.526**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 527 unseen days (2024-11-05 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.517 | 0.497 | 0.251 | 0.296 | 0.297 |
| Logistic regression | 0.469 | 0.501 | 0.936 | 0.494 | 0.26 | -0.14 | 0.297 |
| Gradient boosting | 0.478 | 0.501 | 0.862 | 0.471 | 0.274 | -0.128 | 0.297 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.9 | -0.046 | 0.471 | 0.987 |
| Gradient boosting | 361.5 | -0.0549 | 0.509 | 0.981 |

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

Best out-of-sample AUC **0.494**; smallest p-value against a naive baseline 0.862, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.475 | 0.252 | 0.289 | 0.289 |
| Logistic regression | 0.493 | 0.504 | 0.71 | 0.489 | 0.261 | 0.91 | 0.289 |
| Gradient boosting | 0.531 | 0.504 | 0.108 | 0.535 | 0.267 | 1.4 | 0.289 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.4 | 0.0 |  |  |
| Ridge regression | 393.4 | -0.0314 | 0.489 | 0.909 |
| Gradient boosting | 400.1 | -0.0664 | 0.504 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.2%
  P(up) | Gradient boosting        63.8%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.36%
  80% range low                    -3.93%
  80% range high                   +4.84%
  daily volatility                 +3.41%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.471 | 0.25 | 0.986 | 0.987 |
| Logistic regression | 0.495 | 0.516 | 0.857 | 0.512 | 0.255 | -0.059 | 0.987 |
| Gradient boosting | 0.518 | 0.516 | 0.483 | 0.515 | 0.265 | 0.256 | 0.987 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 428.8 | 0.0 |  |  |
| Ridge regression | 436.5 | -0.0363 | 0.493 | 0.995 |
| Gradient boosting | 443.9 | -0.0716 | 0.515 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.3%
  P(up) | Gradient boosting        57.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.45%
  80% range low                    -8.64%
  80% range high                   +10.44%
  daily volatility                 +7.40%
```

Best out-of-sample AUC **0.515**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.527 | 0.527 | 0.517 | 0.474 | 0.25 | 0.864 | 0.864 |
| Logistic regression | 0.54 | 0.527 | 0.29 | 0.54 | 0.25 | 0.932 | 0.864 |
| Gradient boosting | 0.502 | 0.527 | 0.892 | 0.529 | 0.258 | 0.729 | 0.864 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 275.3 | 0.0 |  |  |
| Ridge regression | 275.1 | 0.0014 | 0.531 | 0.476 |
| Gradient boosting | 284.9 | -0.0712 | 0.495 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.6%
  P(up) | Gradient boosting        61.4%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.67%
  80% range low                    -5.34%
  80% range high                   +7.07%
  daily volatility                 +4.81%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-03 to 2026-12-11).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.469 | 0.251 |  | 1.695 |
| Logistic regression | 0.482 | 0.511 | 0.92 | 0.467 | 0.266 | 0.994 | 1.695 |
| Gradient boosting | 0.48 | 0.511 | 0.932 | 0.473 | 0.27 | 0.756 | 1.695 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.7 | 0.0 |  |  |
| Ridge regression | 688.2 | -0.0528 | 0.462 | 0.997 |
| Gradient boosting | 687.0 | -0.0492 | 0.485 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.4%
  P(up) | Gradient boosting        37.9%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +0.41%
  80% range low                    -10.11%
  80% range high                   +12.17%
  daily volatility                 +8.64%
```

Best out-of-sample AUC **0.473**; smallest p-value against a naive baseline 0.920, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.86 | True | 1363.35 | +42.1% | +21.0% | +30.0% | -5.6% | 26.5 | 1336.69 | 1434.53 | 1261.26 | -5.6% | 7 | 9357.0 | 528.0 |  |
| KO | 2 | +0.83 | True | 93.43 | +43.7% | +16.8% | +18.0% | -5.6% | 26.4 | 91.74 | 99.13 | 88.37 | -3.7% | 109 | 10000.0 | 368.0 |  |
| V | 3 | +0.77 | True | 428.69 | +22.6% | +32.9% | +22.5% | -2.5% | 24.6 | 424.51 | 440.6 | 408.4 | -3.8% | 23 | 9764.0 | 370.0 |  |
| AAPL | 4 | +0.62 | True | 332.67 | +28.1% | +12.4% | +21.4% | -7.2% | 31.1 | 325.19 | 359.26 | 310.24 | -4.6% | 30 | 9756.0 | 449.0 |  |
| PG | 5 | +0.60 | True | 172.72 | +22.8% | +16.4% | +20.4% | -2.5% | 23.2 | 164.75 | 177.43 | 159.41 | -3.2% | 60 | 9885.0 | 320.0 |  |
| JNJ | 6 | +0.57 | True | 259.54 | +37.2% | +11.2% | +25.8% | -8.7% | 22.6 | 253.12 | 281.71 | 240.29 | -5.1% | 39 | 9872.0 | 500.0 |  |
| LIN | 7 | +0.40 | True | 500.69 | +30.8% | -3.4% | +17.3% | -7.8% | 25.3 | 491.47 | 532.04 | 473.04 | -3.8% | 20 | 9829.0 | 369.0 |  |
| COST | 8 | +0.39 | True | 1036.56 | +24.2% | +9.1% | +19.1% | -6.2% | 40.8 | 1018.45 | 1107.25 | 981.09 | -3.7% | 9 | 9166.0 | 336.0 |  |
| AMT | 9 | +0.25 | True | 189.51 | +8.7% | +3.1% | +30.8% | -2.7% | 27.2 | 185.4 | 191.12 | 176.81 | -4.6% | 53 | 9826.0 | 455.0 |  |
| AMZN | 10 | +0.22 | True | 253.28 | +16.1% | +3.0% | +35.2% | -10.8% | 23.3 | 244.8 | 268.28 | 227.85 | -6.9% | 40 | 9792.0 | 678.0 |  |
| GE | 11 | +0.08 | True | 338.40 | +15.3% | -0.9% | +33.3% | -11.1% | 35.8 | 330.23 | 346.88 | 310.26 | -6.0% | 30 | 9907.0 | 599.0 |  |
| IBM | 12 | -0.17 | True | 270.75 | -19.1% | +2.2% | +36.0% | -16.6% | 19.9 | 253.13 | 286.76 | 233.47 | -7.8% | 39 | 9872.0 | 767.0 |  |
| XOM | 13 | +0.68 | False | 151.23 | +44.9% | +8.7% | +27.5% | -18.7% | 12.1 | 147.53 | 167.54 | 140.13 | -5.0% | 67 | 9884.0 | 496.0 | below 200-day SMA |
| DELL | 14 | +0.62 | False | 298.61 | +170.6% | -26.8% | +96.9% | -49.2% | 8.7 | 268.13 | 376.93 | 207.16 | -22.7% | 16 | 4290.0 | 975.0 | below 200-day SMA |
| AMD | 15 | +0.57 | False | 408.50 | +164.3% | -25.4% | +94.5% | -37.1% | 23.2 | 371.88 | 531.2 | 298.64 | -19.7% | 13 | 4834.0 | 952.0 | below 200-day SMA |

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

Across 19,121 stock-days (18 watchlist stocks, 2021-12-16 to 2026-12-14), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2949 | -1.7% | +0.05% | 52% |
| within 1% | 10965 | +0.0% | +0.02% | 51% |
| up 1-3% | 3404 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-14 to 2026-12-11 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.0% a year (worst drawdown -38.8%) against +43.9% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.02 (95% block-bootstrap CI [-0.18, +0.21]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +43.9% | 34.8% | 1.22 | -40.9% |
| Board on the pre-market price | +44.0% | 34.0% | 1.24 | -38.8% |
| Equal-weight watchlist | +42.6% | 35.7% | 1.17 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
