# stocklab report
Generated 2026-12-04 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-03 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 258.78 | -1.4% | +3.2% | 3/18 | 2/15 | 255.70 | 271.41 | 236.00 | buy rank 3/18; +5% vs 200-day average; distribution days, volatility spike |
| TSLA | BUY | 424.76 | +0.0% | +6.6% | 5/18 | 2/15 | 386.99 | 425.61 | 350.81 | buy rank 5/18; +11% vs 200-day average; distribution days, volatility spike |
| IBM | BUY | 274.67 | +8.7% | +10.6% | 6/18 | 2/15 | 242.37 | 275.22 | 225.92 | buy rank 6/18; +14% vs 200-day average; death cross |
| AMD | WATCH | 490.43 | +7.1% | +1.3% | 1/18 | 3/15 | 476.89 | 586.47 | 395.96 | +12% vs 200-day average; below 50-day, 20%+ off high, volatility spike |
| DELL | WATCH | 376.18 | +5.3% | -7.9% | 2/18 | 4/15 | 331.07 | 376.93 | 263.83 | +6% vs 200-day average; below 50-day, distribution days, 20%+ off high, volatility spike |
| BE | WATCH | 227.18 | +0.6% | +6.2% | 10/18 | 4/15 | 221.13 | 227.67 | 178.32 | +1% vs 200-day average; death cross, distribution days, 20%+ off high |
| SPCX | AVOID* | 138.74 | -0.8% | -1.8% | 7/18 | 3/10 |  |  |  | -4% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 121 days of history) |
| SKHY | AVOID* | 140.42 | +6.9% | -6.9% | 16/18 | 3/10 |  |  |  | -5% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 103 days of history) |
| TSM | REDUCE | 376.05 | +1.5% | -7.1% | 4/18 | 6/15 |  |  |  | -7% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| GEV | REDUCE | 841.39 | +2.7% | -8.4% | 8/18 | 7/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 356.01 | +1.1% | -8.8% | 9/18 | 8/15 |  |  |  | -9% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| CEG | REDUCE | 263.50 | +0.9% | +0.2% | 11/18 | 7/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 287.74 | -0.3% | +3.4% | 12/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 161.45 | +4.9% | -6.1% | 13/18 | 6/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| VST | REDUCE | 133.72 | -0.3% | -4.2% | 14/18 | 8/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 217.50 | +4.8% | -6.9% | 17/18 | 6/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| NVDA | SELL | 150.57 | -0.8% | -27.0% | 15/18 | 10/15 |  |  |  | -25% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 153.22 | +0.9% | -17.6% | 18/18 | 9/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-02 to 2026-12-03): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +35.7% | 34.3% | 1.06 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +45.8% | 35.0% | 1.25 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.3% | 17.4% | 0.80 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.19, 95% block-bootstrap CI [-0.69, +0.25].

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
ALAB  REDUCE  (score 6/15, close 217.50 on 2026-12-03)
  RSI 47 | -55.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 270.03  (price is below, -19.5%)
    200-day SMA                261.27  (price is below, -16.8%)
    Chandelier stop            176.92  (price is above, +22.9%)
```

```
AMD  WATCH  (score 3/15, close 490.43 on 2026-12-03)
  RSI 51 | -24.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 534.46  (price is below, -8.2%)
    Chandelier stop            472.60  (price is above, +3.8%)
    200-day SMA                439.13  (price is above, +11.7%)
```

```
NVDA  EXIT  (score 10/15, close 150.57 on 2026-12-03)
  RSI 39 | -37.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                201.46  (price is below, -25.3%)
    50-day SMA                 196.12  (price is below, -23.2%)
    Chandelier stop            174.82  (price is below, -13.9%)
```

```
MRVL  REDUCE  (score 6/15, close 161.45 on 2026-12-03)
  RSI 49 | -49.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 204.78  (price is below, -21.2%)
    200-day SMA                191.14  (price is below, -15.5%)
    Chandelier stop            133.05  (price is above, +21.3%)
```

```
GOOG  REDUCE  (score 7/15, close 287.74 on 2026-12-03)
  RSI 48 | -27.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                333.41  (price is below, -13.7%)
    50-day SMA                 309.60  (price is below, -7.1%)
    Chandelier stop            269.18  (price is above, +6.9%)
```

```
FSLR  EXIT  (score 9/15, close 153.22 on 2026-12-03)
  RSI 42 | -51.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                208.08  (price is below, -26.4%)
    Chandelier stop            188.74  (price is below, -18.8%)
    50-day SMA                 171.15  (price is below, -10.5%)
```

```
SKHY  WATCH  (score 3/10, close 140.42 on 2026-12-03)
  RSI 54 | -29.3% from high since listing
  Only 103 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 147.63  (price is below, -4.9%)
    Chandelier stop            122.41  (price is above, +14.7%)
```

```
ETN  REDUCE  (score 8/15, close 356.01 on 2026-12-03)
  RSI 52 | -22.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                393.12  (price is below, -9.4%)
    50-day SMA                 379.05  (price is below, -6.1%)
    Chandelier stop            344.56  (price is above, +3.3%)
```

```
TSLA  HOLD  (score 2/15, close 424.76 on 2026-12-03)
  RSI 63 | -13.3% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 381.62  (price is above, +11.3%)
    200-day SMA                381.16  (price is above, +11.4%)
    Chandelier stop            376.23  (price is above, +12.9%)
```

```
SPCX  WATCH  (score 3/10, close 138.74 on 2026-12-03)
  RSI 50 | -34.4% from high since listing
  Only 121 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 145.10  (price is below, -4.4%)
    Chandelier stop            123.95  (price is above, +11.9%)
```

```
AMZN  HOLD  (score 2/15, close 258.78 on 2026-12-03)
  RSI 51 | -8.9% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 255.70  (price is above, +1.2%)
    200-day SMA                247.22  (price is above, +4.7%)
    Chandelier stop            245.80  (price is above, +5.3%)
