# stocklab report
Generated 2026-12-18 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-16 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | 454.45 | +9.3% | -9.9% | 1/18 | 2/15 | 441.19 | 531.20 | 368.67 | buy rank 1/18; +1% vs 200-day average; below 50-day, 20%+ off high |
| IBM | BUY | 267.77 | +0.8% | +10.4% | 4/18 | 0/15 | 256.12 | 286.76 | 237.07 | buy rank 4/18; +10% vs 200-day average; no sell warnings |
| AMZN | WATCH | 250.29 | -0.2% | -2.9% | 2/18 | 3/15 | 241.96 | 268.28 | 225.30 | +0% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | WATCH* | 147.21 | -1.4% | +7.2% | 5/18 | 2/10 | 142.47 | 149.55 | 127.71 | +3% vs 50-day average; distribution days, 20%+ off high (provisional: 130 days of history) |
| SKHY | AVOID* | 128.35 | +9.3% | +5.0% | 15/18 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 112 days of history) |
| DELL | REDUCE | 322.70 | +8.2% | +0.7% | 3/18 | 6/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| CEG | REDUCE | 252.00 | +4.0% | -9.3% | 8/18 | 7/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 192.02 | +7.8% | +8.3% | 11/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 130.27 | +0.7% | +0.1% | 12/18 | 7/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 767.07 | +8.6% | +0.5% | 13/18 | 7/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 159.15 | +6.7% | +9.5% | 14/18 | 7/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 207.41 | +10.4% | +2.5% | 17/18 | 7/15 |  |  |  | -21% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSLA | SELL | 363.56 | -0.7% | -4.3% | 6/18 | 9/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| TSM | SELL | 333.40 | +5.0% | -10.4% | 7/18 | 11/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | SELL | 315.24 | +2.9% | -6.4% | 9/18 | 10/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| GOOG | SELL | 261.96 | +1.2% | -6.8% | 10/18 | 10/15 |  |  |  | -21% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 123.28 | +3.4% | -20.9% | 16/18 | 11/15 |  |  |  | -38% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 140.54 | +1.7% | -13.5% | 18/18 | 9/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-16 to 2026-12-16): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +32.6% | 34.2% | 1.00 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +42.4% | 35.1% | 1.18 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +11.6% | 17.3% | 0.72 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.18, 95% block-bootstrap CI [-0.63, +0.23].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 239 | 51 | +0.7% | 53% | 0.56 |
| HOLD | 115 | 41 | -0.5% | 46% | 0.77 |
| WATCH | 185 | 52 | +1.6% | 54% | 0.17 |
| AVOID | 45 | 23 | +1.5% | 48% | 0.43 |
| REDUCE | 175 | 52 | -1.5% | 38% | 0.28 |
| SELL | 84 | 36 | -2.7% | 47% | 0.13 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 207.41 on 2026-12-16)
  RSI 49 | -57.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                264.20  (price is below, -21.5%)
    50-day SMA                 239.20  (price is below, -13.3%)
    Chandelier stop            177.96  (price is above, +16.5%)
```

```
AMD  HOLD  (score 2/15, close 454.45 on 2026-12-16)
  RSI 50 | -30.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 498.96  (price is below, -8.9%)
    200-day SMA                449.25  (price is above, +1.2%)
    Chandelier stop            446.23  (price is above, +1.8%)
```

```
NVDA  EXIT  (score 11/15, close 123.28 on 2026-12-16)
  RSI 33 | -48.4% from 52-week high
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
    200-day SMA                198.84  (price is below, -38.0%)
    50-day SMA                 177.68  (price is below, -30.6%)
    Chandelier stop            143.68  (price is below, -14.2%)
```

```
MRVL  REDUCE  (score 7/15, close 159.15 on 2026-12-16)
  RSI 51 | -49.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                194.31  (price is below, -18.1%)
    50-day SMA                 183.79  (price is below, -13.4%)
    Chandelier stop            128.14  (price is above, +24.2%)
```

```
GOOG  EXIT  (score 10/15, close 261.96 on 2026-12-16)
  RSI 36 | -34.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                331.49  (price is below, -21.0%)
    50-day SMA                 297.01  (price is below, -11.8%)
    Chandelier stop            269.30  (price is below, -2.7%)
```

```
FSLR  EXIT  (score 9/15, close 140.54 on 2026-12-16)
  RSI 37 | -55.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                204.73  (price is below, -31.4%)
    50-day SMA                 165.51  (price is below, -15.1%)
    Chandelier stop            145.46  (price is below, -3.4%)
```

```
SKHY  WATCH  (score 3/10, close 128.35 on 2026-12-16)
  RSI 49 | -35.4% from high since listing
  Only 112 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 136.53  (price is below, -6.0%)
    Chandelier stop            113.44  (price is above, +13.1%)
```

```
ETN  EXIT  (score 10/15, close 315.24 on 2026-12-16)
  RSI 41 | -31.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                391.17  (price is below, -19.4%)
    50-day SMA                 359.10  (price is below, -12.2%)
    Chandelier stop            319.28  (price is below, -1.3%)
```

```
TSLA  EXIT  (score 9/15, close 363.56 on 2026-12-16)
  RSI 44 | -25.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 381.28  (price is below, -4.6%)
    200-day SMA                379.28  (price is below, -4.1%)
    Chandelier stop            375.04  (price is below, -3.1%)
```

```
SPCX  WATCH  (score 2/10, close 147.21 on 2026-12-16)
  RSI 57 | -30.4% from high since listing
  Only 130 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 142.47  (price is above, +3.3%)
    Chandelier stop            128.86  (price is above, +14.2%)
```

```
AMZN  WATCH  (score 3/15, close 250.29 on 2026-12-16)
  RSI 45 | -11.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.40  (price is below, -2.4%)
    200-day SMA                249.27  (price is above, +0.4%)
    Chandelier stop            249.01  (price is above, +0.5%)
