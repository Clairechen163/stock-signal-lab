# stocklab report
Generated 2026-12-17 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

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

**Trading the labels** (2022-03-15 to 2026-12-16): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +33.4% | 34.4% | 1.01 | -47.9% | 99% | 6.7 |
| Equal-weight watchlist | +42.5% | 35.1% | 1.19 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +11.9% | 17.3% | 0.73 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.17, 95% block-bootstrap CI [-0.69, +0.31].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 240 | 51 | +0.3% | 59% | 0.74 |
| HOLD | 121 | 41 | -1.4% | 41% | 0.35 |
| WATCH | 184 | 53 | +1.6% | 55% | 0.35 |
| AVOID | 34 | 20 | +2.4% | 55% | 0.37 |
| REDUCE | 179 | 51 | -1.8% | 43% | 0.16 |
| SELL | 85 | 37 | -1.3% | 43% | 0.58 |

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
| below_sma50 | 5d | 1084 | +0.05% | +0.67% | -0.63% | 0.000 | 0.016 | 40% | 36% | useful |
| below_sma50 | 21d | 1074 | +2.17% | +3.00% | -0.83% | 0.015 | 0.085 | 40% | 36% | useful |
| below_sma50 | 63d | 1021 | +8.10% | +9.89% | -1.79% | 0.012 | 0.082 | 40% | 36% | useful |
| below_sma200 | 5d | 534 | -0.05% | +0.62% | -0.67% | 0.005 | 0.060 | 37% | 36% | useful |
| below_sma200 | 21d | 522 | +1.48% | +2.75% | -1.27% | 0.011 | 0.082 | 37% | 36% | useful |
| below_sma200 | 63d | 486 | +9.09% | +8.84% | +0.25% | 0.596 | 0.990 | 37% | 36% | no edge |
| death_cross | 5d | 159 | -1.00% | +0.67% | -1.67% | 0.001 | 0.016 | 37% | 36% | useful |
| death_cross | 21d | 152 | +2.18% | +2.87% | -0.69% | 0.259 | 0.709 | 37% | 36% | weak (not significant) |
| death_cross | 63d | 139 | +14.22% | +9.43% | +4.80% | 0.976 | 1.000 | 37% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.76% | -0.34% | 0.114 | 0.418 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.38% | -0.28% | 0.311 | 0.709 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.25% | -0.56% | 0.322 | 0.709 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.74% | +1.10% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 644 | +3.67% | +3.27% | +0.39% | 0.776 | 0.990 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.10% | -0.76% | 0.237 | 0.709 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1629 | +0.77% | +0.70% | +0.07% | 0.685 | 0.990 | 36% | 36% | no edge |
| macd_bearish | 21d | 1596 | +3.36% | +3.12% | +0.24% | 0.772 | 0.990 | 36% | 36% | no edge |
| macd_bearish | 63d | 1533 | +10.75% | +10.43% | +0.32% | 0.685 | 0.990 | 36% | 36% | no edge |
| distribution_cluster | 5d | 1059 | +0.99% | +0.71% | +0.28% | 0.936 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1051 | +2.39% | +3.16% | -0.77% | 0.027 | 0.130 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1006 | +9.82% | +10.58% | -0.76% | 0.185 | 0.610 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.21% | +0.69% | +0.52% | 0.991 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 740 | +3.41% | +2.97% | +0.44% | 0.813 | 0.993 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 686 | +12.43% | +9.85% | +2.58% | 0.994 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 407 | +0.93% | +0.82% | +0.12% | 0.631 | 0.990 | 51% | 36% | no edge |
| drawdown_20 | 21d | 403 | +2.55% | +3.66% | -1.11% | 0.072 | 0.299 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 379 | +13.22% | +12.43% | +0.78% | 0.686 | 0.990 | 51% | 36% | no edge |
| volatility_spike | 5d | 357 | +1.01% | +0.74% | +0.26% | 0.778 | 0.990 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.88% | +3.27% | -0.40% | 0.301 | 0.709 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.99% | -0.24% | 0.444 | 0.915 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1363 | +0.70% | +0.70% | -0.00% | 0.488 | 0.948 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1339 | +3.42% | +3.14% | +0.28% | 0.780 | 0.990 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1283 | +11.44% | +10.50% | +0.94% | 0.883 | 1.000 | 37% | 36% | no edge |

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