```

```
IBM  HOLD  (score 2/15, close 274.67 on 2026-12-03)
  RSI 73 | -15.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
  Levels to watch:
    Chandelier stop            252.92  (price is above, +8.6%)
    200-day SMA                240.82  (price is above, +14.1%)
    50-day SMA                 237.89  (price is above, +15.5%)
```

```
GEV  REDUCE  (score 7/15, close 841.39 on 2026-12-03)
  RSI 55 | -28.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                949.77  (price is below, -11.4%)
    50-day SMA                 868.87  (price is below, -3.2%)
    Chandelier stop            780.69  (price is above, +7.8%)
```

```
CEG  REDUCE  (score 7/15, close 263.50 on 2026-12-03)
  RSI 53 | -30.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                276.20  (price is below, -4.6%)
    50-day SMA                 263.85  (price is below, -0.1%)
    Chandelier stop            246.73  (price is above, +6.8%)
```

```
VST  REDUCE  (score 8/15, close 133.72 on 2026-12-03)
  RSI 53 | -25.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                149.54  (price is below, -10.6%)
    50-day SMA                 138.48  (price is below, -3.4%)
    Chandelier stop            123.08  (price is above, +8.6%)
```

```
DELL  WATCH  (score 4/15, close 376.18 on 2026-12-03)
  RSI 52 | -36.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 434.57  (price is below, -13.4%)
    200-day SMA                355.97  (price is above, +5.7%)
    Chandelier stop            317.31  (price is above, +18.6%)
```

```
TSM  REDUCE  (score 6/15, close 376.05 on 2026-12-03)
  RSI 49 | -22.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 410.96  (price is below, -8.5%)
    200-day SMA                402.35  (price is below, -6.5%)
    Chandelier stop            356.82  (price is above, +5.4%)
