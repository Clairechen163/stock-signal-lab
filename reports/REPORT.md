# stocklab report
Generated 2026-12-05 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-04 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| TSLA | BUY | 410.65 | -3.3% | +6.6% | 5/18 | 2/15 | 390.34 | 425.61 | 354.40 | buy rank 5/18; +8% vs 200-day average; distribution days, volatility spike |
| IBM | BUY | 270.61 | -1.5% | +7.1% | 6/18 | 2/15 | 243.63 | 275.22 | 226.81 | buy rank 6/18; +12% vs 200-day average; death cross |
| AMZN | WATCH | 254.52 | -1.6% | -4.3% | 3/18 | 3/15 | 244.87 | 271.41 | 225.56 | +3% vs 200-day average; below 50-day, MACD bearish, distribution days |
| SPCX | AVOID* | 132.01 | -4.9% | -2.9% | 7/18 | 3/10 |  |  |  | -9% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 122 days of history) |
| SKHY | AVOID* | 132.32 | -5.8% | -7.5% | 16/18 | 3/10 |  |  |  | -10% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 104 days of history) |
| AMD | REDUCE | 451.14 | -8.0% | -7.7% | 1/18 | 6/15 |  |  |  | +2% vs 200-day average; below 50-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| DELL | REDUCE | 355.17 | -5.6% | -4.6% | 2/18 | 6/15 |  |  |  | -1% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 358.41 | -4.7% | -9.4% | 4/18 | 6/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| BE | REDUCE | 215.51 | -5.1% | +7.5% | 8/18 | 7/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 342.78 | -3.7% | -2.6% | 9/18 | 8/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| GEV | REDUCE | 785.17 | -6.7% | -5.7% | 10/18 | 7/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 281.75 | -2.1% | -1.9% | 11/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| CEG | REDUCE | 248.05 | -5.9% | +1.1% | 12/18 | 7/15 |  |  |  | -10% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 151.91 | -5.9% | -4.9% | 13/18 | 6/15 |  |  |  | -21% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| VST | REDUCE | 129.05 | -3.5% | +7.3% | 14/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 201.43 | -7.4% | -9.8% | 17/18 | 6/15 |  |  |  | -23% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| NVDA | SELL | 138.81 | -7.8% | -30.5% | 15/18 | 12/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, high-volume breakdown, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 149.66 | -2.3% | -23.1% | 18/18 | 9/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-02 to 2026-12-04): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +35.2% | 34.3% | 1.05 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +44.2% | 35.1% | 1.22 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.9% | 17.4% | 0.79 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.17, 95% block-bootstrap CI [-0.65, +0.28].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 247 | 54 | +0.7% | 59% | 0.49 |
| HOLD | 116 | 41 | -0.6% | 41% | 0.66 |
| WATCH | 173 | 49 | -0.1% | 45% | 0.92 |
| AVOID | 50 | 22 | -1.0% | 55% | 0.58 |
| REDUCE | 157 | 50 | -1.8% | 32% | 0.30 |
| SELL | 98 | 35 | +0.3% | 43% | 0.91 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 6/15, close 201.43 on 2026-12-04)
  RSI 44 | -58.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 266.85  (price is below, -24.5%)
    200-day SMA                261.62  (price is below, -23.0%)
    Chandelier stop            167.62  (price is above, +20.2%)
```

```
AMD  REDUCE  (score 6/15, close 451.14 on 2026-12-04)
  RSI 46 | -30.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 530.90  (price is below, -15.0%)
    Chandelier stop            470.75  (price is below, -4.2%)
    200-day SMA                440.37  (price is above, +2.4%)