### AMD (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +568.6% | +57.4% | -63.0% | +59.7% | 1.06 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +326.0% | +41.4% | -39.1% | +51.0% | 0.93 | 1 | 67% | -0.12 | [-0.61, +0.37] | 0.61 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.35 | [-0.90, +0.18] | 0.22 |
| MACD > signal | +242.5% | +34.2% | -42.4% | +42.8% | 0.90 | 42 | 51% | -0.16 | [-0.75, +0.36] | 0.58 |
| RSI 30/70 | +54.9% | +11.0% | -54.7% | +34.5% | 0.47 | 3 | 34% | -0.58 | [-1.50, +0.35] | 0.22 |
| Trailing stop 20% | +187.7% | +28.7% | -58.9% | +51.6% | 0.75 | 11 | 73% | -0.31 | [-0.80, +0.13] | 0.18 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.25 | [-0.92, +0.39] | 0.45 |

### NVDA (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +837.7% | +70.7% | -50.1% | +52.0% | 1.28 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.15 | [-0.70, +0.32] | 0.54 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.18 | [-0.83, +0.50] | 0.64 |
| MACD > signal | +98.4% | +17.8% | -53.5% | +34.7% | 0.64 | 41 | 51% | -0.64 | [-1.38, +0.05] | 0.08 |
| RSI 30/70 | -8.8% | -2.2% | -36.3% | +22.8% | 0.01 | 1 | 5% | -1.28 | [-2.41, -0.22] | 0.02 |
| Trailing stop 20% | +787.0% | +68.4% | -36.6% | +44.8% | 1.39 | 7 | 89% | +0.10 | [-0.34, +0.56] | 0.67 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.12 | [-1.05, +0.73] | 0.78 |

### MRVL (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +233.9% | +33.4% | -61.3% | +68.6% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.32 | [-0.74, +0.11] | 0.14 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.27 | [-0.94, +0.27] | 0.37 |
| MACD > signal | +123.7% | +21.2% | -62.5% | +50.7% | 0.63 | 43 | 52% | -0.13 | [-0.84, +0.55] | 0.73 |
| RSI 30/70 | +65.7% | +12.8% | -32.1% | +32.7% | 0.53 | 2 | 22% | -0.23 | [-1.15, +0.74] | 0.66 |
| Trailing stop 20% | +72.0% | +13.8% | -53.3% | +56.7% | 0.51 | 15 | 75% | -0.25 | [-0.76, +0.24] | 0.33 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.23 | [-1.13, +0.56] | 0.60 |

### GOOG (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +158.8% | +25.5% | -35.0% | +31.9% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.11 | [-0.43, +0.58] | 0.66 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.13 | [-0.82, +0.50] | 0.73 |
| MACD > signal | +21.6% | +4.8% | -26.1% | +22.3% | 0.32 | 44 | 51% | -0.55 | [-1.21, +0.13] | 0.10 |
| RSI 30/70 | +38.7% | +8.1% | -19.5% | +17.5% | 0.53 | 4 | 25% | -0.34 | [-1.19, +0.62] | 0.46 |
| Trailing stop 20% | +60.5% | +12.0% | -40.4% | +29.4% | 0.53 | 6 | 90% | -0.34 | [-0.81, +0.07] | 0.12 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.11 | [-0.68, +0.94] | 0.78 |

### FSLR (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +4.4% | +1.0% | -60.0% | +55.3% | 0.29 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +4.5% | +1.1% | -51.1% | +41.2% | 0.23 | 4 | 57% | -0.06 | [-0.71, +0.50] | 0.84 |
| Close > 50-day SMA | +23.5% | +5.2% | -46.8% | +39.8% | 0.32 | 29 | 48% | +0.03 | [-0.57, +0.57] | 0.92 |
| MACD > signal | -62.9% | -21.1% | -74.1% | +40.9% | -0.38 | 48 | 50% | -0.67 | [-1.36, -0.04] | 0.05 |
| RSI 30/70 | +20.3% | +4.5% | -42.8% | +31.2% | 0.29 | 2 | 29% | -0.00 | [-0.92, +0.79] | 1.00 |
| Trailing stop 20% | -6.4% | -1.6% | -57.9% | +45.0% | 0.19 | 12 | 67% | -0.10 | [-0.67, +0.36] | 0.71 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.28 | [-1.13, +0.47] | 0.51 |