```

```
BE  WATCH  (score 4/15, close 227.18 on 2026-12-03)
  RSI 59 | -34.3% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                225.54  (price is above, +0.7%)
    50-day SMA                 221.13  (price is above, +2.7%)
    Chandelier stop            169.92  (price is above, +33.7%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1085 | +0.25% | +0.70% | -0.45% | 0.007 | 0.099 | 39% | 36% | useful |
| below_sma50 | 21d | 1069 | +2.14% | +3.10% | -0.95% | 0.009 | 0.099 | 39% | 36% | useful |
| below_sma50 | 63d | 1008 | +8.48% | +10.03% | -1.55% | 0.023 | 0.194 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 530 | +0.41% | +0.65% | -0.24% | 0.190 | 0.570 | 37% | 36% | weak (not significant) |
| below_sma200 | 21d | 513 | +1.20% | +2.81% | -1.61% | 0.001 | 0.049 | 37% | 36% | useful |
| below_sma200 | 63d | 479 | +9.34% | +8.91% | +0.44% | 0.641 | 0.968 | 37% | 36% | no edge |
| death_cross | 5d | 156 | +0.05% | +0.68% | -0.63% | 0.100 | 0.414 | 38% | 36% | weak (not significant) |
| death_cross | 21d | 152 | +1.73% | +2.91% | -1.17% | 0.141 | 0.519 | 38% | 36% | weak (not significant) |
| death_cross | 63d | 141 | +13.97% | +9.51% | +4.47% | 0.975 | 1.000 | 38% | 36% | no edge |
| rsi_divergence | 5d | 504 | +0.44% | +0.80% | -0.37% | 0.086 | 0.408 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 498 | +3.17% | +3.45% | -0.28% | 0.315 | 0.743 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.46% | -0.64% | 0.286 | 0.727 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 647 | +1.83% | +0.78% | +1.06% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.68% | +3.37% | +0.30% | 0.718 | 0.968 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.33% | -0.98% | 0.166 | 0.549 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1650 | +0.83% | +0.74% | +0.09% | 0.731 | 0.968 | 35% | 36% | no edge |
| macd_bearish | 21d | 1611 | +3.31% | +3.22% | +0.09% | 0.616 | 0.968 | 35% | 36% | no edge |
| macd_bearish | 63d | 1548 | +11.02% | +10.61% | +0.41% | 0.734 | 0.968 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1072 | +0.84% | +0.75% | +0.09% | 0.675 | 0.968 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1062 | +2.65% | +3.23% | -0.58% | 0.069 | 0.382 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1013 | +10.08% | +10.69% | -0.61% | 0.224 | 0.616 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 783 | +1.19% | +0.71% | +0.48% | 0.981 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 745 | +3.57% | +3.07% | +0.50% | 0.834 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 693 | +12.74% | +10.04% | +2.70% | 0.996 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 409 | +1.34% | +0.85% | +0.49% | 0.906 | 1.000 | 51% | 36% | no edge |
| drawdown_20 | 21d | 402 | +2.37% | +3.74% | -1.37% | 0.045 | 0.300 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 377 | +13.54% | +12.63% | +0.90% | 0.724 | 0.968 | 51% | 36% | no edge |
| volatility_spike | 5d | 358 | +1.02% | +0.77% | +0.25% | 0.781 | 0.991 | 47% | 36% | no edge |
| volatility_spike | 21d | 332 | +3.16% | +3.37% | -0.21% | 0.394 | 0.823 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.25% | -0.50% | 0.399 | 0.823 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1380 | +0.73% | +0.74% | -0.01% | 0.481 | 0.933 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1347 | +3.40% | +3.21% | +0.18% | 0.690 | 0.968 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1289 | +11.71% | +10.64% | +1.06% | 0.930 | 1.000 | 37% | 36% | no edge |

**3 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 103 trading days of history, needs 452); SPCX (only 121 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +51.3% | +24.2% | -63.2% | +99.1% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -66.8% | -43.8% | -74.0% | +90.2% | -0.19 | 2 | 76% | -0.90 | [-1.75, -0.24] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.9% | 0.40 | 10 | 50% | -0.31 | [-1.33, +0.62] | 0.53 |
| MACD > signal | +39.6% | +19.1% | -70.4% | +68.1% | 0.59 | 23 | 50% | -0.12 | [-1.23, +1.01] | 0.85 |
| RSI 30/70 | +11.5% | +5.9% | -50.3% | +45.0% | 0.35 | 1 | 19% | -0.37 | [-2.00, +1.25] | 0.67 |
| Trailing stop 20% | -11.8% | -6.4% | -69.1% | +70.8% | 0.26 | 10 | 54% | -0.45 | [-1.49, +0.46] | 0.40 |
| Volume breakout | +91.8% | +40.7% | -55.7% | +62.2% | 0.86 | 4 | 40% | +0.14 | [-0.94, +1.20] | 0.80 |

### AMD (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +605.3% | +59.5% | -63.0% | +59.3% | 1.08 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +359.8% | +44.0% | -39.1% | +50.4% | 0.97 | 1 | 67% | -0.11 | [-0.62, +0.39] | 0.65 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.37 | [-0.92, +0.18] | 0.18 |
| MACD > signal | +242.9% | +34.2% | -42.4% | +42.6% | 0.90 | 40 | 51% | -0.18 | [-0.75, +0.34] | 0.52 |
| RSI 30/70 | +42.2% | +8.8% | -54.7% | +34.6% | 0.41 | 3 | 35% | -0.67 | [-1.69, +0.21] | 0.16 |
| Trailing stop 20% | +124.4% | +21.3% | -58.9% | +50.8% | 0.63 | 12 | 71% | -0.45 | [-0.94, +0.03] | 0.07 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.28 | [-0.94, +0.37] | 0.43 |

### NVDA (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1104.3% | +81.2% | -47.5% | +51.7% | 1.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.27 | [-0.71, +0.12] | 0.19 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.29 | [-0.90, +0.28] | 0.35 |
| MACD > signal | +143.3% | +23.7% | -46.7% | +34.4% | 0.79 | 40 | 51% | -0.62 | [-1.40, +0.08] | 0.09 |
| RSI 30/70 | +46.1% | +9.5% | -33.1% | +24.9% | 0.48 | 2 | 7% | -0.92 | [-1.88, -0.01] | 0.05 |
| Trailing stop 20% | +832.8% | +70.5% | -36.6% | +45.0% | 1.41 | 7 | 90% | +0.01 | [-0.39, +0.36] | 0.97 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.24 | [-1.11, +0.56] | 0.55 |

### MRVL (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +276.3% | +37.2% | -61.3% | +68.5% | 0.80 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +57.1% | +11.4% | -65.2% | +59.2% | 0.48 | 2 | 69% | -0.32 | [-0.78, +0.08] | 0.13 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.31 | [-0.92, +0.26] | 0.32 |
| MACD > signal | +133.3% | +22.4% | -62.5% | +50.3% | 0.65 | 43 | 51% | -0.15 | [-0.91, +0.55] | 0.70 |
| RSI 30/70 | +68.1% | +13.2% | -32.1% | +32.1% | 0.55 | 2 | 21% | -0.25 | [-1.13, +0.66] | 0.60 |
| Trailing stop 20% | +91.1% | +16.7% | -53.3% | +56.8% | 0.55 | 15 | 76% | -0.25 | [-0.78, +0.24] | 0.32 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.27 | [-1.15, +0.54] | 0.53 |

### GOOG (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +188.7% | +28.8% | -33.8% | +32.0% | 0.95 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.03 | [-0.43, +0.51] | 0.90 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.21 | [-0.85, +0.44] | 0.56 |
| MACD > signal | +35.1% | +7.5% | -25.4% | +22.2% | 0.43 | 43 | 51% | -0.52 | [-1.20, +0.19] | 0.13 |
| RSI 30/70 | +31.2% | +6.7% | -20.4% | +19.0% | 0.44 | 4 | 27% | -0.52 | [-1.28, +0.34] | 0.21 |
| Trailing stop 20% | +63.2% | +12.4% | -40.4% | +29.5% | 0.54 | 6 | 91% | -0.41 | [-0.84, -0.04] | 0.05 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.03 | [-0.71, +0.81] | 0.95 |

### FSLR (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +16.2% | +3.7% | -60.0% | +55.5% | 0.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +6.7% | +1.6% | -51.1% | +41.5% | 0.24 | 4 | 58% | -0.10 | [-0.75, +0.42] | 0.74 |
| Close > 50-day SMA | +26.1% | +5.7% | -46.8% | +40.2% | 0.33 | 29 | 49% | -0.00 | [-0.55, +0.53] | 0.99 |
| MACD > signal | -60.5% | -19.9% | -74.1% | +40.8% | -0.34 | 48 | 49% | -0.68 | [-1.35, -0.06] | 0.04 |
| RSI 30/70 | +31.1% | +6.7% | -42.8% | +31.1% | 0.36 | 2 | 28% | +0.02 | [-0.85, +0.75] | 0.97 |
| Trailing stop 20% | -4.4% | -1.1% | -57.9% | +45.2% | 0.20 | 12 | 68% | -0.14 | [-0.64, +0.34] | 0.57 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.33 | [-1.12, +0.41] | 0.43 |

### ETN (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +179.5% | +27.8% | -34.5% | +34.5% | 0.89 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.43 | [-0.87, -0.01] | 0.05 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.45 | [-1.09, +0.19] | 0.17 |
| MACD > signal | +38.6% | +8.1% | -25.8% | +22.4% | 0.46 | 48 | 50% | -0.42 | [-1.15, +0.28] | 0.23 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.53 | [-1.46, +0.52] | 0.29 |
| Trailing stop 20% | +190.6% | +29.0% | -23.6% | +30.7% | 0.98 | 2 | 93% | +0.10 | [-0.14, +0.39] | 0.46 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.54 | [-1.37, +0.32] | 0.22 |

### TSLA (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +47.1% | +9.7% | -62.6% | +58.6% | 0.45 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -26.4% | -7.1% | -56.8% | +40.1% | 0.01 | 4 | 47% | -0.43 | [-1.27, +0.42] | 0.30 |
| Close > 50-day SMA | +54.8% | +11.0% | -41.1% | +38.6% | 0.46 | 43 | 52% | +0.02 | [-0.72, +0.83] | 0.97 |
| MACD > signal | +415.7% | +48.0% | -35.5% | +40.7% | 1.16 | 42 | 50% | +0.71 | [+0.02, +1.40] | 0.04 |
| RSI 30/70 | +64.9% | +12.7% | -52.7% | +41.0% | 0.49 | 4 | 44% | +0.05 | [-0.69, +0.77] | 0.91 |
| Trailing stop 20% | +34.1% | +7.3% | -47.9% | +45.6% | 0.38 | 11 | 71% | -0.07 | [-0.69, +0.57] | 0.83 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.00 | [-0.91, +0.94] | 0.99 |

### AMZN (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +120.5% | +20.8% | -32.4% | +34.1% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +33.0% | +7.1% | -41.4% | +28.3% | 0.38 | 2 | 75% | -0.34 | [-0.96, +0.26] | 0.24 |
| Close > 50-day SMA | +22.1% | +4.9% | -44.6% | +23.3% | 0.32 | 35 | 63% | -0.40 | [-1.09, +0.22] | 0.24 |
| MACD > signal | -4.7% | -1.2% | -28.7% | +23.1% | 0.07 | 51 | 50% | -0.66 | [-1.31, +0.00] | 0.05 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.12 | [-0.62, +0.87] | 0.76 |
| Trailing stop 20% | +83.2% | +15.6% | -27.6% | +30.5% | 0.63 | 3 | 88% | -0.10 | [-0.42, +0.22] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.60 | [-1.50, +0.20] | 0.17 |

### IBM (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +154.1% | +25.0% | -37.5% | +32.0% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +67.9% | +13.2% | -28.7% | +22.7% | 0.66 | 3 | 71% | -0.20 | [-0.93, +0.47] | 0.56 |
| Close > 50-day SMA | +61.9% | +12.2% | -43.2% | +25.7% | 0.58 | 28 | 60% | -0.28 | [-0.77, +0.29] | 0.30 |
| MACD > signal | +136.4% | +22.8% | -43.1% | +24.3% | 0.97 | 30 | 51% | +0.11 | [-0.47, +0.88] | 0.75 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.62 | [-0.40, +1.58] | 0.20 |
| Trailing stop 20% | +92.9% | +17.0% | -45.9% | +30.8% | 0.67 | 3 | 92% | -0.19 | [-0.45, +0.02] | 0.10 |
| Volume breakout | +54.7% | +11.0% | -30.2% | +17.2% | 0.69 | 11 | 40% | -0.17 | [-1.08, +0.78] | 0.72 |

### GEV (2025-01-13 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +120.9% | +52.1% | -40.4% | +56.4% | 1.03 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.5% | -38.3% | +53.9% | 1.10 | 1 | 95% | +0.07 | [-0.21, +0.44] | 0.60 |
| Close > 50-day SMA | +79.1% | +36.1% | -32.7% | +43.1% | 0.93 | 15 | 61% | -0.09 | [-0.69, +0.56] | 0.74 |
| MACD > signal | +68.2% | +31.7% | -31.0% | +41.4% | 0.88 | 17 | 47% | -0.15 | [-0.97, +0.76] | 0.71 |
| RSI 30/70 | +31.0% | +15.4% | -40.4% | +36.2% | 0.58 | 1 | 33% | -0.45 | [-1.58, +0.71] | 0.45 |
| Trailing stop 20% | +44.2% | +21.4% | -45.9% | +49.3% | 0.64 | 5 | 84% | -0.39 | [-1.00, +0.08] | 0.15 |
| Volume breakout | +24.5% | +12.3% | -24.6% | +33.0% | 0.52 | 3 | 34% | -0.51 | [-1.75, +0.78] | 0.44 |

### CEG (2022-11-02 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +188.1% | +29.7% | -50.7% | +49.4% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.1% | -50.7% | +43.2% | 0.60 | 3 | 71% | -0.17 | [-0.64, +0.20] | 0.44 |
| Close > 50-day SMA | +128.2% | +22.5% | -43.6% | +37.1% | 0.73 | 49 | 56% | -0.04 | [-0.58, +0.47] | 0.89 |
| MACD > signal | +18.2% | +4.2% | -48.1% | +37.0% | 0.29 | 42 | 49% | -0.48 | [-1.08, +0.17] | 0.13 |
| RSI 30/70 | +95.2% | +17.9% | -28.7% | +32.7% | 0.66 | 3 | 38% | -0.11 | [-0.93, +0.66] | 0.78 |
| Trailing stop 20% | +87.2% | +16.7% | -56.7% | +44.0% | 0.57 | 9 | 84% | -0.20 | [-0.62, +0.20] | 0.36 |
| Volume breakout | +86.0% | +16.5% | -30.0% | +30.4% | 0.65 | 9 | 38% | -0.12 | [-0.81, +0.56] | 0.73 |

### VST (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +487.4% | +52.6% | -48.8% | +52.4% | 1.07 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +436.0% | +49.3% | -48.8% | +43.9% | 1.14 | 3 | 67% | +0.06 | [-0.27, +0.48] | 0.74 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.61 | [-1.25, +0.01] | 0.07 |
| MACD > signal | +73.0% | +14.0% | -49.0% | +37.2% | 0.54 | 47 | 51% | -0.53 | [-1.12, +0.17] | 0.12 |
| RSI 30/70 | +201.1% | +30.1% | -27.3% | +27.5% | 1.09 | 3 | 22% | +0.02 | [-0.82, +0.77] | 0.97 |
| Trailing stop 20% | +223.5% | +32.4% | -56.3% | +44.5% | 0.86 | 9 | 87% | -0.22 | [-0.66, +0.26] | 0.38 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.10 | [-0.69, +1.01] | 0.81 |

### DELL (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1025.7% | +78.3% | -59.6% | +59.8% | 1.26 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +470.1% | +51.6% | -52.7% | +52.9% | 1.04 | 3 | 70% | -0.22 | [-0.68, +0.20] | 0.34 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.24, +0.78] | 0.32 |
| MACD > signal | +186.3% | +28.6% | -57.7% | +43.3% | 0.79 | 45 | 53% | -0.47 | [-1.18, +0.17] | 0.18 |
| RSI 30/70 | +204.9% | +30.5% | -25.6% | +30.2% | 1.03 | 4 | 28% | -0.23 | [-1.13, +0.60] | 0.64 |
| Trailing stop 20% | +1019.7% | +78.1% | -55.9% | +51.4% | 1.37 | 7 | 80% | +0.11 | [-0.32, +0.53] | 0.59 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.19 | [-0.92, +0.46] | 0.57 |

### TSM (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +427.8% | +48.8% | -36.8% | +40.5% | 1.18 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +158.2% | +25.4% | -36.8% | +37.3% | 0.79 | 2 | 83% | -0.39 | [-0.91, +0.04] | 0.11 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.22 | [-0.80, +0.36] | 0.46 |
| MACD > signal | +121.1% | +20.9% | -32.1% | +28.6% | 0.80 | 45 | 49% | -0.38 | [-0.99, +0.20] | 0.21 |
| RSI 30/70 | +37.7% | +7.9% | -23.0% | +19.5% | 0.49 | 3 | 14% | -0.70 | [-1.59, +0.17] | 0.11 |
| Trailing stop 20% | +227.2% | +32.7% | -30.6% | +36.8% | 0.95 | 6 | 90% | -0.23 | [-0.62, +0.14] | 0.23 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.54 | [-1.40, +0.23] | 0.17 |

### BE (2022-09-21 to 2026-12-03)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +893.3% | +73.0% | -66.5% | +91.6% | 1.04 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +360.1% | +44.0% | -67.6% | +76.8% | 0.85 | 5 | 63% | -0.19 | [-0.79, +0.38] | 0.54 |
| Close > 50-day SMA | +413.9% | +47.8% | -49.4% | +69.4% | 0.89 | 31 | 51% | -0.15 | [-0.67, +0.38] | 0.58 |
| MACD > signal | +182.1% | +28.1% | -60.0% | +65.9% | 0.68 | 42 | 51% | -0.35 | [-1.12, +0.22] | 0.29 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.35 | [-1.25, +0.50] | 0.43 |
| Trailing stop 20% | +139.6% | +23.2% | -67.1% | +73.9% | 0.63 | 19 | 60% | -0.41 | [-0.92, +0.08] | 0.12 |
| Volume breakout | +277.6% | +37.4% | -58.1% | +61.0% | 0.80 | 11 | 30% | -0.24 | [-1.01, +0.49] | 0.52 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 103 trading days of history, needs 452); SPCX (only 121 trading days of history, needs 452).