```

```
IBM  HOLD  (score 0/15, close 267.77 on 2026-12-16)
  RSI 57 | -17.5% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            261.76  (price is above, +2.3%)
    50-day SMA                 247.41  (price is above, +8.2%)
    200-day SMA                242.52  (price is above, +10.4%)
```

```
GEV  REDUCE  (score 7/15, close 767.07 on 2026-12-16)
  RSI 50 | -34.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.96  (price is below, -18.7%)
    50-day SMA                 824.58  (price is below, -7.0%)
    Chandelier stop            732.32  (price is above, +4.7%)
```

```
CEG  REDUCE  (score 7/15, close 252.00 on 2026-12-16)
  RSI 51 | -30.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                272.97  (price is below, -7.7%)
    50-day SMA                 259.41  (price is below, -2.9%)
    Chandelier stop            244.78  (price is above, +2.9%)
```

```
VST  REDUCE  (score 7/15, close 130.27 on 2026-12-16)
  RSI 50 | -27.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                147.74  (price is below, -11.8%)
    50-day SMA                 136.32  (price is below, -4.4%)
    Chandelier stop            119.59  (price is above, +8.9%)
```

```
DELL  REDUCE  (score 6/15, close 322.70 on 2026-12-16)
  RSI 45 | -45.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 394.42  (price is below, -18.2%)
    200-day SMA                364.83  (price is below, -11.5%)
    Chandelier stop            300.39  (price is above, +7.4%)
```

```
TSM  EXIT  (score 11/15, close 333.40 on 2026-12-16)
  RSI 43 | -31.2% from 52-week high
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
    200-day SMA                399.56  (price is below, -16.6%)
    50-day SMA                 386.65  (price is below, -13.8%)
    Chandelier stop            334.75  (price is below, -0.4%)