### ETN (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +131.4% | +22.2% | -34.5% | +34.7% | 0.75 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.29 | [-0.71, +0.08] | 0.15 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.31 | [-0.92, +0.31] | 0.34 |
| MACD > signal | +22.7% | +5.0% | -31.4% | +22.8% | 0.33 | 48 | 51% | -0.42 | [-1.10, +0.32] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.39 | [-1.33, +0.70] | 0.44 |
| Trailing stop 20% | +171.8% | +27.0% | -23.6% | +30.6% | 0.94 | 2 | 92% | +0.18 | [-0.06, +0.46] | 0.19 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.40 | [-1.21, +0.46] | 0.36 |

### TSLA (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +50.9% | +10.3% | -55.1% | +58.6% | 0.46 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -34.9% | -9.7% | -62.9% | +40.5% | -0.05 | 4 | 48% | -0.51 | [-1.41, +0.25] | 0.21 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.06 | [-0.80, +0.73] | 0.87 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.61 | [-0.05, +1.32] | 0.09 |
| RSI 30/70 | +41.2% | +8.6% | -52.7% | +41.5% | 0.40 | 4 | 45% | -0.05 | [-0.75, +0.70] | 0.88 |
| Trailing stop 20% | +18.0% | +4.0% | -47.9% | +46.3% | 0.32 | 11 | 73% | -0.14 | [-0.78, +0.47] | 0.64 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.02 | [-0.91, +0.95] | 0.98 |

### AMZN (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +106.8% | +19.0% | -32.4% | +34.0% | 0.68 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +28.7% | +6.2% | -41.4% | +28.3% | 0.35 | 2 | 76% | -0.33 | [-0.93, +0.21] | 0.26 |
| Close > 50-day SMA | +17.8% | +4.0% | -47.1% | +23.4% | 0.28 | 37 | 63% | -0.40 | [-1.10, +0.30] | 0.28 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.63 | [-1.38, +0.04] | 0.09 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.16 | [-0.58, +0.92] | 0.68 |
| Trailing stop 20% | +71.8% | +13.8% | -27.6% | +30.3% | 0.58 | 3 | 88% | -0.10 | [-0.46, +0.28] | 0.54 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.56 | [-1.46, +0.26] | 0.23 |

### IBM (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +146.9% | +24.1% | -37.5% | +32.1% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +65.0% | +12.7% | -28.7% | +22.7% | 0.64 | 2 | 71% | -0.20 | [-0.86, +0.52] | 0.58 |
| Close > 50-day SMA | +57.9% | +11.5% | -43.2% | +26.0% | 0.55 | 28 | 61% | -0.28 | [-0.72, +0.29] | 0.28 |
| MACD > signal | +130.5% | +22.1% | -43.1% | +24.6% | 0.94 | 30 | 51% | +0.10 | [-0.50, +0.89] | 0.79 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.50 | [-0.62, +1.42] | 0.30 |
| Trailing stop 20% | +87.5% | +16.2% | -45.9% | +30.9% | 0.64 | 3 | 92% | -0.19 | [-0.43, +0.01] | 0.08 |
| Volume breakout | +53.0% | +10.7% | -31.5% | +17.6% | 0.66 | 11 | 41% | -0.17 | [-1.09, +0.76] | 0.69 |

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

### VST (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +501.5% | +53.5% | -48.8% | +52.3% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +463.4% | +51.1% | -48.8% | +43.6% | 1.17 | 3 | 66% | +0.08 | [-0.25, +0.54] | 0.68 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.62 | [-1.26, -0.00] | 0.06 |
| MACD > signal | +68.5% | +13.3% | -49.9% | +37.4% | 0.53 | 47 | 51% | -0.56 | [-1.16, +0.17] | 0.08 |
| RSI 30/70 | +147.9% | +24.2% | -27.3% | +24.8% | 1.00 | 2 | 12% | -0.09 | [-1.00, +0.76] | 0.83 |
| Trailing stop 20% | +240.1% | +34.0% | -56.3% | +44.3% | 0.89 | 9 | 86% | -0.20 | [-0.64, +0.24] | 0.38 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.09 | [-0.66, +0.92] | 0.83 |