```

```
NVDA  EXIT  (score 12/15, close 138.81 on 2026-12-04)
  RSI 35 | -41.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [volume] Down day closing below the 50-day average on 1.5x+ average volume (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                201.22  (price is below, -31.0%)
    50-day SMA                 194.41  (price is below, -28.6%)
    Chandelier stop            171.89  (price is below, -19.2%)
```

```
MRVL  REDUCE  (score 6/15, close 151.91 on 2026-12-04)
  RSI 45 | -52.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 202.64  (price is below, -25.0%)
    200-day SMA                191.50  (price is below, -20.7%)
    Chandelier stop            130.51  (price is above, +16.4%)
```

```
GOOG  REDUCE  (score 7/15, close 281.75 on 2026-12-04)
  RSI 45 | -29.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                333.31  (price is below, -15.5%)
    50-day SMA                 308.45  (price is below, -8.7%)
    Chandelier stop            269.17  (price is above, +4.7%)
```

```
FSLR  EXIT  (score 9/15, close 149.66 on 2026-12-04)
  RSI 39 | -53.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                207.66  (price is below, -27.9%)
    Chandelier stop            189.37  (price is below, -21.0%)
    50-day SMA                 170.70  (price is below, -12.3%)
```

```
SKHY  WATCH  (score 3/10, close 132.32 on 2026-12-04)
  RSI 50 | -33.4% from high since listing
  Only 104 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 146.55  (price is below, -9.7%)
    Chandelier stop            119.90  (price is above, +10.4%)
```

```
ETN  REDUCE  (score 8/15, close 342.78 on 2026-12-04)
  RSI 47 | -25.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                392.97  (price is below, -12.8%)
    50-day SMA                 377.13  (price is below, -9.1%)
    Chandelier stop            327.54  (price is above, +4.7%)
```

```
TSLA  HOLD  (score 2/15, close 410.65 on 2026-12-04)
  RSI 57 | -16.2% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 382.28  (price is above, +7.4%)
    200-day SMA                381.15  (price is above, +7.7%)
    Chandelier stop            376.59  (price is above, +9.0%)
```

```
SPCX  WATCH  (score 3/10, close 132.01 on 2026-12-04)
  RSI 45 | -37.6% from high since listing
  Only 122 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 144.78  (price is below, -8.8%)
    Chandelier stop            123.92  (price is above, +6.5%)
```

```
AMZN  WATCH  (score 3/15, close 254.52 on 2026-12-04)
  RSI 48 | -10.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 255.80  (price is below, -0.5%)
    200-day SMA                247.47  (price is above, +2.8%)
    Chandelier stop            246.38  (price is above, +3.3%)
```

```
IBM  HOLD  (score 2/15, close 270.61 on 2026-12-04)
  RSI 69 | -16.6% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
  Levels to watch:
    Chandelier stop            255.05  (price is above, +6.1%)
    200-day SMA                240.91  (price is above, +12.3%)
    50-day SMA                 238.79  (price is above, +13.3%)
```

```
GEV  REDUCE  (score 7/15, close 785.17 on 2026-12-04)
  RSI 47 | -33.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                949.53  (price is below, -17.3%)
    50-day SMA                 865.48  (price is below, -9.3%)
    Chandelier stop            725.89  (price is above, +8.2%)
```

```
CEG  REDUCE  (score 7/15, close 248.05 on 2026-12-04)
  RSI 46 | -34.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                275.99  (price is below, -10.1%)
    50-day SMA                 263.58  (price is below, -5.9%)
    Chandelier stop            245.95  (price is above, +0.9%)
```

```
VST  REDUCE  (score 7/15, close 129.05 on 2026-12-04)
  RSI 48 | -28.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                149.33  (price is below, -13.6%)
    50-day SMA                 138.30  (price is below, -6.7%)
    Chandelier stop            117.77  (price is above, +9.6%)
```

```
DELL  REDUCE  (score 6/15, close 355.17 on 2026-12-04)
  RSI 48 | -39.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 430.97  (price is below, -17.6%)
    200-day SMA                357.16  (price is below, -0.6%)
    Chandelier stop            294.63  (price is above, +20.5%)
```

```
TSM  REDUCE  (score 6/15, close 358.41 on 2026-12-04)
  RSI 44 | -26.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 409.11  (price is below, -12.4%)
    200-day SMA                402.35  (price is below, -10.9%)
    Chandelier stop            356.88  (price is above, +0.4%)
```

```
BE  REDUCE  (score 7/15, close 215.51 on 2026-12-04)
  RSI 55 | -37.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                225.82  (price is below, -4.6%)
    50-day SMA                 220.11  (price is below, -2.1%)
    Chandelier stop            170.58  (price is above, +26.3%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1085 | +0.25% | +0.70% | -0.46% | 0.008 | 0.110 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1069 | +2.14% | +3.09% | -0.95% | 0.010 | 0.110 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1008 | +8.48% | +10.02% | -1.53% | 0.024 | 0.198 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 530 | +0.41% | +0.65% | -0.24% | 0.187 | 0.561 | 37% | 36% | weak (not significant) |
| below_sma200 | 21d | 513 | +1.20% | +2.80% | -1.60% | 0.000 | 0.016 | 37% | 36% | useful |
| below_sma200 | 63d | 479 | +9.34% | +8.88% | +0.46% | 0.657 | 0.964 | 37% | 36% | no edge |
| death_cross | 5d | 158 | +0.01% | +0.68% | -0.67% | 0.080 | 0.365 | 38% | 36% | weak (not significant) |
| death_cross | 21d | 152 | +1.73% | +2.95% | -1.22% | 0.123 | 0.451 | 38% | 36% | weak (not significant) |
| death_cross | 63d | 141 | +13.97% | +9.50% | +4.48% | 0.969 | 1.000 | 38% | 36% | no edge |
| rsi_divergence | 5d | 505 | +0.43% | +0.80% | -0.37% | 0.088 | 0.365 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 501 | +3.13% | +3.48% | -0.36% | 0.275 | 0.698 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.46% | -0.63% | 0.297 | 0.700 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 647 | +1.83% | +0.79% | +1.05% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.68% | +3.38% | +0.29% | 0.710 | 0.964 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.31% | -0.96% | 0.180 | 0.561 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1650 | +0.83% | +0.74% | +0.09% | 0.713 | 0.964 | 35% | 36% | no edge |
| macd_bearish | 21d | 1613 | +3.30% | +3.20% | +0.10% | 0.609 | 0.964 | 35% | 36% | no edge |
| macd_bearish | 63d | 1548 | +11.02% | +10.56% | +0.46% | 0.760 | 0.964 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1072 | +0.84% | +0.75% | +0.09% | 0.692 | 0.964 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1062 | +2.65% | +3.23% | -0.58% | 0.084 | 0.365 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1013 | +10.08% | +10.67% | -0.59% | 0.239 | 0.658 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 783 | +1.19% | +0.70% | +0.48% | 0.983 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 748 | +3.54% | +3.05% | +0.50% | 0.848 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 694 | +12.75% | +9.97% | +2.77% | 1.000 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 409 | +1.34% | +0.86% | +0.48% | 0.911 | 1.000 | 51% | 36% | no edge |
| drawdown_20 | 21d | 403 | +2.38% | +3.73% | -1.35% | 0.042 | 0.277 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 377 | +13.54% | +12.60% | +0.94% | 0.721 | 0.964 | 51% | 36% | no edge |
| volatility_spike | 5d | 358 | +1.02% | +0.78% | +0.24% | 0.756 | 0.964 | 47% | 36% | no edge |
| volatility_spike | 21d | 334 | +3.15% | +3.34% | -0.18% | 0.403 | 0.831 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.21% | -0.46% | 0.389 | 0.831 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1380 | +0.73% | +0.74% | -0.01% | 0.477 | 0.925 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1350 | +3.38% | +3.21% | +0.17% | 0.672 | 0.964 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1290 | +11.71% | +10.63% | +1.07% | 0.925 | 1.000 | 37% | 36% | no edge |

**1 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 104 trading days of history, needs 452); SPCX (only 122 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +40.2% | +19.3% | -63.2% | +99.2% | 0.67 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -69.2% | -46.0% | -74.0% | +90.3% | -0.23 | 2 | 76% | -0.90 | [-1.81, -0.21] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.8% | 0.40 | 10 | 50% | -0.27 | [-1.30, +0.64] | 0.58 |
| MACD > signal | +29.3% | +14.4% | -70.4% | +68.2% | 0.53 | 23 | 50% | -0.14 | [-1.23, +0.99] | 0.82 |
| RSI 30/70 | +3.3% | +1.7% | -50.3% | +45.3% | 0.26 | 1 | 19% | -0.41 | [-1.99, +1.21] | 0.59 |
| Trailing stop 20% | -11.8% | -6.4% | -69.1% | +70.7% | 0.26 | 10 | 54% | -0.41 | [-1.38, +0.52] | 0.43 |
| Volume breakout | +91.8% | +40.6% | -55.7% | +62.1% | 0.85 | 4 | 40% | +0.18 | [-0.91, +1.25] | 0.74 |

### AMD (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +548.8% | +56.2% | -63.0% | +59.4% | 1.05 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +322.9% | +41.1% | -39.1% | +50.5% | 0.93 | 1 | 67% | -0.11 | [-0.65, +0.38] | 0.63 |
| Close > 50-day SMA | +147.4% | +24.1% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.34 | [-0.91, +0.20] | 0.24 |
| MACD > signal | +242.9% | +34.2% | -42.4% | +42.6% | 0.90 | 40 | 51% | -0.14 | [-0.73, +0.37] | 0.59 |
| RSI 30/70 | +30.8% | +6.6% | -54.7% | +34.8% | 0.36 | 3 | 35% | -0.69 | [-1.68, +0.16] | 0.15 |
| Trailing stop 20% | +124.4% | +21.3% | -58.9% | +50.8% | 0.63 | 12 | 71% | -0.41 | [-0.91, +0.05] | 0.10 |
| Volume breakout | +161.9% | +25.8% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.24 | [-0.91, +0.44] | 0.50 |

### NVDA (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1010.3% | +77.6% | -47.5% | +51.8% | 1.36 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.23 | [-0.68, +0.17] | 0.28 |
| Close > 50-day SMA | +346.8% | +42.9% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.25 | [-0.91, +0.35] | 0.45 |
| MACD > signal | +124.3% | +21.3% | -50.3% | +34.6% | 0.73 | 40 | 51% | -0.63 | [-1.41, +0.04] | 0.09 |
| RSI 30/70 | +34.7% | +7.4% | -33.1% | +25.2% | 0.40 | 2 | 8% | -0.96 | [-1.95, -0.05] | 0.05 |
| Trailing stop 20% | +832.8% | +70.4% | -36.6% | +44.9% | 1.41 | 7 | 90% | +0.05 | [-0.36, +0.43] | 0.83 |
| Volume breakout | +211.5% | +31.1% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.20 | [-1.10, +0.63] | 0.62 |

### MRVL (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +254.1% | +35.2% | -61.3% | +68.5% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.8% | +9.8% | -65.2% | +59.2% | 0.45 | 2 | 69% | -0.33 | [-0.77, +0.08] | 0.13 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 57% | -0.29 | [-0.89, +0.29] | 0.35 |
| MACD > signal | +119.5% | +20.6% | -62.5% | +50.4% | 0.62 | 43 | 51% | -0.16 | [-0.93, +0.53] | 0.68 |
| RSI 30/70 | +58.2% | +11.6% | -32.1% | +32.3% | 0.50 | 2 | 21% | -0.28 | [-1.17, +0.60] | 0.58 |
| Trailing stop 20% | +91.1% | +16.7% | -53.3% | +56.8% | 0.55 | 15 | 75% | -0.23 | [-0.77, +0.23] | 0.37 |
| Volume breakout | +76.0% | +14.4% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.25 | [-1.18, +0.60] | 0.57 |

### GOOG (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +182.7% | +28.1% | -33.8% | +32.0% | 0.94 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.04 | [-0.43, +0.52] | 0.84 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.19 | [-0.86, +0.47] | 0.58 |
| MACD > signal | +32.3% | +6.9% | -25.4% | +22.2% | 0.41 | 43 | 51% | -0.52 | [-1.20, +0.14] | 0.13 |
| RSI 30/70 | +28.5% | +6.2% | -20.4% | +19.1% | 0.41 | 4 | 27% | -0.53 | [-1.30, +0.37] | 0.21 |
| Trailing stop 20% | +63.2% | +12.4% | -40.4% | +29.5% | 0.54 | 6 | 91% | -0.39 | [-0.83, -0.02] | 0.06 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.05 | [-0.72, +0.85] | 0.91 |

### FSLR (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +13.5% | +3.1% | -60.0% | +55.5% | 0.33 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +6.7% | +1.6% | -51.1% | +41.5% | 0.24 | 4 | 58% | -0.09 | [-0.73, +0.46] | 0.75 |
| Close > 50-day SMA | +26.1% | +5.7% | -46.8% | +40.1% | 0.33 | 29 | 49% | +0.01 | [-0.55, +0.57] | 0.97 |
| MACD > signal | -60.5% | -19.9% | -74.1% | +40.7% | -0.34 | 48 | 49% | -0.67 | [-1.33, -0.04] | 0.04 |
| RSI 30/70 | +28.1% | +6.1% | -42.8% | +31.1% | 0.34 | 2 | 28% | +0.01 | [-0.88, +0.77] | 0.98 |
| Trailing stop 20% | -4.4% | -1.1% | -57.9% | +45.2% | 0.20 | 12 | 68% | -0.13 | [-0.63, +0.36] | 0.58 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.32 | [-1.14, +0.42] | 0.46 |

### ETN (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +169.1% | +26.6% | -34.5% | +34.5% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.6% | 0.46 | 3 | 84% | -0.40 | [-0.81, -0.00] | 0.05 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 64% | -0.42 | [-1.05, +0.23] | 0.20 |
| MACD > signal | +33.4% | +7.1% | -25.8% | +22.4% | 0.42 | 48 | 50% | -0.44 | [-1.15, +0.28] | 0.23 |
| RSI 30/70 | +15.7% | +3.5% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.50 | [-1.41, +0.49] | 0.30 |
| Trailing stop 20% | +190.6% | +29.0% | -23.6% | +30.7% | 0.98 | 2 | 93% | +0.13 | [-0.11, +0.40] | 0.33 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.51 | [-1.34, +0.33] | 0.25 |

### TSLA (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +42.2% | +8.8% | -62.6% | +58.6% | 0.43 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -26.4% | -7.1% | -56.8% | +40.1% | 0.01 | 4 | 47% | -0.42 | [-1.28, +0.44] | 0.31 |
| Close > 50-day SMA | +49.7% | +10.1% | -41.1% | +38.6% | 0.44 | 43 | 52% | +0.01 | [-0.72, +0.83] | 0.98 |
| MACD > signal | +398.6% | +46.7% | -35.5% | +40.8% | 1.14 | 42 | 50% | +0.71 | [+0.05, +1.43] | 0.04 |
| RSI 30/70 | +59.5% | +11.8% | -52.7% | +41.0% | 0.47 | 4 | 44% | +0.04 | [-0.69, +0.78] | 0.92 |
| Trailing stop 20% | +29.7% | +6.4% | -47.9% | +45.6% | 0.36 | 11 | 71% | -0.07 | [-0.70, +0.57] | 0.80 |
| Volume breakout | +40.5% | +8.4% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.01 | [-0.92, +0.94] | 0.98 |

### AMZN (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +116.9% | +20.3% | -32.4% | +34.1% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +30.9% | +6.6% | -41.4% | +28.3% | 0.37 | 2 | 75% | -0.34 | [-0.94, +0.26] | 0.24 |
| Close > 50-day SMA | +20.0% | +4.5% | -45.5% | +23.3% | 0.30 | 35 | 63% | -0.41 | [-1.09, +0.24] | 0.23 |
| MACD > signal | -6.4% | -1.6% | -28.7% | +23.1% | 0.05 | 51 | 50% | -0.66 | [-1.32, +0.01] | 0.06 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.13 | [-0.59, +0.88] | 0.73 |
| Trailing stop 20% | +80.2% | +15.1% | -27.6% | +30.5% | 0.61 | 3 | 88% | -0.10 | [-0.40, +0.22] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.59 | [-1.48, +0.22] | 0.18 |

### IBM (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +150.4% | +24.5% | -37.5% | +32.0% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +67.9% | +13.2% | -28.7% | +22.7% | 0.66 | 3 | 71% | -0.19 | [-0.88, +0.47] | 0.60 |
| Close > 50-day SMA | +59.5% | +11.8% | -43.2% | +25.7% | 0.57 | 28 | 61% | -0.28 | [-0.76, +0.30] | 0.28 |
| MACD > signal | +132.9% | +22.4% | -43.1% | +24.3% | 0.96 | 30 | 51% | +0.11 | [-0.48, +0.88] | 0.78 |
| RSI 30/70 | +175.4% | +27.3% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.63 | [-0.39, +1.57] | 0.20 |
| Trailing stop 20% | +90.1% | +16.6% | -45.9% | +30.8% | 0.66 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.10 |
| Volume breakout | +54.7% | +11.0% | -30.2% | +17.2% | 0.69 | 11 | 40% | -0.16 | [-1.07, +0.74] | 0.72 |

### GEV (2025-01-13 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +106.1% | +46.5% | -40.4% | +56.6% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.3% | -38.3% | +53.9% | 1.10 | 1 | 94% | +0.14 | [-0.09, +0.46] | 0.27 |
| Close > 50-day SMA | +79.1% | +36.0% | -32.7% | +43.1% | 0.93 | 15 | 61% | -0.03 | [-0.61, +0.57] | 0.92 |
| MACD > signal | +57.0% | +26.9% | -31.0% | +41.7% | 0.78 | 17 | 47% | -0.18 | [-0.91, +0.75] | 0.65 |
| RSI 30/70 | +22.2% | +11.2% | -40.4% | +36.5% | 0.47 | 1 | 34% | -0.49 | [-1.59, +0.60] | 0.41 |
| Trailing stop 20% | +44.2% | +21.3% | -45.9% | +49.2% | 0.64 | 5 | 84% | -0.32 | [-0.95, +0.17] | 0.24 |
| Volume breakout | +24.5% | +12.3% | -24.6% | +32.9% | 0.52 | 3 | 34% | -0.44 | [-1.70, +0.79] | 0.49 |

### CEG (2022-11-02 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +171.2% | +27.8% | -50.7% | +49.5% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.1% | -50.7% | +43.2% | 0.60 | 3 | 71% | -0.14 | [-0.62, +0.26] | 0.52 |
| Close > 50-day SMA | +128.2% | +22.5% | -43.6% | +37.1% | 0.73 | 49 | 56% | -0.01 | [-0.53, +0.52] | 0.98 |
| MACD > signal | +18.2% | +4.2% | -48.1% | +37.0% | 0.29 | 42 | 49% | -0.45 | [-1.06, +0.18] | 0.15 |
| RSI 30/70 | +83.7% | +16.1% | -28.7% | +32.8% | 0.62 | 3 | 38% | -0.12 | [-0.91, +0.65] | 0.75 |
| Trailing stop 20% | +76.2% | +14.9% | -56.7% | +44.1% | 0.53 | 9 | 84% | -0.21 | [-0.64, +0.20] | 0.36 |
| Volume breakout | +86.0% | +16.5% | -30.0% | +30.4% | 0.65 | 9 | 38% | -0.09 | [-0.79, +0.59] | 0.81 |

### VST (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +466.9% | +51.3% | -48.8% | +52.4% | 1.06 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +436.0% | +49.3% | -48.8% | +43.9% | 1.14 | 3 | 67% | +0.08 | [-0.24, +0.49] | 0.66 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.59 | [-1.22, +0.06] | 0.08 |
| MACD > signal | +67.0% | +13.0% | -49.0% | +37.2% | 0.52 | 47 | 51% | -0.54 | [-1.15, +0.13] | 0.11 |
| RSI 30/70 | +190.6% | +29.0% | -27.3% | +27.5% | 1.06 | 3 | 22% | +0.00 | [-0.84, +0.81] | 0.99 |
| Trailing stop 20% | +223.5% | +32.3% | -56.3% | +44.5% | 0.86 | 9 | 86% | -0.20 | [-0.65, +0.26] | 0.42 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.12 | [-0.69, +1.02] | 0.77 |

### DELL (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +962.9% | +75.8% | -59.6% | +59.8% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +438.2% | +49.4% | -52.7% | +52.9% | 1.01 | 3 | 70% | -0.22 | [-0.68, +0.20] | 0.31 |
| Close > 50-day SMA | +1326.9% | +88.6% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.29 | [-0.20, +0.80] | 0.27 |
| MACD > signal | +170.3% | +26.8% | -57.7% | +43.4% | 0.75 | 45 | 53% | -0.48 | [-1.16, +0.17] | 0.17 |
| RSI 30/70 | +187.9% | +28.7% | -25.6% | +30.3% | 0.98 | 4 | 28% | -0.25 | [-1.17, +0.56] | 0.58 |
| Trailing stop 20% | +1019.7% | +78.0% | -55.9% | +51.4% | 1.37 | 7 | 80% | +0.13 | [-0.30, +0.58] | 0.52 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.16 | [-0.90, +0.46] | 0.63 |

### TSM (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +403.0% | +47.0% | -36.8% | +40.5% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +146.1% | +24.0% | -36.8% | +37.4% | 0.76 | 2 | 83% | -0.39 | [-0.91, +0.03] | 0.10 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.5% | 0.96 | 37 | 68% | -0.19 | [-0.80, +0.42] | 0.54 |
| MACD > signal | +110.8% | +19.5% | -32.1% | +28.7% | 0.76 | 45 | 49% | -0.39 | [-1.02, +0.19] | 0.19 |
| RSI 30/70 | +31.3% | +6.7% | -23.0% | +19.7% | 0.43 | 3 | 14% | -0.73 | [-1.60, +0.15] | 0.10 |
| Trailing stop 20% | +227.2% | +32.7% | -30.6% | +36.8% | 0.95 | 6 | 90% | -0.20 | [-0.59, +0.19] | 0.32 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.51 | [-1.38, +0.28] | 0.19 |

### BE (2022-09-21 to 2026-12-04)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +842.2% | +70.8% | -66.5% | +91.6% | 1.02 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +360.1% | +43.9% | -67.6% | +76.8% | 0.85 | 5 | 63% | -0.17 | [-0.83, +0.39] | 0.57 |
| Close > 50-day SMA | +387.5% | +45.9% | -49.4% | +69.4% | 0.87 | 31 | 51% | -0.15 | [-0.68, +0.41] | 0.58 |
| MACD > signal | +167.6% | +26.5% | -60.0% | +65.9% | 0.67 | 42 | 51% | -0.36 | [-1.12, +0.25] | 0.28 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.33 | [-1.24, +0.51] | 0.45 |
| Trailing stop 20% | +127.3% | +21.6% | -67.1% | +73.9% | 0.61 | 19 | 60% | -0.41 | [-0.93, +0.08] | 0.11 |
| Volume breakout | +258.2% | +35.6% | -58.1% | +61.0% | 0.78 | 11 | 30% | -0.24 | [-1.01, +0.51] | 0.52 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 104 trading days of history, needs 452); SPCX (only 122 trading days of history, needs 452).

### ALAB

Walk-forward test on 229 unseen days (2026-01-07 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.527 | 0.462 | 0.25 | 0.732 | 0.733 |
| Logistic regression | 0.498 | 0.52 | 0.767 | 0.507 | 0.256 | 0.351 | 0.733 |
| Gradient boosting | 0.489 | 0.52 | 0.839 | 0.473 | 0.279 | 0.643 | 0.733 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.6 | 0.0 |  |  |
| Ridge regression | 685.0 | -0.0372 | 0.476 | 0.873 |
| Gradient boosting | 703.4 | -0.0934 | 0.459 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.0%
  P(up) | Gradient boosting        60.0%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +1.81%
  80% range low                    -10.51%
  80% range high                   +15.82%
  daily volatility                 +10.06%
```

Best out-of-sample AUC **0.507**; smallest p-value against a naive baseline 0.767, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.528 | 0.815 | 0.487 | 0.25 | 0.981 | 1.045 |
| Logistic regression | 0.475 | 0.528 | 0.994 | 0.484 | 0.257 | 0.224 | 1.045 |
| Gradient boosting | 0.488 | 0.528 | 0.972 | 0.498 | 0.265 | 0.223 | 1.045 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 418.5 | 0.0 |  |  |
| Ridge regression | 422.5 | -0.0193 | 0.49 | 0.845 |
| Gradient boosting | 426.3 | -0.0376 | 0.494 | 0.964 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.1%
  P(up) | Gradient boosting        33.1%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.52%
  80% range low                    -10.82%
  80% range high                   +10.96%
  daily volatility                 +8.52%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.845, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.523 | 0.251 | 0.374 | 0.375 |
| Logistic regression | 0.501 | 0.515 | 0.766 | 0.513 | 0.256 | 0.309 | 0.375 |
| Gradient boosting | 0.485 | 0.515 | 0.932 | 0.475 | 0.27 | 0.217 | 0.375 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 311.0 | 0.0 |  |  |
| Ridge regression | 311.5 | -0.0034 | 0.515 | 0.541 |
| Gradient boosting | 316.6 | -0.0363 | 0.526 | 0.772 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.5%
  P(up) | Gradient boosting        43.3%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.78%
  80% range low                    -9.02%
  80% range high                   +11.64%
  daily volatility                 +7.98%
```

Best out-of-sample AUC **0.513**; smallest p-value against a naive baseline 0.541, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.537 | 0.537 | 0.517 | 0.465 | 0.249 | 0.835 | 0.835 |
| Logistic regression | 0.537 | 0.537 | 0.517 | 0.551 | 0.252 | 1.176 | 0.835 |
| Gradient boosting | 0.539 | 0.537 | 0.483 | 0.548 | 0.26 | 0.712 | 0.835 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 492.8 | 0.0 |  |  |
| Ridge regression | 494.6 | -0.0071 | 0.561 | 0.664 |
| Gradient boosting | 498.6 | -0.0236 | 0.512 | 0.876 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.7%
  P(up) | Gradient boosting        57.6%
  P(up) | historical base rate     52.6%
  expected return (ridge)          +0.31%
  80% range low                    -9.61%
  80% range high                   +11.31%
  daily volatility                 +8.12%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.514 | 0.514 | 0.517 | 0.502 | 0.251 | 0.934 | 0.935 |
| Logistic regression | 0.55 | 0.514 | 0.048 | 0.538 | 0.253 | 0.315 | 0.935 |
| Gradient boosting | 0.523 | 0.514 | 0.351 | 0.543 | 0.26 | 0.557 | 0.935 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.4 | 0.0 |  |  |
| Ridge regression | 208.0 | -0.0257 | 0.51 | 0.975 |
| Gradient boosting | 211.2 | -0.058 | 0.499 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.6%
  P(up) | Gradient boosting        51.3%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.40%
  80% range low                    -3.01%
  80% range high                   +3.93%
  daily volatility                 +2.70%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.048, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.517 | 0.459 | 0.25 |  | -0.102 |
| Logistic regression | 0.532 | 0.517 | 0.261 | 0.535 | 0.25 | 0.206 | -0.102 |
| Gradient boosting | 0.515 | 0.517 | 0.551 | 0.528 | 0.26 | -0.153 | -0.102 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.3 | 0.0 |  |  |
| Ridge regression | 363.8 | -0.0026 | 0.505 | 0.583 |
| Gradient boosting | 369.1 | -0.0324 | 0.51 | 0.938 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.6%
  P(up) | Gradient boosting        63.4%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -0.71%
  80% range low                    -5.46%
  80% range high                   +4.28%
  daily volatility                 +3.82%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.523 | 0.523 | 0.517 | 0.476 | 0.25 | 0.284 | 0.285 |
| Logistic regression | 0.517 | 0.523 | 0.618 | 0.526 | 0.254 | 0.446 | 0.285 |
| Gradient boosting | 0.552 | 0.523 | 0.093 | 0.548 | 0.255 | 0.837 | 0.285 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 252.9 | 0.0 |  |  |
| Ridge regression | 254.4 | -0.012 | 0.526 | 0.73 |
| Gradient boosting | 259.7 | -0.0544 | 0.528 | 0.977 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.0%
  P(up) | Gradient boosting        35.8%
  P(up) | historical base rate     54.0%
  expected return (ridge)          -0.32%
  80% range low                    -5.32%
  80% range high                   +4.94%
  daily volatility                 +4.01%
```

Best out-of-sample AUC **0.548**; smallest p-value against a naive baseline 0.093, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.517 | 0.446 | 0.25 | 0.662 | 0.663 |
| Logistic regression | 0.506 | 0.501 | 0.416 | 0.503 | 0.254 | 0.815 | 0.663 |
| Gradient boosting | 0.526 | 0.501 | 0.125 | 0.527 | 0.264 | 0.718 | 0.663 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 370.6 | 0.0 |  |  |
| Ridge regression | 375.6 | -0.0274 | 0.505 | 0.964 |
| Gradient boosting | 379.0 | -0.0456 | 0.514 | 0.957 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.2%
  P(up) | Gradient boosting        58.1%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +1.00%
  80% range low                    -4.90%
  80% range high                   +7.26%
  daily volatility                 +4.69%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.476 | 0.25 | 0.531 | 0.531 |
| Logistic regression | 0.543 | 0.51 | 0.068 | 0.557 | 0.249 | 0.823 | 0.531 |
| Gradient boosting | 0.51 | 0.51 | 0.517 | 0.516 | 0.265 | 0.048 | 0.531 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.4 | 0.0 |  |  |
| Ridge regression | 216.4 | -0.0192 | 0.544 | 0.895 |
| Gradient boosting | 224.1 | -0.0927 | 0.521 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.7%
  P(up) | Gradient boosting        54.0%
  P(up) | historical base rate     51.3%
  expected return (ridge)          +0.30%
  80% range low                    -2.86%
  80% range high                   +3.57%
  daily volatility                 +2.50%
```

Best out-of-sample AUC **0.557**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.544 | 0.544 | 0.518 | 0.479 | 0.248 | 0.507 | 0.508 |
| Logistic regression | 0.548 | 0.544 | 0.449 | 0.488 | 0.253 | 0.971 | 0.508 |
| Gradient boosting | 0.499 | 0.544 | 0.985 | 0.503 | 0.265 | 0.728 | 0.508 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 257.6 | 0.0 |  |  |
| Ridge regression | 259.7 | -0.0165 | 0.535 | 0.907 |
| Gradient boosting | 261.7 | -0.0325 | 0.512 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.0%
  P(up) | Gradient boosting        45.7%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.01%
  80% range low                    -3.50%
  80% range high                   +3.60%
  daily volatility                 +2.77%
```

Best out-of-sample AUC **0.503**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 224 unseen days (2026-01-14 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.531 | 0.531 | 0.527 | 0.47 | 0.25 | 0.682 | 0.683 |
| Logistic regression | 0.5 | 0.531 | 0.842 | 0.503 | 0.258 | 0.336 | 0.683 |
| Gradient boosting | 0.527 | 0.531 | 0.58 | 0.524 | 0.271 | 0.972 | 0.683 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 345.6 | 0.0 |  |  |
| Ridge regression | 351.9 | -0.0371 | 0.54 | 0.798 |
| Gradient boosting | 361.8 | -0.0962 | 0.522 | 0.953 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.6%
  P(up) | Gradient boosting        25.9%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +0.35%
  80% range low                    -5.38%
  80% range high                   +6.42%
  daily volatility                 +4.58%
```

Best out-of-sample AUC **0.524**; smallest p-value against a naive baseline 0.580, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 521 unseen days (2024-11-05 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.518 | 0.493 | 0.251 | 0.341 | 0.342 |
| Logistic regression | 0.472 | 0.503 | 0.926 | 0.498 | 0.259 | -0.053 | 0.342 |
| Gradient boosting | 0.48 | 0.503 | 0.863 | 0.471 | 0.274 | -0.082 | 0.342 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.6 | 0.0 |  |  |
| Ridge regression | 360.2 | -0.0436 | 0.472 | 0.982 |
| Gradient boosting | 362.2 | -0.0549 | 0.511 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.9%
  P(up) | Gradient boosting        70.1%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.90%
  80% range low                    -4.40%
  80% range high                   +6.49%
  daily volatility                 +4.21%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.863, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.506 | 0.506 | 0.517 | 0.494 | 0.251 | 0.422 | 0.423 |
| Logistic regression | 0.506 | 0.506 | 0.517 | 0.497 | 0.258 | 0.999 | 0.423 |
| Gradient boosting | 0.528 | 0.506 | 0.164 | 0.54 | 0.263 | 1.18 | 0.423 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 388.1 | 0.0 |  |  |
| Ridge regression | 389.3 | -0.0065 | 0.497 | 0.628 |
| Gradient boosting | 400.2 | -0.0635 | 0.497 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.6%
  P(up) | Gradient boosting        57.7%
  P(up) | historical base rate     52.6%
  expected return (ridge)          -0.37%
  80% range low                    -5.68%
  80% range high                   +5.24%
  daily volatility                 +4.28%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.164, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.517 | 0.473 | 0.25 | 1.093 | 1.093 |
| Logistic regression | 0.51 | 0.519 | 0.681 | 0.505 | 0.256 | 0.085 | 1.093 |
| Gradient boosting | 0.505 | 0.519 | 0.766 | 0.504 | 0.267 | 0.186 | 1.093 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 426.2 | 0.0 |  |  |
| Ridge regression | 432.8 | -0.0314 | 0.501 | 0.976 |
| Gradient boosting | 442.6 | -0.0784 | 0.494 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.1%
  P(up) | Gradient boosting        61.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.29%
  80% range low                    -10.30%
  80% range high                   +10.84%
  daily volatility                 +8.26%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.681, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.53 | 0.53 | 0.517 | 0.462 | 0.25 | 0.955 | 0.955 |
| Logistic regression | 0.534 | 0.53 | 0.449 | 0.532 | 0.25 | 0.995 | 0.955 |
| Gradient boosting | 0.503 | 0.53 | 0.907 | 0.506 | 0.263 | 0.909 | 0.955 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.5 | 0.0 |  |  |
| Ridge regression | 273.2 | 0.0096 | 0.517 | 0.341 |
| Gradient boosting | 282.7 | -0.0602 | 0.519 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.0%
  P(up) | Gradient boosting        50.0%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.49%
  80% range low                    -6.46%
  80% range high                   +7.95%
  daily volatility                 +5.59%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.341, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 551 unseen days (2024-09-24 to 2026-12-03).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.488 | 0.512 | 0.875 | 0.472 | 0.251 |  | 1.783 |
| Logistic regression | 0.479 | 0.512 | 0.943 | 0.466 | 0.265 | 0.803 | 1.783 |
| Gradient boosting | 0.475 | 0.512 | 0.96 | 0.477 | 0.269 | 0.742 | 1.783 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 668.7 | 0.0 |  |  |
| Ridge regression | 684.1 | -0.0469 | 0.472 | 0.992 |
| Gradient boosting | 683.8 | -0.0458 | 0.497 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      43.9%
  P(up) | Gradient boosting        35.7%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +1.09%
  80% range low                    -10.98%
  80% range high                   +14.79%
  daily volatility                 +9.92%
```

Best out-of-sample AUC **0.477**; smallest p-value against a naive baseline 0.943, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 1 | +0.87 | True | 430.97 | +33.2% | +33.7% | +22.5% | -1.1% | 25.2 | 421.43 | 433.98 | 404.16 | -4.1% | 23 | 9693.0 | 397.0 |  |
| LLY | 2 | +0.85 | True | 1424.07 | +37.9% | +26.2% | +29.8% | -1.3% | 27.9 | 1398.98 | 1446.39 | 1315.17 | -6.0% | 7 | 9793.0 | 587.0 |  |
| KO | 3 | +0.76 | True | 95.72 | +37.9% | +22.6% | +17.7% | -3.2% | 27.1 | 92.72 | 99.13 | 89.29 | -3.7% | 107 | 9921.0 | 367.0 |  |
| AMD | 4 | +0.71 | True | 451.14 | +124.6% | -3.3% | +93.9% | -30.5% | 25.6 | 410.06 | 586.47 | 327.89 | -20.0% | 12 | 4921.0 | 986.0 |  |
| XOM | 5 | +0.67 | True | 162.30 | +46.6% | +9.6% | +26.2% | -12.8% | 13.0 | 158.69 | 169.86 | 151.48 | -4.5% | 63 | 9998.0 | 454.0 |  |
| JNJ | 6 | +0.56 | True | 268.29 | +36.7% | +16.4% | +25.1% | -5.6% | 23.2 | 266.58 | 284.9 | 253.85 | -4.8% | 37 | 9864.0 | 471.0 |  |
| AAPL | 7 | +0.53 | True | 345.87 | +23.3% | +12.7% | +21.3% | -3.5% | 32.7 | 344.52 | 359.26 | 329.49 | -4.4% | 29 | 9991.0 | 436.0 |  |
| MSFT | 8 | +0.50 | True | 450.00 | +17.1% | +8.4% | +28.5% | -18.9% | 18.6 | 434.35 | 545.22 | 403.06 | -7.2% | 23 | 9990.0 | 720.0 |  |
| PG | 9 | +0.50 | True | 175.88 | +17.4% | +21.7% | +20.7% | +0.0% | 23.6 | 170.93 | 176.23 | 165.25 | -3.3% | 58 | 9914.0 | 329.0 |  |
| LIN | 10 | +0.37 | True | 528.92 | +29.5% | +4.8% | +16.8% | -2.6% | 27.0 | 519.65 | 532.04 | 501.15 | -3.6% | 19 | 9873.0 | 352.0 |  |
| COST | 11 | +0.27 | True | 1105.04 | +14.1% | +17.3% | +18.7% | +0.0% | 44.1 | 1072.62 | 1107.25 | 1035.67 | -3.4% | 9 | 9654.0 | 333.0 |  |
| AMT | 12 | +0.16 | True | 187.78 | +15.1% | -1.3% | +30.9% | -3.6% | 26.9 | 185.74 | 192.02 | 176.58 | -4.9% | 53 | 9844.0 | 485.0 |  |
| AMZN | 13 | +0.13 | True | 254.52 | +14.5% | +3.5% | +35.2% | -10.4% | 23.3 | 244.87 | 271.41 | 225.56 | -7.9% | 40 | 9795.0 | 772.0 |  |
| NEE | 14 | +0.09 | True | 87.44 | +6.4% | +3.4% | +20.7% | -8.7% | 20.0 | 85.08 | 87.64 | 82.08 | -3.5% | 117 | 9954.0 | 351.0 |  |
| GE | 15 | -0.01 | True | 336.82 | +14.8% | +3.0% | +32.4% | -11.5% | 36.2 | 328.69 | 343.44 | 309.88 | -5.7% | 30 | 9861.0 | 564.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 104 trading days of history, needs 252); SPCX (only 122 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.1 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 1.2 | 5.4 | 6.3 | 4.7 | 1.4 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.2 | 6.8 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 4.3 | 2.1 | 4.3 | 4.8 | 4.8 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.4 | 4.0 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.7 | 5.3 | 7.1 | 4.7 | 3.1 |
| TSLA | 4.5 | 3.9 | 2.5 | 0.0 | 4.5 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.1 | 4.8 | 2.2 | 4.3 | 4.8 | 5.4 |
| IBM | 4.5 | 3.8 | 5.2 | 2.5 | 1.0 | 1.6 | 4.8 | 2.8 |
| GEV | 4.5 | 3.3 | 2.3 | 1.1 | 5.9 | 6.3 | 4.7 | 1.2 |
| CEG | 4.5 | 3.7 | 2.6 | 1.1 | 4.4 | 5.4 | 4.7 | 1.2 |
| VST | 4.5 | 3.5 | 2.4 | 0.4 | 5.1 | 6.0 | 4.7 | 0.4 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.9 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.5 | 6.7 | 8.4 | 1.2 | 3.6 | 4.9 | 9.4 |
| XOM | 4.5 | 6.5 | 0.0 | 18.2 | -0.7 | -1.4 | -0.0 | 20.5 |
| UNH | 4.5 | 5.0 | 7.1 | 3.3 | 0.3 | 1.2 | 4.8 | 3.8 |
| COST | 4.5 | 8.2 | 22.5 | 17.7 | -0.9 | -1.5 | 5.1 | 20.0 |
| TLT | 4.5 | 12.8 | 19.2 | 30.0 | 0.1 | 1.3 | 5.4 | 21.1 |
| GLD | 4.5 | 6.0 | 5.1 | 3.9 | 1.8 | 4.2 | 4.8 | 4.4 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.1% | 1.74 | 12.62 | 12.9% | BE |
| Inverse volatility | 19.7% | 2.09 | 16.49 | 7.6% | TSM |
| Risk parity | 14.4% | 2.43 | 20.96 | 5.4% | TLT |
| Minimum variance | 9.0% | 2.90 | 6.84 | 21.1% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.71: they tend to fall together
- ETN and GEV have correlation 0.75: they tend to fall together
- ETN and TSM have correlation 0.70: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-04):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +56.0% | +29.9% | 1.64 | -24.5% |
| Inverse volatility | +38.9% | +21.4% | 1.64 | -16.3% |
| Risk parity | +30.6% | +16.4% | 1.71 | -11.4% |
| Minimum variance | +13.0% | +10.1% | 1.26 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,104 stock-days (18 watchlist stocks, 2021-12-07 to 2026-12-04), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 825 | -5.3% | +0.32% | 50% |
| down 1-3% | 2937 | -1.7% | +0.06% | 52% |
| within 1% | 10969 | +0.0% | +0.01% | 50% |
| up 1-3% | 3403 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 970 | +5.6% | -0.16% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-03 to 2026-12-03 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.6% a year (worst drawdown -35.9%) against +39.3% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.07 (95% block-bootstrap CI [-0.13, +0.27]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +39.3% | 34.6% | 1.13 | -41.3% |
| Board on the pre-market price | +42.6% | 34.6% | 1.20 | -35.9% |
| Equal-weight watchlist | +43.8% | 35.7% | 1.20 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