```

```
BE  REDUCE  (score 7/15, close 192.02 on 2026-12-16)
  RSI 50 | -44.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                226.76  (price is below, -15.3%)
    50-day SMA                 204.35  (price is below, -6.0%)
    Chandelier stop            180.69  (price is above, +6.3%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1083 | +0.03% | +0.69% | -0.66% | 0.000 | 0.016 | 40% | 36% | useful |
| below_sma50 | 21d | 1073 | +2.14% | +3.01% | -0.87% | 0.013 | 0.071 | 40% | 36% | useful |
| below_sma50 | 63d | 1020 | +8.04% | +9.93% | -1.88% | 0.010 | 0.066 | 40% | 36% | useful |
| below_sma200 | 5d | 534 | -0.07% | +0.62% | -0.69% | 0.005 | 0.045 | 38% | 36% | useful |
| below_sma200 | 21d | 522 | +1.42% | +2.75% | -1.33% | 0.005 | 0.045 | 38% | 36% | useful |
| below_sma200 | 63d | 486 | +8.97% | +8.88% | +0.09% | 0.534 | 0.979 | 38% | 36% | no edge |
| death_cross | 5d | 159 | -1.06% | +0.67% | -1.73% | 0.001 | 0.016 | 38% | 36% | useful |
| death_cross | 21d | 152 | +1.99% | +2.87% | -0.87% | 0.202 | 0.606 | 38% | 36% | weak (not significant) |
| death_cross | 63d | 139 | +13.90% | +9.40% | +4.50% | 0.976 | 1.000 | 38% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.76% | -0.33% | 0.103 | 0.377 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.37% | -0.28% | 0.330 | 0.726 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.28% | -0.58% | 0.318 | 0.726 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.73% | +1.10% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.27% | +0.39% | 0.785 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.12% | -0.77% | 0.231 | 0.636 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1628 | +0.84% | +0.71% | +0.13% | 0.805 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1595 | +3.44% | +3.13% | +0.31% | 0.835 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1532 | +10.83% | +10.43% | +0.40% | 0.722 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1059 | +1.02% | +0.72% | +0.30% | 0.956 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1051 | +2.40% | +3.15% | -0.75% | 0.031 | 0.148 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1006 | +9.77% | +10.54% | -0.77% | 0.175 | 0.579 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.21% | +0.68% | +0.53% | 0.991 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 740 | +3.41% | +2.98% | +0.42% | 0.803 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 686 | +12.43% | +9.81% | +2.62% | 0.997 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 407 | +0.92% | +0.82% | +0.10% | 0.606 | 1.000 | 52% | 36% | no edge |
| drawdown_20 | 21d | 403 | +2.49% | +3.69% | -1.20% | 0.061 | 0.251 | 52% | 36% | weak (not significant) |
| drawdown_20 | 63d | 379 | +13.13% | +12.48% | +0.65% | 0.650 | 1.000 | 52% | 36% | no edge |
| volatility_spike | 5d | 357 | +1.01% | +0.76% | +0.24% | 0.758 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.88% | +3.30% | -0.42% | 0.287 | 0.726 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +11.05% | -0.31% | 0.417 | 0.860 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1363 | +0.70% | +0.71% | -0.01% | 0.475 | 0.922 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1339 | +3.42% | +3.14% | +0.28% | 0.768 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1283 | +11.44% | +10.51% | +0.93% | 0.910 | 1.000 | 37% | 36% | no edge |

**6 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 112 trading days of history, needs 452); SPCX (only 130 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +44.3% | +20.8% | -63.2% | +99.1% | 0.69 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.8% | -74.0% | +89.8% | -0.25 | 3 | 76% | -0.94 | [-1.78, -0.27] | 0.01 |
| Close > 50-day SMA | +7.6% | +3.8% | -66.4% | +68.2% | 0.40 | 10 | 49% | -0.29 | [-1.40, +0.68] | 0.58 |
| MACD > signal | +33.1% | +15.8% | -70.4% | +68.7% | 0.55 | 23 | 51% | -0.13 | [-1.31, +1.03] | 0.80 |
| RSI 30/70 | +6.3% | +3.2% | -50.3% | +46.5% | 0.30 | 1 | 20% | -0.39 | [-1.86, +1.06] | 0.62 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.1% | 0.26 | 10 | 53% | -0.42 | [-1.50, +0.60] | 0.42 |
| Volume breakout | +91.8% | +39.8% | -55.7% | +61.6% | 0.85 | 4 | 39% | +0.16 | [-0.93, +1.22] | 0.78 |

### AMD (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +569.4% | +57.5% | -63.0% | +59.7% | 1.06 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +326.0% | +41.4% | -39.1% | +51.0% | 0.93 | 1 | 68% | -0.12 | [-0.61, +0.34] | 0.63 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.35 | [-0.93, +0.16] | 0.21 |
| MACD > signal | +242.5% | +34.2% | -42.4% | +42.8% | 0.90 | 42 | 51% | -0.16 | [-0.75, +0.36] | 0.58 |
| RSI 30/70 | +54.9% | +11.0% | -54.7% | +34.6% | 0.47 | 3 | 34% | -0.58 | [-1.52, +0.35] | 0.21 |
| Trailing stop 20% | +188.0% | +28.8% | -58.9% | +51.6% | 0.75 | 11 | 73% | -0.31 | [-0.80, +0.13] | 0.19 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.25 | [-0.91, +0.41] | 0.45 |

### NVDA (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +843.3% | +71.0% | -50.1% | +52.0% | 1.29 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.8% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.15 | [-0.68, +0.31] | 0.52 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.18 | [-0.85, +0.51] | 0.64 |
| MACD > signal | +99.6% | +18.0% | -53.5% | +34.7% | 0.65 | 41 | 51% | -0.64 | [-1.36, +0.03] | 0.08 |
| RSI 30/70 | -8.8% | -2.2% | -36.3% | +22.8% | 0.01 | 1 | 5% | -1.28 | [-2.41, -0.27] | 0.03 |
| Trailing stop 20% | +792.3% | +68.8% | -36.6% | +44.8% | 1.39 | 7 | 89% | +0.10 | [-0.35, +0.56] | 0.68 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.13 | [-1.03, +0.70] | 0.78 |

### MRVL (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +236.2% | +33.6% | -61.3% | +68.6% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.32 | [-0.74, +0.10] | 0.13 |
| Close > 50-day SMA | +65.8% | +12.9% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.27 | [-0.95, +0.28] | 0.36 |
| MACD > signal | +125.3% | +21.4% | -62.5% | +50.7% | 0.63 | 43 | 52% | -0.13 | [-0.88, +0.58] | 0.72 |
| RSI 30/70 | +65.7% | +12.8% | -32.1% | +32.7% | 0.53 | 2 | 22% | -0.23 | [-1.16, +0.75] | 0.65 |
| Trailing stop 20% | +73.2% | +14.0% | -53.3% | +56.7% | 0.51 | 15 | 75% | -0.25 | [-0.76, +0.23] | 0.32 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.23 | [-1.16, +0.55] | 0.57 |

### GOOG (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +158.7% | +25.5% | -35.0% | +31.9% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.7% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.11 | [-0.42, +0.60] | 0.66 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.13 | [-0.83, +0.50] | 0.72 |
| MACD > signal | +21.6% | +4.8% | -26.1% | +22.4% | 0.32 | 44 | 51% | -0.55 | [-1.24, +0.09] | 0.11 |
| RSI 30/70 | +38.7% | +8.1% | -19.5% | +17.5% | 0.54 | 4 | 25% | -0.34 | [-1.21, +0.65] | 0.46 |
| Trailing stop 20% | +60.5% | +12.0% | -40.4% | +29.4% | 0.53 | 6 | 90% | -0.34 | [-0.81, +0.07] | 0.12 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.11 | [-0.71, +0.91] | 0.78 |

### FSLR (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +6.4% | +1.5% | -60.0% | +55.4% | 0.30 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +6.5% | +1.5% | -51.1% | +41.2% | 0.24 | 4 | 57% | -0.06 | [-0.71, +0.50] | 0.84 |
| Close > 50-day SMA | +25.8% | +5.6% | -46.8% | +39.8% | 0.33 | 29 | 48% | +0.03 | [-0.58, +0.56] | 0.90 |
| MACD > signal | -62.9% | -21.1% | -74.1% | +40.9% | -0.38 | 48 | 50% | -0.67 | [-1.35, -0.03] | 0.04 |
| RSI 30/70 | +20.3% | +4.5% | -42.8% | +31.3% | 0.29 | 2 | 29% | -0.01 | [-0.89, +0.78] | 0.98 |
| Trailing stop 20% | -4.6% | -1.1% | -57.9% | +45.0% | 0.20 | 12 | 67% | -0.10 | [-0.64, +0.36] | 0.71 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.29 | [-1.15, +0.48] | 0.48 |

### ETN (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +134.8% | +22.6% | -34.5% | +34.7% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.8% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.30 | [-0.73, +0.07] | 0.13 |
| Close > 50-day SMA | +40.2% | +8.4% | -37.5% | +24.4% | 0.46 | 43 | 65% | -0.31 | [-0.93, +0.33] | 0.34 |
| MACD > signal | +24.5% | +5.4% | -31.4% | +22.8% | 0.34 | 48 | 51% | -0.42 | [-1.09, +0.30] | 0.23 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.40 | [-1.36, +0.71] | 0.42 |
| Trailing stop 20% | +175.7% | +27.4% | -23.6% | +30.6% | 0.95 | 2 | 92% | +0.18 | [-0.07, +0.47] | 0.18 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.41 | [-1.20, +0.38] | 0.34 |

### TSLA (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +52.6% | +10.6% | -54.6% | +58.6% | 0.46 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -34.9% | -9.7% | -62.9% | +40.6% | -0.05 | 4 | 48% | -0.52 | [-1.39, +0.29] | 0.20 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.07 | [-0.82, +0.75] | 0.86 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.61 | [-0.04, +1.34] | 0.09 |
| RSI 30/70 | +41.2% | +8.6% | -52.7% | +41.5% | 0.40 | 4 | 45% | -0.06 | [-0.74, +0.70] | 0.86 |
| Trailing stop 20% | +10.8% | +2.5% | -47.9% | +46.4% | 0.28 | 11 | 73% | -0.18 | [-0.82, +0.43] | 0.55 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.02 | [-0.91, +0.96] | 0.97 |

### AMZN (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +107.9% | +19.1% | -32.2% | +34.0% | 0.68 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +28.7% | +6.2% | -41.4% | +28.3% | 0.35 | 2 | 76% | -0.33 | [-0.96, +0.25] | 0.25 |
| Close > 50-day SMA | +17.8% | +4.0% | -47.1% | +23.4% | 0.28 | 37 | 63% | -0.40 | [-1.11, +0.32] | 0.28 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.63 | [-1.39, +0.05] | 0.08 |
| RSI 30/70 | +94.0% | +17.2% | -22.0% | +21.7% | 0.84 | 4 | 33% | +0.16 | [-0.57, +0.89] | 0.68 |
| Trailing stop 20% | +67.5% | +13.1% | -29.6% | +30.4% | 0.56 | 3 | 88% | -0.13 | [-0.47, +0.23] | 0.46 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.56 | [-1.42, +0.27] | 0.23 |

### IBM (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +154.0% | +25.0% | -37.5% | +32.1% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +65.0% | +12.7% | -28.7% | +22.7% | 0.64 | 2 | 71% | -0.22 | [-0.88, +0.50] | 0.55 |
| Close > 50-day SMA | +57.9% | +11.5% | -43.2% | +26.0% | 0.55 | 28 | 61% | -0.30 | [-0.76, +0.28] | 0.24 |
| MACD > signal | +130.5% | +22.1% | -43.1% | +24.6% | 0.94 | 30 | 52% | +0.08 | [-0.50, +0.84] | 0.82 |
| RSI 30/70 | +142.2% | +23.6% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.48 | [-0.65, +1.40] | 0.33 |
| Trailing stop 20% | +92.8% | +17.0% | -45.9% | +30.9% | 0.67 | 3 | 92% | -0.19 | [-0.43, +0.01] | 0.09 |
| Volume breakout | +53.0% | +10.7% | -31.5% | +17.6% | 0.66 | 11 | 41% | -0.20 | [-1.07, +0.73] | 0.67 |

### GEV (2025-01-13 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +101.4% | +43.9% | -41.7% | +56.9% | 0.93 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.2% | -38.3% | +53.4% | 1.09 | 1 | 93% | +0.17 | [-0.10, +0.52] | 0.30 |
| Close > 50-day SMA | +79.1% | +35.4% | -32.7% | +42.7% | 0.92 | 15 | 60% | -0.00 | [-0.64, +0.65] | 1.00 |
| MACD > signal | +36.9% | +17.7% | -39.0% | +41.9% | 0.60 | 18 | 47% | -0.32 | [-1.14, +0.49] | 0.43 |
| RSI 30/70 | +19.4% | +9.7% | -41.7% | +37.4% | 0.43 | 1 | 35% | -0.49 | [-1.55, +0.67] | 0.36 |
| Trailing stop 20% | +44.2% | +20.9% | -45.9% | +48.8% | 0.64 | 5 | 83% | -0.29 | [-0.87, +0.22] | 0.30 |
| Volume breakout | +24.5% | +12.1% | -24.6% | +32.7% | 0.52 | 3 | 34% | -0.41 | [-1.63, +0.79] | 0.50 |

### CEG (2022-11-02 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +175.5% | +28.0% | -50.7% | +49.5% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.9% | -50.7% | +43.0% | 0.60 | 3 | 71% | -0.15 | [-0.60, +0.28] | 0.50 |
| Close > 50-day SMA | +128.2% | +22.3% | -43.6% | +36.9% | 0.73 | 49 | 56% | -0.02 | [-0.56, +0.49] | 0.94 |
| MACD > signal | +15.3% | +3.5% | -48.1% | +36.9% | 0.28 | 43 | 49% | -0.47 | [-1.12, +0.16] | 0.15 |
| RSI 30/70 | +86.7% | +16.4% | -31.6% | +33.0% | 0.62 | 3 | 39% | -0.12 | [-0.79, +0.62] | 0.77 |
| Trailing stop 20% | +79.0% | +15.3% | -58.4% | +44.1% | 0.54 | 9 | 84% | -0.20 | [-0.67, +0.20] | 0.32 |
| Volume breakout | +86.0% | +16.3% | -30.0% | +30.3% | 0.65 | 9 | 38% | -0.09 | [-0.81, +0.61] | 0.78 |

### VST (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +507.9% | +54.0% | -48.8% | +52.4% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +469.4% | +51.6% | -48.8% | +43.7% | 1.18 | 3 | 66% | +0.09 | [-0.25, +0.54] | 0.67 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.62 | [-1.23, -0.02] | 0.04 |
| MACD > signal | +68.5% | +13.3% | -49.9% | +37.4% | 0.53 | 47 | 51% | -0.56 | [-1.17, +0.14] | 0.08 |
| RSI 30/70 | +147.9% | +24.2% | -27.3% | +24.8% | 1.00 | 2 | 12% | -0.09 | [-1.00, +0.76] | 0.81 |
| Trailing stop 20% | +243.7% | +34.3% | -56.3% | +44.3% | 0.89 | 9 | 86% | -0.20 | [-0.64, +0.24] | 0.38 |
| Volume breakout | +278.5% | +37.5% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.09 | [-0.67, +0.89] | 0.83 |

### DELL (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +834.8% | +70.6% | -59.6% | +60.3% | 1.18 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +389.0% | +46.2% | -52.7% | +53.5% | 0.97 | 3 | 71% | -0.21 | [-0.68, +0.25] | 0.35 |
| Close > 50-day SMA | +1326.9% | +88.8% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.34 | [-0.16, +0.87] | 0.16 |
| MACD > signal | +145.5% | +24.0% | -57.7% | +44.1% | 0.70 | 45 | 53% | -0.48 | [-1.19, +0.19] | 0.16 |
| RSI 30/70 | +130.0% | +22.0% | -25.6% | +29.1% | 0.82 | 4 | 18% | -0.36 | [-1.33, +0.53] | 0.44 |
| Trailing stop 20% | +983.8% | +76.8% | -55.9% | +51.3% | 1.36 | 7 | 80% | +0.18 | [-0.23, +0.58] | 0.40 |
| Volume breakout | +378.1% | +45.4% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.11 | [-0.82, +0.49] | 0.73 |

### TSM (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +377.5% | +45.3% | -36.8% | +40.6% | 1.12 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.8% | -36.8% | +37.6% | 0.71 | 3 | 83% | -0.41 | [-0.90, +0.05] | 0.10 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.16 | [-0.75, +0.43] | 0.62 |
| MACD > signal | +95.1% | +17.3% | -32.1% | +29.0% | 0.70 | 46 | 50% | -0.43 | [-1.04, +0.18] | 0.15 |
| RSI 30/70 | +39.5% | +8.3% | -23.0% | +19.4% | 0.51 | 3 | 14% | -0.62 | [-1.47, +0.31] | 0.14 |
| Trailing stop 20% | +302.3% | +39.5% | -30.6% | +37.0% | 1.08 | 5 | 91% | -0.04 | [-0.43, +0.33] | 0.84 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.47 | [-1.35, +0.32] | 0.24 |

### BE (2022-10-05 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +905.9% | +73.7% | -66.5% | +91.7% | 1.04 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +451.2% | +50.4% | -67.6% | +76.5% | 0.91 | 5 | 62% | -0.13 | [-0.75, +0.42] | 0.66 |
| Close > 50-day SMA | +373.0% | +45.0% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.18 | [-0.73, +0.33] | 0.50 |
| MACD > signal | +121.1% | +20.9% | -60.0% | +66.3% | 0.60 | 43 | 52% | -0.45 | [-1.20, +0.17] | 0.19 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.1% | 0.69 | 4 | 48% | -0.35 | [-1.25, +0.49] | 0.43 |
| Trailing stop 20% | +108.1% | +19.1% | -63.1% | +74.0% | 0.59 | 20 | 60% | -0.46 | [-0.99, +0.04] | 0.09 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.30 | [-1.05, +0.38] | 0.45 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 112 trading days of history, needs 452); SPCX (only 130 trading days of history, needs 452).