### DELL (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +825.4% | +70.1% | -59.6% | +60.2% | 1.18 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +389.0% | +46.1% | -52.7% | +53.5% | 0.97 | 3 | 71% | -0.21 | [-0.68, +0.25] | 0.36 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.35 | [-0.15, +0.89] | 0.17 |
| MACD > signal | +143.0% | +23.6% | -57.7% | +44.1% | 0.69 | 45 | 53% | -0.48 | [-1.18, +0.17] | 0.16 |
| RSI 30/70 | +130.0% | +22.0% | -25.6% | +29.1% | 0.82 | 4 | 18% | -0.35 | [-1.31, +0.56] | 0.45 |
| Trailing stop 20% | +973.0% | +76.3% | -55.9% | +51.2% | 1.35 | 7 | 80% | +0.18 | [-0.24, +0.58] | 0.41 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.11 | [-0.79, +0.50] | 0.75 |

### TSM (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +376.6% | +45.2% | -36.8% | +40.6% | 1.12 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.41 | [-0.89, +0.05] | 0.10 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.16 | [-0.74, +0.45] | 0.62 |
| MACD > signal | +95.1% | +17.3% | -32.1% | +29.0% | 0.70 | 46 | 50% | -0.42 | [-1.00, +0.19] | 0.14 |
| RSI 30/70 | +39.5% | +8.3% | -23.0% | +19.4% | 0.51 | 3 | 14% | -0.62 | [-1.48, +0.28] | 0.15 |
| Trailing stop 20% | +301.6% | +39.4% | -30.6% | +37.0% | 1.08 | 5 | 91% | -0.04 | [-0.42, +0.33] | 0.84 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.47 | [-1.34, +0.35] | 0.23 |

### BE (2022-10-04 to 2026-12-16)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +833.9% | +70.5% | -66.5% | +91.7% | 1.02 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +411.8% | +47.7% | -67.6% | +76.5% | 0.89 | 5 | 62% | -0.14 | [-0.77, +0.44] | 0.65 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.16 | [-0.70, +0.35] | 0.56 |
| MACD > signal | +121.1% | +20.9% | -60.0% | +66.3% | 0.60 | 43 | 51% | -0.43 | [-1.18, +0.19] | 0.22 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.33 | [-1.20, +0.53] | 0.46 |
| Trailing stop 20% | +101.2% | +18.2% | -64.3% | +73.9% | 0.58 | 20 | 60% | -0.45 | [-0.98, +0.06] | 0.09 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.28 | [-1.05, +0.37] | 0.47 |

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

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.525 | 0.739 | 0.49 | 0.25 | 1.053 | 0.996 |
| Logistic regression | 0.495 | 0.525 | 0.932 | 0.474 | 0.258 | 0.566 | 0.996 |
| Gradient boosting | 0.505 | 0.525 | 0.837 | 0.519 | 0.262 | 0.989 | 0.996 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 422.1 | 0.0 |  |  |
| Ridge regression | 425.9 | -0.0184 | 0.476 | 0.817 |
| Gradient boosting | 430.0 | -0.0378 | 0.498 | 0.964 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.0%
  P(up) | Gradient boosting        42.3%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.40%
  80% range low                    -7.54%
  80% range high                   +9.03%
  daily volatility                 +6.43%
```

Best out-of-sample AUC **0.519**; smallest p-value against a naive baseline 0.817, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.519 | 0.251 | 0.218 | 0.218 |
| Logistic regression | 0.491 | 0.509 | 0.815 | 0.509 | 0.258 | 0.189 | 0.218 |
| Gradient boosting | 0.498 | 0.509 | 0.71 | 0.481 | 0.272 | 0.155 | 0.218 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 313.1 | 0.0 |  |  |
| Ridge regression | 314.9 | -0.0113 | 0.504 | 0.63 |
| Gradient boosting | 319.6 | -0.0416 | 0.515 | 0.797 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.7%
  P(up) | Gradient boosting        49.2%
  P(up) | historical base rate     53.3%
  expected return (ridge)          -0.25%
  80% range low                    -9.74%
  80% range high                   +10.23%
  daily volatility                 +7.80%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.630, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.475 | 0.249 | 0.842 | 0.842 |
| Logistic regression | 0.533 | 0.536 | 0.585 | 0.55 | 0.252 | 0.863 | 0.842 |
| Gradient boosting | 0.545 | 0.536 | 0.351 | 0.554 | 0.258 | 0.676 | 0.842 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 494.7 | 0.0 |  |  |
| Ridge regression | 498.3 | -0.0145 | 0.529 | 0.779 |
| Gradient boosting | 504.5 | -0.0398 | 0.511 | 0.955 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.2%
  P(up) | Gradient boosting        55.3%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -0.01%
  80% range low                    -7.95%
  80% range high                   +8.62%
  daily volatility                 +6.46%
```