### ALAB

Walk-forward test on 228 unseen days (2026-01-07 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.527 | 0.46 | 0.25 | 0.812 | 0.813 |
| Logistic regression | 0.5 | 0.522 | 0.767 | 0.508 | 0.256 | 0.445 | 0.813 |
| Gradient boosting | 0.487 | 0.522 | 0.87 | 0.472 | 0.279 | 0.645 | 0.813 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.2 | 0.0 |  |  |
| Ridge regression | 684.3 | -0.0363 | 0.478 | 0.865 |
| Gradient boosting | 703.4 | -0.0951 | 0.456 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.7%
  P(up) | Gradient boosting        49.4%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.49%
  80% range low                    -11.57%
  80% range high                   +14.19%
  daily volatility                 +9.97%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.767, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.529 | 0.815 | 0.488 | 0.25 | 1.046 | 1.105 |
| Logistic regression | 0.475 | 0.529 | 0.995 | 0.484 | 0.257 | 0.224 | 1.105 |
| Gradient boosting | 0.489 | 0.529 | 0.973 | 0.498 | 0.265 | 0.17 | 1.105 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 417.3 | 0.0 |  |  |
| Ridge regression | 421.5 | -0.0202 | 0.489 | 0.855 |
| Gradient boosting | 425.5 | -0.0392 | 0.491 | 0.969 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.0%
  P(up) | Gradient boosting        40.1%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.06%
  80% range low                    -10.17%
  80% range high                   +11.20%
  daily volatility                 +8.33%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.855, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.521 | 0.251 | 0.448 | 0.449 |
| Logistic regression | 0.5 | 0.516 | 0.791 | 0.511 | 0.256 | 0.309 | 0.449 |
| Gradient boosting | 0.484 | 0.516 | 0.943 | 0.478 | 0.27 | 0.274 | 0.449 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 309.3 | 0.0 |  |  |
| Ridge regression | 310.1 | -0.0047 | 0.515 | 0.557 |
| Gradient boosting | 314.5 | -0.0337 | 0.525 | 0.753 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.2%
  P(up) | Gradient boosting        52.1%
  P(up) | historical base rate     53.4%
  expected return (ridge)          -0.32%
  80% range low                    -9.87%
  80% range high                   +10.24%
  daily volatility                 +7.86%
```

Best out-of-sample AUC **0.511**; smallest p-value against a naive baseline 0.557, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.466 | 0.249 | 0.871 | 0.871 |
| Logistic regression | 0.536 | 0.538 | 0.551 | 0.549 | 0.253 | 1.178 | 0.871 |
| Gradient boosting | 0.54 | 0.538 | 0.483 | 0.547 | 0.26 | 0.721 | 0.871 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 492.6 | 0.0 |  |  |
| Ridge regression | 494.6 | -0.0083 | 0.56 | 0.688 |
| Gradient boosting | 499.1 | -0.0267 | 0.504 | 0.907 |

Forecast for the next session:

```
  P(up) | Logistic regression      32.6%
  P(up) | Gradient boosting        36.1%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -0.87%
  80% range low                    -10.72%
  80% range high                   +10.08%
  daily volatility                 +8.17%
```

Best out-of-sample AUC **0.549**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.501 | 0.251 | 0.965 | 0.966 |
| Logistic regression | 0.549 | 0.515 | 0.057 | 0.537 | 0.253 | 0.316 | 0.966 |
| Gradient boosting | 0.522 | 0.515 | 0.383 | 0.541 | 0.26 | 0.584 | 0.966 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.3 | 0.0 |  |  |
| Ridge regression | 208.0 | -0.0257 | 0.511 | 0.975 |
| Gradient boosting | 211.3 | -0.0587 | 0.496 | 0.993 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.6%
  P(up) | Gradient boosting        29.7%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.15%
  80% range low                    -3.32%
  80% range high                   +3.74%
  daily volatility                 +2.75%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.057, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.459 | 0.25 |  | -0.083 |
| Logistic regression | 0.531 | 0.516 | 0.261 | 0.534 | 0.25 | 0.206 | -0.083 |
| Gradient boosting | 0.515 | 0.516 | 0.551 | 0.526 | 0.261 | -0.153 | -0.083 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.5 | 0.0 |  |  |
| Ridge regression | 364.0 | -0.003 | 0.504 | 0.595 |
| Gradient boosting | 369.3 | -0.0325 | 0.507 | 0.938 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.3%
  P(up) | Gradient boosting        26.2%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.70%
  80% range low                    -5.68%
  80% range high                   +4.54%
  daily volatility                 +4.02%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.524 | 0.517 | 0.474 | 0.25 | 0.328 | 0.328 |
| Logistic regression | 0.516 | 0.524 | 0.65 | 0.525 | 0.254 | 0.446 | 0.328 |
| Gradient boosting | 0.553 | 0.524 | 0.093 | 0.549 | 0.255 | 0.895 | 0.328 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 252.6 | 0.0 |  |  |
| Ridge regression | 254.2 | -0.0127 | 0.525 | 0.741 |
| Gradient boosting | 259.4 | -0.054 | 0.531 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        52.7%
  P(up) | historical base rate     54.1%
  expected return (ridge)          -0.10%
  80% range low                    -5.75%
  80% range high                   +5.88%
  daily volatility                 +4.54%
```

Best out-of-sample AUC **0.549**; smallest p-value against a naive baseline 0.093, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.517 | 0.445 | 0.25 | 0.689 | 0.689 |
| Logistic regression | 0.505 | 0.502 | 0.449 | 0.503 | 0.254 | 0.816 | 0.689 |
| Gradient boosting | 0.529 | 0.502 | 0.108 | 0.526 | 0.264 | 0.732 | 0.689 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 370.7 | 0.0 |  |  |
| Ridge regression | 375.6 | -0.0268 | 0.505 | 0.961 |
| Gradient boosting | 379.5 | -0.0482 | 0.513 | 0.964 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.6%
  P(up) | Gradient boosting        47.4%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +0.62%
  80% range low                    -5.26%
  80% range high                   +6.86%
  daily volatility                 +4.70%
```

Best out-of-sample AUC **0.526**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.475 | 0.25 | 0.553 | 0.554 |
| Logistic regression | 0.544 | 0.511 | 0.068 | 0.557 | 0.249 | 0.852 | 0.554 |
| Gradient boosting | 0.509 | 0.511 | 0.551 | 0.515 | 0.265 | 0.048 | 0.554 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.5 | 0.0 |  |  |
| Ridge regression | 216.5 | -0.0189 | 0.545 | 0.891 |
| Gradient boosting | 224.3 | -0.0942 | 0.518 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.3%
  P(up) | Gradient boosting        44.8%
  P(up) | historical base rate     51.3%
  expected return (ridge)          +0.25%
  80% range low                    -3.30%
  80% range high                   +3.93%
  daily volatility                 +2.81%
```

Best out-of-sample AUC **0.557**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.545 | 0.545 | 0.518 | 0.477 | 0.248 | 0.525 | 0.525 |
| Logistic regression | 0.549 | 0.545 | 0.449 | 0.488 | 0.253 | 0.993 | 0.525 |
| Gradient boosting | 0.504 | 0.545 | 0.978 | 0.504 | 0.264 | 0.778 | 0.525 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 257.7 | 0.0 |  |  |
| Ridge regression | 259.8 | -0.0164 | 0.536 | 0.905 |
| Gradient boosting | 261.6 | -0.0301 | 0.513 | 0.966 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.9%
  P(up) | Gradient boosting        58.9%
  P(up) | historical base rate     55.3%
  expected return (ridge)          +0.30%
  80% range low                    -3.18%
  80% range high                   +3.90%
  daily volatility                 +2.76%
```

Best out-of-sample AUC **0.504**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 223 unseen days (2026-01-14 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.534 | 0.534 | 0.527 | 0.468 | 0.249 | 0.829 | 0.83 |
| Logistic regression | 0.502 | 0.534 | 0.843 | 0.504 | 0.258 | 0.49 | 0.83 |
| Gradient boosting | 0.525 | 0.534 | 0.632 | 0.519 | 0.272 | 0.975 | 0.83 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 343.3 | 0.0 |  |  |
| Ridge regression | 350.1 | -0.0401 | 0.538 | 0.812 |
| Gradient boosting | 361.0 | -0.1058 | 0.516 | 0.966 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.1%
  P(up) | Gradient boosting        45.2%
  P(up) | historical base rate     54.3%
  expected return (ridge)          -0.52%
  80% range low                    -6.49%
  80% range high                   +5.82%
  daily volatility                 +4.83%
```

Best out-of-sample AUC **0.519**; smallest p-value against a naive baseline 0.632, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 520 unseen days (2024-11-05 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.518 | 0.491 | 0.251 | 0.393 | 0.394 |
| Logistic regression | 0.471 | 0.504 | 0.938 | 0.497 | 0.26 | -0.052 | 0.394 |
| Gradient boosting | 0.481 | 0.504 | 0.864 | 0.472 | 0.274 | -0.024 | 0.394 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.0 | 0.0 |  |  |
| Ridge regression | 359.7 | -0.0443 | 0.471 | 0.983 |
| Gradient boosting | 361.5 | -0.0547 | 0.512 | 0.979 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.5%
  P(up) | Gradient boosting        63.0%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.14%
  80% range low                    -5.47%
  80% range high                   +5.49%
  daily volatility                 +4.28%
```

Best out-of-sample AUC **0.497**; smallest p-value against a naive baseline 0.864, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.492 | 0.251 | 0.45 | 0.45 |
| Logistic regression | 0.505 | 0.507 | 0.551 | 0.495 | 0.258 | 1.0 | 0.45 |
| Gradient boosting | 0.529 | 0.507 | 0.163 | 0.54 | 0.263 | 1.215 | 0.45 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 388.1 | 0.0 |  |  |
| Ridge regression | 389.5 | -0.007 | 0.496 | 0.636 |
| Gradient boosting | 400.3 | -0.0638 | 0.496 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.6%
  P(up) | Gradient boosting        44.6%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -0.44%
  80% range low                    -7.06%
  80% range high                   +6.65%
  daily volatility                 +5.37%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.473 | 0.25 | 1.133 | 1.133 |
| Logistic regression | 0.509 | 0.52 | 0.711 | 0.504 | 0.256 | 0.086 | 1.133 |
| Gradient boosting | 0.505 | 0.52 | 0.766 | 0.505 | 0.267 | 0.186 | 1.133 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 425.8 | 0.0 |  |  |
| Ridge regression | 432.6 | -0.0319 | 0.5 | 0.978 |
| Gradient boosting | 442.6 | -0.0803 | 0.493 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.6%
  P(up) | Gradient boosting        51.5%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.34%
  80% range low                    -9.91%
  80% range high                   +11.76%
  daily volatility                 +8.41%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.711, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.531 | 0.531 | 0.517 | 0.463 | 0.25 | 1.008 | 1.008 |
| Logistic regression | 0.533 | 0.531 | 0.483 | 0.53 | 0.251 | 0.995 | 1.008 |
| Gradient boosting | 0.502 | 0.531 | 0.921 | 0.506 | 0.263 | 0.863 | 1.008 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.0 | 0.0 |  |  |
| Ridge regression | 272.8 | 0.0087 | 0.516 | 0.355 |
| Gradient boosting | 282.4 | -0.0619 | 0.518 | 0.985 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.8%
  P(up) | Gradient boosting        41.8%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.18%
  80% range low                    -6.99%
  80% range high                   +7.14%
  daily volatility                 +5.52%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.355, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-24 to 2026-12-02).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.487 | 0.513 | 0.892 | 0.472 | 0.251 |  | 1.807 |
| Logistic regression | 0.478 | 0.513 | 0.952 | 0.466 | 0.266 | 0.804 | 1.807 |
| Gradient boosting | 0.475 | 0.513 | 0.967 | 0.476 | 0.27 | 0.742 | 1.807 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 668.9 | 0.0 |  |  |
| Ridge regression | 684.3 | -0.0466 | 0.473 | 0.992 |
| Gradient boosting | 683.9 | -0.0453 | 0.498 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.0%
  P(up) | Gradient boosting        30.8%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +1.15%
  80% range low                    -10.97%
  80% range high                   +14.92%
  daily volatility                 +9.96%
```

Best out-of-sample AUC **0.476**; smallest p-value against a naive baseline 0.952, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 1 | +0.80 | True | 430.33 | +28.3% | +34.9% | +22.6% | -1.2% | 25.1 | 420.98 | 433.98 | 403.36 | -4.2% | 23 | 9682.0 | 405.0 |  |
| LLY | 2 | +0.78 | True | 1390.95 | +35.4% | +23.9% | +29.6% | -3.6% | 27.2 | 1304.33 | 1446.39 | 1221.15 | -6.4% | 7 | 9130.0 | 582.0 |  |
| DELL | 3 | +0.74 | True | 376.18 | +203.6% | -10.6% | +97.3% | -36.0% | 10.9 | 331.07 | 376.93 | 263.83 | -20.3% | 14 | 4635.0 | 941.0 |  |
| KO | 4 | +0.73 | True | 94.85 | +36.8% | +25.7% | +17.8% | -4.1% | 26.8 | 92.56 | 99.13 | 89.05 | -3.8% | 108 | 9996.0 | 379.0 |  |
| XOM | 5 | +0.69 | True | 161.37 | +56.9% | +7.5% | +26.4% | -13.3% | 12.9 | 157.64 | 169.86 | 150.19 | -4.7% | 63 | 9931.0 | 470.0 |  |
| AMD | 6 | +0.69 | True | 490.43 | +124.8% | -6.3% | +92.8% | -24.5% | 27.9 | 476.89 | 586.47 | 395.96 | -17.0% | 12 | 5723.0 | 971.0 |  |
| JNJ | 7 | +0.48 | True | 264.38 | +31.7% | +17.0% | +25.1% | -7.0% | 22.9 | 258.04 | 284.9 | 245.36 | -4.9% | 38 | 9806.0 | 482.0 |  |
| PG | 8 | +0.47 | True | 175.15 | +14.3% | +26.2% | +20.8% | +0.0% | 23.5 | 170.49 | 175.5 | 164.85 | -3.3% | 58 | 9889.0 | 327.0 |  |
| AAPL | 9 | +0.44 | True | 346.85 | +16.3% | +11.6% | +22.0% | -3.3% | 32.8 | 344.32 | 359.26 | 329.15 | -4.4% | 29 | 9985.0 | 440.0 |  |
| MSFT | 10 | +0.42 | True | 467.11 | +7.0% | +9.5% | +27.9% | -15.8% | 19.3 | 451.87 | 545.22 | 421.4 | -6.7% | 22 | 9941.0 | 670.0 |  |
| LIN | 11 | +0.31 | True | 528.14 | +26.8% | +4.7% | +17.0% | -2.8% | 27.0 | 519.18 | 532.04 | 500.07 | -3.7% | 19 | 9864.0 | 363.0 |  |
| COST | 12 | +0.21 | True | 1095.26 | +11.2% | +16.2% | +18.9% | -0.2% | 43.7 | 1069.19 | 1100.01 | 1032.97 | -3.4% | 9 | 9623.0 | 326.0 |  |
| BE | 13 | +0.12 | True | 227.18 | +103.8% | -22.0% | +117.8% | -34.3% | 42.4 | 221.13 | 227.67 | 178.32 | -19.4% | 23 | 5086.0 | 985.0 |  |
| AMT | 14 | +0.07 | True | 181.78 | +10.9% | -4.3% | +30.3% | -6.7% | 26.0 | 180.75 | 194.38 | 171.84 | -4.9% | 55 | 9941.0 | 490.0 |  |
| NEE | 15 | +0.04 | True | 87.44 | +1.9% | +4.3% | +20.7% | -8.7% | 20.0 | 85.09 | 87.78 | 82.07 | -3.5% | 117 | 9955.0 | 353.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 103 trading days of history, needs 252); SPCX (only 121 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.4 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.0 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.6 | 2.4 | 1.3 | 5.3 | 6.2 | 4.7 | 1.5 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.2 | 6.8 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.4 | 4.1 | 2.1 | 4.3 | 4.8 | 4.6 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.5 | 4.0 | 4.7 | 4.7 | 0.6 |
| ETN | 4.5 | 4.1 | 2.5 | 2.6 | 5.3 | 7.1 | 4.7 | 2.9 |
| TSLA | 4.5 | 3.9 | 2.5 | 0.0 | 4.6 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 4.9 | 2.2 | 4.3 | 4.8 | 5.6 |
| IBM | 4.5 | 3.8 | 5.2 | 2.5 | 1.0 | 1.5 | 4.8 | 2.8 |
| GEV | 4.5 | 3.3 | 2.3 | 1.2 | 5.9 | 6.3 | 4.7 | 1.3 |
| CEG | 4.5 | 3.7 | 2.7 | 1.1 | 4.3 | 5.4 | 4.7 | 1.3 |
| VST | 4.5 | 3.5 | 2.4 | 0.3 | 5.1 | 5.9 | 4.7 | 0.4 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.1 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.9 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.4 | 6.8 | 8.3 | 1.2 | 3.6 | 4.9 | 9.3 |
| XOM | 4.5 | 6.4 | 0.0 | 18.1 | -0.7 | -1.3 | -0.0 | 20.3 |
| UNH | 4.5 | 5.0 | 7.1 | 3.2 | 0.3 | 1.2 | 4.8 | 3.6 |
| COST | 4.5 | 8.2 | 22.4 | 17.9 | -0.9 | -1.4 | 5.1 | 20.1 |
| TLT | 4.5 | 12.7 | 19.0 | 30.0 | 0.1 | 1.4 | 5.4 | 21.3 |
| GLD | 4.5 | 6.0 | 5.0 | 3.9 | 1.8 | 4.2 | 4.8 | 4.4 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 29.9% | 1.75 | 12.61 | 12.9% | BE |
| Inverse volatility | 19.6% | 2.09 | 16.53 | 7.6% | TSM |
| Risk parity | 14.5% | 2.43 | 20.96 | 5.4% | TLT |
| Minimum variance | 9.0% | 2.90 | 6.82 | 21.3% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.71: they tend to fall together
- NVDA and TSM have correlation 0.70: they tend to fall together
- ETN and GEV have correlation 0.75: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-03):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +59.3% | +29.8% | 1.71 | -24.5% |
| Inverse volatility | +40.8% | +21.4% | 1.71 | -16.3% |
| Risk parity | +31.6% | +16.4% | 1.76 | -11.4% |
| Minimum variance | +13.1% | +10.1% | 1.27 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,086 stock-days (18 watchlist stocks, 2021-12-07 to 2026-12-03), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 816 | -5.2% | +0.33% | 50% |
| down 1-3% | 2930 | -1.7% | +0.07% | 52% |
| within 1% | 10967 | +0.0% | +0.01% | 50% |
| up 1-3% | 3403 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 970 | +5.6% | -0.16% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-03 to 2026-12-02 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.9% a year (worst drawdown -35.9%) against +39.6% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.07 (95% block-bootstrap CI [-0.13, +0.27]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +39.6% | 34.6% | 1.14 | -41.3% |
| Board on the pre-market price | +42.9% | 34.6% | 1.21 | -35.9% |
| Equal-weight watchlist | +44.4% | 35.7% | 1.21 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