### ALAB

Walk-forward test on 237 unseen days (2026-01-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.526 | 0.463 | 0.25 | 0.753 | 0.754 |
| Logistic regression | 0.498 | 0.519 | 0.763 | 0.505 | 0.257 | 0.39 | 0.754 |
| Gradient boosting | 0.494 | 0.519 | 0.801 | 0.484 | 0.276 | 0.647 | 0.754 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 669.7 | 0.0 |  |  |
| Ridge regression | 682.0 | -0.0369 | 0.477 | 0.871 |
| Gradient boosting | 700.1 | -0.0926 | 0.46 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.4%
  P(up) | Gradient boosting        42.6%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.91%
  80% range low                    -9.63%
  80% range high                   +12.69%
  daily volatility                 +8.61%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.763, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.512 | 0.525 | 0.739 | 0.486 | 0.25 | 1.025 | 0.99 |
| Logistic regression | 0.495 | 0.525 | 0.921 | 0.482 | 0.258 | 0.484 | 0.99 |
| Gradient boosting | 0.495 | 0.525 | 0.921 | 0.498 | 0.267 | 0.422 | 0.99 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 422.4 | 0.0 |  |  |
| Ridge regression | 425.2 | -0.0133 | 0.485 | 0.743 |
| Gradient boosting | 431.3 | -0.0425 | 0.481 | 0.977 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.1%
  P(up) | Gradient boosting        43.2%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.40%
  80% range low                    -7.54%
  80% range high                   +9.03%
  daily volatility                 +6.43%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.743, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.518 | 0.251 | 0.182 | 0.182 |
| Logistic regression | 0.492 | 0.508 | 0.791 | 0.512 | 0.258 | 0.12 | 0.182 |
| Gradient boosting | 0.514 | 0.508 | 0.416 | 0.489 | 0.272 | 0.412 | 0.182 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 313.0 | 0.0 |  |  |
| Ridge regression | 314.5 | -0.0097 | 0.497 | 0.614 |
| Gradient boosting | 318.6 | -0.0362 | 0.51 | 0.762 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.5%
  P(up) | Gradient boosting        51.0%
  P(up) | historical base rate     53.3%
  expected return (ridge)          -0.26%
  80% range low                    -9.75%
  80% range high                   +10.23%
  daily volatility                 +7.80%
```

Best out-of-sample AUC **0.512**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.537 | 0.537 | 0.517 | 0.467 | 0.249 | 0.848 | 0.848 |
| Logistic regression | 0.53 | 0.537 | 0.65 | 0.549 | 0.252 | 0.765 | 0.848 |
| Gradient boosting | 0.545 | 0.537 | 0.383 | 0.554 | 0.258 | 0.933 | 0.848 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 495.2 | 0.0 |  |  |
| Ridge regression | 497.4 | -0.009 | 0.537 | 0.682 |
| Gradient boosting | 507.5 | -0.0503 | 0.494 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.0%
  P(up) | Gradient boosting        48.4%
  P(up) | historical base rate     52.6%
  expected return (ridge)          -0.02%
  80% range low                    -7.96%
  80% range high                   +8.60%
  daily volatility                 +6.46%
```

Best out-of-sample AUC **0.554**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.506 | 0.251 | 0.815 | 0.816 |
| Logistic regression | 0.541 | 0.508 | 0.068 | 0.534 | 0.254 | 0.333 | 0.816 |
| Gradient boosting | 0.508 | 0.508 | 0.517 | 0.53 | 0.263 | 0.051 | 0.816 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.3 | 0.0 |  |  |
| Ridge regression | 208.6 | -0.0228 | 0.514 | 0.959 |
| Gradient boosting | 212.1 | -0.0579 | 0.523 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.9%
  P(up) | Gradient boosting        43.4%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.20%
  80% range low                    -3.12%
  80% range high                   +3.64%
  daily volatility                 +2.63%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.475 | 0.25 |  | -0.088 |
| Logistic regression | 0.53 | 0.515 | 0.261 | 0.544 | 0.249 | -0.023 | -0.088 |
| Gradient boosting | 0.49 | 0.515 | 0.892 | 0.526 | 0.261 | -0.357 | -0.088 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.4 | 0.0 |  |  |
| Ridge regression | 363.6 | -0.0009 | 0.512 | 0.527 |
| Gradient boosting | 372.2 | -0.0489 | 0.528 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.2%
  P(up) | Gradient boosting        39.4%
  P(up) | historical base rate     48.7%
  expected return (ridge)          -0.42%
  80% range low                    -4.86%
  80% range high                   +4.23%
  daily volatility                 +3.56%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.517 | 0.459 | 0.251 | 0.162 | 0.163 |
| Logistic regression | 0.523 | 0.519 | 0.449 | 0.534 | 0.254 | 0.407 | 0.163 |
| Gradient boosting | 0.525 | 0.519 | 0.416 | 0.535 | 0.261 | 0.202 | 0.163 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 255.6 | 0.0 |  |  |
| Ridge regression | 256.5 | -0.0075 | 0.523 | 0.652 |
| Gradient boosting | 262.3 | -0.0528 | 0.506 | 0.961 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.1%
  P(up) | Gradient boosting        45.5%
  P(up) | historical base rate     54.0%
  expected return (ridge)          +0.45%
  80% range low                    -4.08%
  80% range high                   +5.20%
  daily volatility                 +3.60%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.499 | 0.501 | 0.551 | 0.457 | 0.25 | 0.6 | 0.6 |
| Logistic regression | 0.532 | 0.501 | 0.079 | 0.504 | 0.254 | 0.944 | 0.6 |
| Gradient boosting | 0.515 | 0.501 | 0.261 | 0.516 | 0.267 | 0.651 | 0.6 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.5 | 0.0 |  |  |
| Ridge regression | 379.1 | -0.0302 | 0.499 | 0.974 |
| Gradient boosting | 383.1 | -0.052 | 0.497 | 0.985 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.8%
  P(up) | Gradient boosting        43.7%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +0.05%
  80% range low                    -5.51%
  80% range high                   +5.95%
  daily volatility                 +4.47%
```

Best out-of-sample AUC **0.516**; smallest p-value against a naive baseline 0.079, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.448 | 0.25 | 0.589 | 0.59 |
| Logistic regression | 0.534 | 0.515 | 0.209 | 0.551 | 0.25 | 0.926 | 0.59 |
| Gradient boosting | 0.51 | 0.515 | 0.618 | 0.521 | 0.263 | 0.05 | 0.59 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.4 | 0.0 |  |  |
| Ridge regression | 216.3 | -0.0184 | 0.546 | 0.88 |
| Gradient boosting | 225.6 | -0.1074 | 0.508 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.9%
  P(up) | Gradient boosting        62.9%
  P(up) | historical base rate     51.4%
  expected return (ridge)          +0.27%
  80% range low                    -2.70%
  80% range high                   +3.32%
  daily volatility                 +2.34%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.468 | 0.25 | 0.456 | 0.457 |
| Logistic regression | 0.539 | 0.536 | 0.449 | 0.494 | 0.253 | 0.735 | 0.457 |
| Gradient boosting | 0.523 | 0.536 | 0.74 | 0.528 | 0.26 | 0.391 | 0.457 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.7 | 0.0 |  |  |
| Ridge regression | 262.1 | -0.0187 | 0.528 | 0.904 |
| Gradient boosting | 262.9 | -0.0244 | 0.514 | 0.902 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.1%
  P(up) | Gradient boosting        47.1%
  P(up) | historical base rate     55.1%
  expected return (ridge)          -0.38%
  80% range low                    -4.23%
  80% range high                   +3.63%
  daily volatility                 +3.08%
```

Best out-of-sample AUC **0.528**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 232 unseen days (2026-01-14 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.534 | 0.534 | 0.527 | 0.465 | 0.249 | 0.621 | 0.622 |
| Logistic regression | 0.504 | 0.534 | 0.838 | 0.512 | 0.257 | 0.288 | 0.622 |
| Gradient boosting | 0.534 | 0.534 | 0.527 | 0.53 | 0.269 | 1.049 | 0.622 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.6 | 0.0 |  |  |
| Ridge regression | 359.3 | -0.0502 | 0.543 | 0.874 |
| Gradient boosting | 364.9 | -0.083 | 0.526 | 0.936 |

Forecast for the next session:

```
  P(up) | Logistic regression      67.0%
  P(up) | Gradient boosting        74.1%
  P(up) | historical base rate     54.3%
  expected return (ridge)          -0.26%
  80% range low                    -6.09%
  80% range high                   +5.94%
  daily volatility                 +4.70%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 529 unseen days (2024-11-05 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.517 | 0.493 | 0.251 | 0.353 | 0.354 |
| Logistic regression | 0.471 | 0.503 | 0.936 | 0.494 | 0.26 | -0.076 | 0.354 |
| Gradient boosting | 0.48 | 0.503 | 0.861 | 0.474 | 0.274 | -0.062 | 0.354 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.9 | 0.0 |  |  |
| Ridge regression | 359.7 | -0.0448 | 0.473 | 0.985 |
| Gradient boosting | 360.9 | -0.0516 | 0.51 | 0.974 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.5%
  P(up) | Gradient boosting        63.9%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.16%
  80% range low                    -4.48%
  80% range high                   +5.03%
  daily volatility                 +3.70%
```

Best out-of-sample AUC **0.494**; smallest p-value against a naive baseline 0.861, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.506 | 0.506 | 0.517 | 0.48 | 0.251 | 0.33 | 0.331 |
| Logistic regression | 0.492 | 0.506 | 0.766 | 0.49 | 0.26 | 0.855 | 0.331 |
| Gradient boosting | 0.532 | 0.506 | 0.125 | 0.539 | 0.266 | 1.136 | 0.331 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 386.5 | 0.0 |  |  |
| Ridge regression | 390.2 | -0.0188 | 0.494 | 0.796 |
| Gradient boosting | 397.9 | -0.0594 | 0.499 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.5%
  P(up) | Gradient boosting        61.5%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.03%
  80% range low                    -4.23%
  80% range high                   +4.48%
  daily volatility                 +3.39%
```

Best out-of-sample AUC **0.539**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.469 | 0.25 | 1.003 | 1.003 |
| Logistic regression | 0.501 | 0.515 | 0.766 | 0.512 | 0.255 | 0.062 | 1.003 |
| Gradient boosting | 0.519 | 0.515 | 0.449 | 0.522 | 0.264 | 0.473 | 1.003 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 430.0 | 0.0 |  |  |
| Ridge regression | 435.8 | -0.0274 | 0.477 | 0.968 |
| Gradient boosting | 444.6 | -0.0691 | 0.521 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.4%
  P(up) | Gradient boosting        63.3%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.17%
  80% range low                    -8.80%
  80% range high                   +10.03%
  daily volatility                 +7.32%
```

Best out-of-sample AUC **0.522**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.525 | 0.517 | 0.467 | 0.25 | 0.858 | 0.859 |
| Logistic regression | 0.537 | 0.525 | 0.289 | 0.527 | 0.251 | 0.886 | 0.859 |
| Gradient boosting | 0.53 | 0.525 | 0.416 | 0.53 | 0.259 | 1.06 | 0.859 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 276.3 | 0.0 |  |  |
| Ridge regression | 275.8 | 0.0035 | 0.512 | 0.446 |
| Gradient boosting | 282.3 | -0.0439 | 0.506 | 0.925 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        54.5%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.04%
  80% range low                    -5.94%
  80% range high                   +6.39%
  daily volatility                 +4.81%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.289, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 549 unseen days (2024-10-08 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.486 | 0.514 | 0.907 | 0.47 | 0.251 |  | 1.747 |
| Logistic regression | 0.486 | 0.514 | 0.907 | 0.467 | 0.266 | 1.002 | 1.747 |
| Gradient boosting | 0.497 | 0.514 | 0.791 | 0.472 | 0.269 | 1.146 | 1.747 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.8 | 0.0 |  |  |
| Ridge regression | 689.5 | -0.0532 | 0.466 | 0.999 |
| Gradient boosting | 689.6 | -0.0538 | 0.457 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.2%
  P(up) | Gradient boosting        64.4%
  P(up) | historical base rate     49.4%
  expected return (ridge)          +0.21%
  80% range low                    -10.20%
  80% range high                   +11.84%
  daily volatility                 +8.56%
```

Best out-of-sample AUC **0.472**; smallest p-value against a naive baseline 0.791, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.85 | True | 93.14 | +42.9% | +17.9% | +17.9% | -5.9% | 26.3 | 91.49 | 97.74 | 88.18 | -3.6% | 109 | 9972.0 | 360.0 |  |
| LLY | 2 | +0.81 | True | 1331.11 | +35.6% | +20.0% | +30.2% | -7.8% | 25.9 | 1294.67 | 1431.4 | 1221.8 | -5.6% | 7 | 9063.0 | 510.0 |  |
| V | 3 | +0.79 | True | 418.96 | +23.9% | +27.3% | +23.1% | -4.7% | 24.7 | 414.7 | 440.6 | 397.87 | -4.1% | 24 | 9953.0 | 404.0 |  |
| AMD | 4 | +0.65 | True | 454.45 | +142.9% | -11.3% | +95.4% | -30.0% | 28.8 | 441.19 | 531.2 | 368.67 | -16.4% | 13 | 5735.0 | 943.0 |  |
| AAPL | 5 | +0.63 | True | 326.57 | +29.1% | +10.5% | +21.4% | -8.9% | 31.1 | 319.36 | 359.26 | 304.95 | -4.5% | 31 | 9900.0 | 447.0 |  |
| PG | 6 | +0.63 | True | 172.78 | +22.7% | +16.4% | +20.5% | -2.4% | 23.1 | 165.8 | 177.43 | 160.22 | -3.4% | 60 | 9948.0 | 334.0 |  |
| JNJ | 7 | +0.54 | True | 253.50 | +34.0% | +9.3% | +25.9% | -10.8% | 22.5 | 247.24 | 277.01 | 234.73 | -5.1% | 40 | 9890.0 | 501.0 |  |
| COST | 8 | +0.45 | True | 1013.51 | +30.2% | +8.2% | +19.7% | -8.3% | 40.7 | 993.98 | 1107.25 | 954.93 | -3.9% | 10 | 9940.0 | 391.0 |  |
| AMT | 9 | +0.34 | True | 195.61 | +10.1% | +9.2% | +31.0% | +0.0% | 28.0 | 186.06 | 196.0 | 177.27 | -4.7% | 53 | 9861.0 | 466.0 |  |
| AMZN | 10 | +0.25 | True | 250.29 | +15.8% | +5.4% | +35.0% | -11.9% | 23.7 | 241.96 | 268.28 | 225.3 | -6.9% | 41 | 9920.0 | 683.0 |  |
| IBM | 11 | -0.12 | True | 267.77 | -19.3% | +3.5% | +35.1% | -17.5% | 20.4 | 256.12 | 286.76 | 237.07 | -7.4% | 39 | 9989.0 | 743.0 |  |
| XOM | 12 | +0.66 | False | 146.90 | +45.5% | +5.7% | +27.3% | -21.1% | 12.3 | 143.26 | 163.64 | 135.97 | -5.1% | 69 | 9885.0 | 503.0 | below 200-day SMA |
| DELL | 13 | +0.61 | False | 322.70 | +148.2% | -22.8% | +97.5% | -45.1% | 10.1 | 293.67 | 376.93 | 235.6 | -19.8% | 17 | 4992.0 | 987.0 | below 200-day SMA |
| MSFT | 14 | +0.46 | False | 422.29 | +9.8% | +11.9% | +31.4% | -23.9% | 18.1 | 407.08 | 508.32 | 376.65 | -7.5% | 24 | 9770.0 | 730.0 | below 200-day SMA |
| LIN | 15 | +0.36 | False | 487.91 | +26.8% | -4.8% | +18.0% | -10.2% | 25.2 | 478.15 | 532.04 | 458.63 | -4.1% | 20 | 9563.0 | 390.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 112 trading days of history, needs 252); SPCX (only 130 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.2 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.2 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.2 | 0.6 | 5.4 | 6.3 | 4.7 | 0.7 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 3.7 | 2.1 | 4.3 | 4.8 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.8 | 0.8 | 3.9 | 4.6 | 4.7 | 0.9 |
| ETN | 4.5 | 4.1 | 2.4 | 1.9 | 5.3 | 7.1 | 4.7 | 2.2 |
| TSLA | 4.5 | 3.8 | 2.4 | 0.2 | 4.6 | 6.0 | 4.7 | 0.2 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.7 | 2.1 | 4.2 | 4.8 | 6.6 |
| IBM | 4.5 | 3.7 | 5.1 | 2.4 | 1.0 | 1.6 | 4.8 | 2.8 |
| GEV | 4.5 | 3.4 | 2.2 | 1.7 | 6.0 | 6.4 | 4.7 | 2.0 |
| CEG | 4.5 | 3.7 | 2.7 | 1.6 | 4.3 | 5.3 | 4.7 | 1.9 |
| VST | 4.5 | 3.5 | 2.4 | 0.1 | 5.0 | 5.9 | 4.7 | 0.1 |
| DELL | 4.5 | 2.2 | 1.5 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.0 | 0.0 | 5.9 | 7.6 | 4.6 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.7 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.6 | 8.1 | 1.2 | 3.8 | 4.9 | 9.4 |
| XOM | 4.5 | 6.3 | 0.0 | 17.9 | -0.6 | -1.2 | -0.0 | 20.7 |
| UNH | 4.5 | 5.0 | 7.0 | 3.5 | 0.4 | 1.3 | 4.8 | 4.0 |
| COST | 4.5 | 8.3 | 21.9 | 17.8 | -0.8 | -1.2 | 5.2 | 20.6 |
| TLT | 4.5 | 12.9 | 20.5 | 30.0 | 0.1 | 1.1 | 5.5 | 19.0 |
| GLD | 4.5 | 5.9 | 5.0 | 4.1 | 1.8 | 4.2 | 4.8 | 4.7 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.5% | 1.72 | 12.72 | 12.7% | BE |
| Inverse volatility | 20.0% | 2.06 | 16.66 | 7.6% | TSM |
| Risk parity | 14.6% | 2.39 | 20.96 | 5.5% | TLT |
| Minimum variance | 9.2% | 2.86 | 7.02 | 20.7% | XOM |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.76: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-16):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +50.7% | +30.0% | 1.52 | -24.5% |
| Inverse volatility | +34.4% | +21.5% | 1.48 | -16.3% |
| Risk parity | +26.6% | +16.5% | 1.52 | -11.4% |
| Minimum variance | +9.8% | +10.2% | 0.97 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,118 stock-days (18 watchlist stocks, 2021-12-21 to 2026-12-16), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 835 | -5.3% | +0.32% | 50% |
| down 1-3% | 2933 | -1.7% | +0.04% | 51% |
| within 1% | 10966 | +0.0% | +0.02% | 51% |
| up 1-3% | 3410 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 974 | +5.6% | -0.14% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-17 to 2026-12-15 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +41.8% a year (worst drawdown -35.9%) against +36.1% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.12 (95% block-bootstrap CI [-0.06, +0.30]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +36.1% | 34.6% | 1.06 | -41.3% |
| Board on the pre-market price | +41.8% | 34.5% | 1.19 | -35.9% |
| Equal-weight watchlist | +42.3% | 35.7% | 1.17 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