Best out-of-sample AUC **0.554**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.505 | 0.251 | 0.826 | 0.826 |
| Logistic regression | 0.553 | 0.509 | 0.022 | 0.539 | 0.253 | 0.63 | 0.826 |
| Gradient boosting | 0.509 | 0.509 | 0.517 | 0.527 | 0.264 | 0.203 | 0.826 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 206.1 | 0.0 |  |  |
| Ridge regression | 208.4 | -0.0221 | 0.516 | 0.949 |
| Gradient boosting | 212.5 | -0.0627 | 0.52 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.7%
  P(up) | Gradient boosting        45.2%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.20%
  80% range low                    -3.12%
  80% range high                   +3.64%
  daily volatility                 +2.63%
```

Best out-of-sample AUC **0.539**; smallest p-value against a naive baseline 0.022, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.47 | 0.25 |  | -0.102 |
| Logistic regression | 0.529 | 0.516 | 0.29 | 0.544 | 0.249 | -0.107 | -0.102 |
| Gradient boosting | 0.504 | 0.516 | 0.739 | 0.528 | 0.26 | 0.142 | -0.102 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.2 | 0.0 |  |  |
| Ridge regression | 363.5 | -0.0017 | 0.504 | 0.551 |
| Gradient boosting | 371.2 | -0.0446 | 0.518 | 0.984 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.3%
  P(up) | Gradient boosting        45.7%
  P(up) | historical base rate     48.7%
  expected return (ridge)          -0.40%
  80% range low                    -4.84%
  80% range high                   +4.25%
  daily volatility                 +3.56%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.452 | 0.251 | 0.165 | 0.166 |
| Logistic regression | 0.529 | 0.52 | 0.351 | 0.527 | 0.254 | 0.446 | 0.166 |
| Gradient boosting | 0.515 | 0.52 | 0.618 | 0.527 | 0.261 | 0.067 | 0.166 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 255.4 | 0.0 |  |  |
| Ridge regression | 257.1 | -0.0137 | 0.527 | 0.767 |
| Gradient boosting | 263.0 | -0.0607 | 0.496 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.4%
  P(up) | Gradient boosting        43.2%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +0.46%
  80% range low                    -4.07%
  80% range high                   +5.21%
  daily volatility                 +3.60%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.498 | 0.5 | 0.551 | 0.448 | 0.25 | 0.478 | 0.611 |
| Logistic regression | 0.507 | 0.5 | 0.383 | 0.499 | 0.255 | 0.477 | 0.611 |
| Gradient boosting | 0.522 | 0.5 | 0.163 | 0.527 | 0.263 | 0.711 | 0.611 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.2 | 0.0 |  |  |
| Ridge regression | 379.7 | -0.0351 | 0.504 | 0.987 |
| Gradient boosting | 383.1 | -0.0537 | 0.509 | 0.993 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.0%
  P(up) | Gradient boosting        51.9%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +0.06%
  80% range low                    -5.51%
  80% range high                   +5.96%
  daily volatility                 +4.47%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.444 | 0.25 | 0.603 | 0.604 |
| Logistic regression | 0.54 | 0.516 | 0.143 | 0.553 | 0.25 | 0.958 | 0.604 |
| Gradient boosting | 0.52 | 0.516 | 0.449 | 0.521 | 0.264 | 0.177 | 0.604 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.2 | 0.0 |  |  |
| Ridge regression | 216.5 | -0.0217 | 0.555 | 0.901 |
| Gradient boosting | 225.3 | -0.106 | 0.511 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.0%
  P(up) | Gradient boosting        65.8%
  P(up) | historical base rate     51.3%
  expected return (ridge)          +0.27%
  80% range low                    -2.70%
  80% range high                   +3.32%
  daily volatility                 +2.34%
```

Best out-of-sample AUC **0.553**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.478 | 0.249 | 0.463 | 0.464 |
| Logistic regression | 0.549 | 0.536 | 0.289 | 0.499 | 0.252 | 0.92 | 0.464 |
| Gradient boosting | 0.515 | 0.536 | 0.857 | 0.523 | 0.259 | 0.527 | 0.464 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.5 | 0.0 |  |  |
| Ridge regression | 261.8 | -0.0178 | 0.536 | 0.896 |
| Gradient boosting | 262.1 | -0.0198 | 0.509 | 0.848 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.0%
  P(up) | Gradient boosting        50.3%
  P(up) | historical base rate     55.1%
  expected return (ridge)          -0.37%
  80% range low                    -4.23%
  80% range high                   +3.63%
  daily volatility                 +3.08%
```

Best out-of-sample AUC **0.523**; smallest p-value against a naive baseline 0.289, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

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
| Gradient boosting | 365.0 | -0.084 | 0.526 | 0.938 |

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
| Gradient boosting | 360.9 | -0.0517 | 0.51 | 0.974 |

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

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.47 | 0.252 | 0.311 | 0.311 |
| Logistic regression | 0.485 | 0.505 | 0.837 | 0.484 | 0.262 | 0.797 | 0.311 |
| Gradient boosting | 0.536 | 0.505 | 0.08 | 0.541 | 0.265 | 0.684 | 0.311 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 386.4 | 0.0 |  |  |
| Ridge regression | 392.0 | -0.0292 | 0.495 | 0.892 |
| Gradient boosting | 399.2 | -0.0676 | 0.495 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.4%
  P(up) | Gradient boosting        67.3%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.02%
  80% range low                    -4.24%
  80% range high                   +4.47%
  daily volatility                 +3.39%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.471 | 0.25 | 1.018 | 1.018 |
| Logistic regression | 0.491 | 0.516 | 0.892 | 0.511 | 0.255 | -0.106 | 1.018 |
| Gradient boosting | 0.498 | 0.516 | 0.815 | 0.507 | 0.267 | 0.111 | 1.018 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 429.7 | 0.0 |  |  |
| Ridge regression | 436.7 | -0.0325 | 0.485 | 0.988 |
| Gradient boosting | 444.1 | -0.0682 | 0.525 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.5%
  P(up) | Gradient boosting        63.3%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.19%
  80% range low                    -8.78%
  80% range high                   +10.05%
  daily volatility                 +7.32%
```

Best out-of-sample AUC **0.511**; smallest p-value against a naive baseline 0.815, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.525 | 0.517 | 0.466 | 0.25 | 0.866 | 0.866 |
| Logistic regression | 0.535 | 0.525 | 0.351 | 0.529 | 0.251 | 0.921 | 0.866 |
| Gradient boosting | 0.507 | 0.525 | 0.815 | 0.537 | 0.257 | 0.498 | 0.866 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 276.1 | 0.0 |  |  |
| Ridge regression | 275.7 | 0.0024 | 0.52 | 0.463 |
| Gradient boosting | 283.1 | -0.0517 | 0.495 | 0.952 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        57.3%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.03%
  80% range low                    -5.94%
  80% range high                   +6.39%
  daily volatility                 +4.81%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-07 to 2026-12-15).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.487 | 0.513 | 0.892 | 0.473 | 0.251 |  | 1.741 |
| Logistic regression | 0.482 | 0.513 | 0.932 | 0.468 | 0.266 | 1.002 | 1.741 |
| Gradient boosting | 0.476 | 0.513 | 0.96 | 0.475 | 0.269 | 0.744 | 1.741 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.2 | 0.0 |  |  |
| Ridge regression | 688.5 | -0.0521 | 0.465 | 0.998 |
| Gradient boosting | 688.4 | -0.0518 | 0.473 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.2%
  P(up) | Gradient boosting        62.3%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +0.21%
  80% range low                    -10.21%
  80% range high                   +11.83%
  daily volatility                 +8.56%
```

Best out-of-sample AUC **0.475**; smallest p-value against a naive baseline 0.932, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.85 | True | 93.14 | +42.9% | +17.9% | +17.9% | -5.9% | 26.4 | 91.49 | 97.74 | 88.18 | -3.6% | 109 | 9972.0 | 360.0 |  |
| LLY | 2 | +0.80 | True | 1331.11 | +35.6% | +20.0% | +30.2% | -7.8% | 26.0 | 1294.67 | 1431.4 | 1221.8 | -5.6% | 7 | 9063.0 | 510.0 |  |
| V | 3 | +0.79 | True | 418.96 | +23.9% | +27.3% | +23.1% | -4.7% | 24.4 | 414.7 | 440.6 | 397.87 | -4.1% | 24 | 9953.0 | 404.0 |  |
| AMD | 4 | +0.66 | True | 454.45 | +142.9% | -11.3% | +95.4% | -30.0% | 25.8 | 441.19 | 531.2 | 368.67 | -16.4% | 13 | 5735.0 | 943.0 |  |
| AAPL | 5 | +0.62 | True | 326.57 | +29.1% | +10.5% | +21.4% | -8.9% | 30.9 | 319.36 | 359.26 | 304.95 | -4.5% | 31 | 9900.0 | 447.0 |  |
| PG | 6 | +0.62 | True | 172.78 | +22.7% | +16.4% | +20.5% | -2.4% | 23.2 | 165.8 | 177.43 | 160.22 | -3.4% | 60 | 9948.0 | 334.0 |  |
| JNJ | 7 | +0.54 | True | 253.50 | +34.0% | +9.3% | +25.9% | -10.8% | 22.5 | 247.24 | 277.01 | 234.73 | -5.1% | 40 | 9890.0 | 501.0 |  |
| COST | 8 | +0.45 | True | 1013.51 | +30.2% | +8.2% | +19.7% | -8.3% | 40.4 | 993.98 | 1107.25 | 954.93 | -3.9% | 10 | 9940.0 | 391.0 |  |
| AMT | 9 | +0.33 | True | 195.61 | +10.1% | +9.2% | +31.0% | +0.0% | 28.0 | 186.06 | 196.0 | 177.27 | -4.7% | 53 | 9861.0 | 466.0 |  |
| AMZN | 10 | +0.25 | True | 250.29 | +15.8% | +5.4% | +35.0% | -11.9% | 22.9 | 241.96 | 268.28 | 225.3 | -6.9% | 41 | 9920.0 | 683.0 |  |
| IBM | 11 | -0.12 | True | 267.77 | -19.3% | +3.5% | +35.1% | -17.5% | 20.2 | 256.12 | 286.76 | 237.07 | -7.4% | 39 | 9989.0 | 743.0 |  |
| XOM | 12 | +0.65 | False | 146.90 | +45.5% | +5.7% | +27.3% | -21.1% | 12.0 | 143.26 | 163.64 | 135.97 | -5.1% | 69 | 9885.0 | 503.0 | below 200-day SMA |
| DELL | 13 | +0.62 | False | 322.70 | +148.2% | -22.8% | +97.5% | -45.1% | 9.3 | 293.67 | 376.93 | 235.6 | -19.8% | 17 | 4992.0 | 987.0 | below 200-day SMA |
| MSFT | 14 | +0.46 | False | 422.29 | +9.8% | +11.9% | +31.4% | -23.9% | 17.4 | 407.08 | 508.32 | 376.65 | -7.5% | 24 | 9770.0 | 730.0 | below 200-day SMA |
| LIN | 15 | +0.35 | False | 487.91 | +26.8% | -4.8% | +18.0% | -10.2% | 24.9 | 478.15 | 532.04 | 458.63 | -4.1% | 20 | 9563.0 | 390.0 | below 200-day SMA |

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

Across 19,131 stock-days (18 watchlist stocks, 2021-12-20 to 2026-12-16), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2943 | -1.7% | +0.04% | 51% |
| within 1% | 10967 | +0.0% | +0.02% | 51% |
| up 1-3% | 3410 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 974 | +5.6% | -0.14% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-16 to 2026-12-15 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +37.6% a year (worst drawdown -38.3%) against +29.8% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.03, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +29.8% | 35.6% | 0.91 | -46.4% |
| Board on the pre-market price | +37.6% | 35.1% | 1.09 | -38.3% |
| Equal-weight watchlist | +42.9% | 35.7% | 1.18 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
