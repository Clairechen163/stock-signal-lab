# stocklab report
Generated 2026-12-25 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-24 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 274.21 | +0.4% | +8.7% | 1/18 | 1/15 | 259.69 | 274.76 | 245.29 | buy rank 1/18; +9% vs 200-day average; distribution days |
| IBM | BUY | 284.53 | +1.6% | +20.8% | 4/18 | 0/15 | 270.39 | 286.76 | 253.03 | buy rank 4/18; +17% vs 200-day average; no sell warnings |
| TSLA | BUY | 393.52 | -0.1% | +2.3% | 6/18 | 0/15 | 385.50 | 425.61 | 352.80 | buy rank 6/18; +4% vs 200-day average; no sell warnings |
| AMD | WATCH | 481.10 | -1.3% | +16.4% | 2/18 | 3/15 | 453.83 | 513.87 | 386.82 | +5% vs 200-day average; below 50-day, distribution days, 20%+ off high |
| SPCX | WATCH* | 155.15 | +0.2% | +23.3% | 5/18 | 2/10 | 143.35 | 155.46 | 129.32 | +10% vs 50-day average; distribution days, 20%+ off high (provisional: 136 days of history) |
| CEG | WATCH | 280.65 | -0.4% | +14.6% | 8/18 | 4/15 | 257.72 | 282.22 | 236.94 | +3% vs 200-day average; death cross, distribution days, 20%+ off high |
| VST | WATCH | 148.74 | +0.6% | +23.4% | 12/18 | 3/15 | 134.37 | 149.04 | 122.64 | +1% vs 200-day average; death cross, distribution days |
| SKHY | AVOID* | 124.43 | -2.4% | +11.1% | 15/18 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 118 days of history) |
| DELL | REDUCE | 369.71 | +2.5% | +25.2% | 3/18 | 6/15 |  |  |  | -0% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| TSM | REDUCE | 348.11 | -0.5% | -0.0% | 7/18 | 7/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 335.28 | -0.2% | +5.0% | 9/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 212.42 | -2.3% | +35.8% | 10/18 | 6/15 |  |  |  | -7% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 289.20 | +1.3% | +4.6% | 11/18 | 7/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 813.74 | -0.1% | +12.9% | 13/18 | 6/15 |  |  |  | -14% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 160.61 | -2.4% | +22.1% | 14/18 | 7/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | REDUCE | 141.83 | +0.7% | -8.6% | 16/18 | 7/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike |
| FSLR | REDUCE | 149.78 | -0.6% | +1.2% | 17/18 | 7/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 207.05 | -2.3% | +8.2% | 18/18 | 7/15 |  |  |  | -23% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-22 to 2026-12-24): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +35.0% | 34.4% | 1.05 | -47.9% | 99% | 6.8 |
| Equal-weight watchlist | +43.8% | 35.2% | 1.21 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +12.9% | 17.4% | 0.78 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.16, 95% block-bootstrap CI [-0.67, +0.30].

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
ALAB  REDUCE  (score 7/15, close 207.05 on 2026-12-24)
  RSI 48 | -57.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                267.27  (price is below, -22.5%)
    50-day SMA                 225.38  (price is below, -8.1%)
    Chandelier stop            185.20  (price is above, +11.8%)
```

```
AMD  WATCH  (score 3/15, close 481.10 on 2026-12-24)
  RSI 52 | -25.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 485.44  (price is below, -0.9%)
    200-day SMA                458.08  (price is above, +5.0%)
    Chandelier stop            415.12  (price is above, +15.9%)
```

```
NVDA  REDUCE  (score 7/15, close 141.83 on 2026-12-24)
  RSI 47 | -40.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                197.56  (price is below, -28.2%)
    50-day SMA                 167.02  (price is below, -15.1%)
    Chandelier stop            133.97  (price is above, +5.9%)
```

```
MRVL  REDUCE  (score 7/15, close 160.61 on 2026-12-24)
  RSI 50 | -49.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                196.78  (price is below, -18.4%)
    50-day SMA                 171.78  (price is below, -6.5%)
    Chandelier stop            142.18  (price is above, +13.0%)
```

```
GOOG  REDUCE  (score 7/15, close 289.20 on 2026-12-24)
  RSI 56 | -27.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                330.89  (price is below, -12.6%)
    50-day SMA                 289.41  (price is below, -0.1%)
    Chandelier stop            271.59  (price is above, +6.5%)
```

```
FSLR  REDUCE  (score 7/15, close 149.78 on 2026-12-24)
  RSI 47 | -52.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                203.39  (price is below, -26.4%)
    50-day SMA                 161.94  (price is below, -7.5%)
    Chandelier stop            135.44  (price is above, +10.6%)
```

```
SKHY  WATCH  (score 3/10, close 124.43 on 2026-12-24)
  RSI 47 | -37.4% from high since listing
  Only 118 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 132.39  (price is below, -6.0%)
    Chandelier stop            116.56  (price is above, +6.8%)
```

```
ETN  REDUCE  (score 7/15, close 335.28 on 2026-12-24)
  RSI 50 | -26.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.67  (price is below, -14.2%)
    50-day SMA                 348.36  (price is below, -3.8%)
    Chandelier stop            325.37  (price is above, +3.0%)
```

```
TSLA  HOLD  (score 0/15, close 393.52 on 2026-12-24)
  RSI 55 | -18.9% from 52-week high
  Triggered: none
  Levels to watch:
    50-day SMA                 382.97  (price is above, +2.8%)
    Chandelier stop            381.45  (price is above, +3.2%)
    200-day SMA                378.92  (price is above, +3.9%)
```

```
SPCX  WATCH  (score 2/10, close 155.15 on 2026-12-24)
  RSI 62 | -26.6% from high since listing
  Only 136 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.58  (price is above, +9.6%)
    Chandelier stop            138.87  (price is above, +11.7%)
```

```
AMZN  HOLD  (score 1/15, close 274.21 on 2026-12-24)
  RSI 64 | -3.5% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 257.70  (price is above, +6.4%)
    Chandelier stop            254.00  (price is above, +8.0%)
    200-day SMA                250.89  (price is above, +9.3%)
```

```
IBM  HOLD  (score 0/15, close 284.53 on 2026-12-24)
  RSI 66 | -12.4% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            264.30  (price is above, +7.7%)
    50-day SMA                 253.88  (price is above, +12.1%)
    200-day SMA                243.47  (price is above, +16.9%)
```

```
GEV  REDUCE  (score 6/15, close 813.74 on 2026-12-24)
  RSI 55 | -30.7% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.55  (price is below, -13.8%)
    50-day SMA                 803.22  (price is above, +1.3%)
    Chandelier stop            754.00  (price is above, +7.9%)
```

```
CEG  WATCH  (score 4/15, close 280.65 on 2026-12-24)
  RSI 62 | -22.9% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                271.77  (price is above, +3.3%)
    50-day SMA                 257.72  (price is above, +8.9%)
    Chandelier stop            252.36  (price is above, +11.2%)
```

```
VST  WATCH  (score 3/15, close 148.74 on 2026-12-24)
  RSI 65 | -17.0% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    200-day SMA                147.00  (price is above, +1.2%)
    50-day SMA                 134.37  (price is above, +10.7%)
    Chandelier stop            134.12  (price is above, +10.9%)
```

```
DELL  REDUCE  (score 6/15, close 369.71 on 2026-12-24)
  RSI 55 | -37.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                371.16  (price is below, -0.4%)
    50-day SMA                 369.35  (price is above, +0.1%)
    Chandelier stop            311.99  (price is above, +18.5%)
```

```
TSM  REDUCE  (score 7/15, close 348.11 on 2026-12-24)
  RSI 47 | -28.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                399.74  (price is below, -12.9%)
    50-day SMA                 375.07  (price is below, -7.2%)
    Chandelier stop            334.68  (price is above, +4.0%)
```

```
BE  REDUCE  (score 6/15, close 212.42 on 2026-12-24)
  RSI 55 | -38.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                228.50  (price is below, -7.0%)
    50-day SMA                 197.61  (price is above, +7.5%)
    Chandelier stop            185.40  (price is above, +14.6%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1089 | +0.41% | +0.74% | -0.33% | 0.041 | 0.676 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1077 | +2.55% | +3.02% | -0.48% | 0.112 | 0.742 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1022 | +8.68% | +9.77% | -1.09% | 0.084 | 0.697 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 539 | +0.74% | +0.67% | +0.06% | 0.590 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 21d | 528 | +2.26% | +2.76% | -0.49% | 0.193 | 0.909 | 34% | 36% | weak (not significant) |
| below_sma200 | 63d | 489 | +10.27% | +8.69% | +1.57% | 0.919 | 1.000 | 34% | 36% | no edge |
| death_cross | 5d | 163 | +1.24% | +0.73% | +0.51% | 0.843 | 1.000 | 28% | 36% | no edge |
| death_cross | 21d | 153 | +4.47% | +2.89% | +1.58% | 0.924 | 1.000 | 28% | 36% | no edge |
| death_cross | 63d | 141 | +17.61% | +9.17% | +8.43% | 1.000 | 1.000 | 28% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.82% | -0.40% | 0.072 | 0.697 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.09% | +3.38% | -0.28% | 0.317 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 492 | +10.66% | +11.10% | -0.44% | 0.351 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.79% | +1.03% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.28% | +0.36% | 0.760 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 626 | +10.24% | +10.96% | -0.71% | 0.246 | 1.000 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1642 | +0.98% | +0.76% | +0.21% | 0.913 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1618 | +3.52% | +3.14% | +0.38% | 0.874 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1535 | +10.91% | +10.32% | +0.60% | 0.813 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1051 | +0.83% | +0.77% | +0.06% | 0.634 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1043 | +2.26% | +3.15% | -0.89% | 0.016 | 0.528 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 996 | +9.56% | +10.40% | -0.84% | 0.160 | 0.882 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 764 | +1.39% | +0.74% | +0.65% | 0.997 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 758 | +3.73% | +3.02% | +0.71% | 0.925 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 682 | +12.37% | +9.64% | +2.72% | 0.997 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 412 | +1.81% | +0.89% | +0.92% | 0.995 | 1.000 | 47% | 36% | no edge |
| drawdown_20 | 21d | 406 | +3.44% | +3.70% | -0.26% | 0.364 | 1.000 | 47% | 36% | weak (not significant) |
| drawdown_20 | 63d | 380 | +14.57% | +12.38% | +2.19% | 0.906 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 5d | 361 | +1.08% | +0.81% | +0.27% | 0.783 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 356 | +2.91% | +3.31% | -0.40% | 0.297 | 1.000 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.91% | -0.17% | 0.466 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1378 | +1.02% | +0.76% | +0.26% | 0.931 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1356 | +3.64% | +3.15% | +0.49% | 0.904 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1288 | +11.77% | +10.33% | +1.44% | 0.970 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 118 trading days of history, needs 452); SPCX (only 136 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +44.1% | +20.4% | -63.2% | +99.3% | 0.68 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.4% | -74.0% | +89.3% | -0.25 | 3 | 75% | -0.93 | [-1.76, -0.24] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.6% | -66.4% | +68.2% | 0.29 | 11 | 49% | -0.39 | [-1.57, +0.64] | 0.45 |
| MACD > signal | +32.9% | +15.5% | -70.4% | +69.5% | 0.55 | 23 | 52% | -0.13 | [-1.26, +1.02] | 0.81 |
| RSI 30/70 | +6.2% | +3.1% | -50.3% | +47.9% | 0.30 | 1 | 21% | -0.39 | [-1.82, +1.03] | 0.61 |
| Trailing stop 20% | -24.2% | -13.1% | -69.1% | +70.1% | 0.15 | 10 | 53% | -0.53 | [-1.68, +0.48] | 0.32 |
| Volume breakout | +91.8% | +39.2% | -55.7% | +61.3% | 0.84 | 4 | 39% | +0.16 | [-1.01, +1.22] | 0.81 |

### AMD (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +731.2% | +65.8% | -63.0% | +59.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +351.0% | +43.3% | -39.1% | +51.4% | 0.95 | 1 | 68% | -0.19 | [-0.70, +0.25] | 0.46 |
| Close > 50-day SMA | +135.0% | +22.6% | -53.5% | +44.1% | 0.68 | 38 | 54% | -0.46 | [-1.06, +0.05] | 0.11 |
| MACD > signal | +281.6% | +37.7% | -42.4% | +42.3% | 0.96 | 41 | 51% | -0.18 | [-0.76, +0.37] | 0.53 |
| RSI 30/70 | +63.9% | +12.5% | -54.7% | +35.1% | 0.51 | 3 | 35% | -0.63 | [-1.52, +0.27] | 0.15 |
| Trailing stop 20% | +216.8% | +31.7% | -58.9% | +51.2% | 0.79 | 11 | 73% | -0.35 | [-0.87, +0.11] | 0.14 |
| Volume breakout | +161.9% | +25.8% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.34 | [-1.01, +0.32] | 0.31 |

### NVDA (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1139.1% | +82.3% | -50.1% | +52.1% | 1.41 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.27 | [-0.79, +0.14] | 0.23 |
| Close > 50-day SMA | +346.8% | +42.9% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.30 | [-0.96, +0.38] | 0.40 |
| MACD > signal | +128.8% | +21.8% | -54.6% | +34.5% | 0.74 | 41 | 51% | -0.66 | [-1.40, +0.04] | 0.06 |
| RSI 30/70 | +4.9% | +1.2% | -36.3% | +23.7% | 0.16 | 1 | 6% | -1.25 | [-2.18, -0.31] | 0.02 |
| Trailing stop 20% | +918.8% | +74.0% | -36.6% | +44.5% | 1.46 | 7 | 89% | +0.06 | [-0.39, +0.53] | 0.81 |
| Volume breakout | +211.5% | +31.1% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.25 | [-1.20, +0.54] | 0.59 |

### MRVL (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +328.5% | +41.5% | -61.3% | +68.6% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.41 | [-0.83, -0.01] | 0.06 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 57% | -0.36 | [-0.99, +0.19] | 0.23 |
| MACD > signal | +187.4% | +28.6% | -62.5% | +50.7% | 0.74 | 42 | 52% | -0.10 | [-0.82, +0.58] | 0.79 |
| RSI 30/70 | +67.2% | +13.1% | -32.1% | +33.4% | 0.53 | 2 | 22% | -0.31 | [-1.23, +0.64] | 0.51 |
| Trailing stop 20% | +142.5% | +23.5% | -53.3% | +57.3% | 0.65 | 14 | 76% | -0.19 | [-0.71, +0.26] | 0.43 |
| Volume breakout | +76.0% | +14.4% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.32 | [-1.19, +0.46] | 0.43 |

### GOOG (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +197.1% | +29.7% | -35.0% | +32.0% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.01 | [-0.48, +0.51] | 0.98 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.23 | [-0.86, +0.42] | 0.52 |
| MACD > signal | +27.9% | +6.0% | -26.3% | +22.3% | 0.37 | 44 | 51% | -0.60 | [-1.32, +0.03] | 0.08 |
| RSI 30/70 | +53.1% | +10.7% | -19.5% | +17.7% | 0.66 | 4 | 25% | -0.31 | [-1.20, +0.62] | 0.52 |
| Trailing stop 20% | +66.9% | +13.0% | -40.4% | +29.3% | 0.56 | 6 | 89% | -0.41 | [-0.87, -0.01] | 0.06 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.01 | [-0.81, +0.74] | 0.97 |

### FSLR (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +18.0% | +4.0% | -60.0% | +55.4% | 0.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +10.8% | +2.5% | -51.1% | +41.1% | 0.26 | 4 | 56% | -0.08 | [-0.70, +0.51] | 0.77 |
| Close > 50-day SMA | +31.0% | +6.6% | -46.8% | +39.8% | 0.36 | 29 | 47% | +0.01 | [-0.59, +0.56] | 0.96 |
| MACD > signal | -60.4% | -19.9% | -74.1% | +41.0% | -0.34 | 48 | 51% | -0.68 | [-1.34, -0.08] | 0.04 |
| RSI 30/70 | +28.2% | +6.1% | -42.8% | +31.4% | 0.34 | 2 | 30% | -0.00 | [-0.97, +0.77] | 0.99 |
| Trailing stop 20% | -0.7% | -0.2% | -57.9% | +44.9% | 0.22 | 12 | 66% | -0.13 | [-0.68, +0.38] | 0.65 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.34 | [-1.23, +0.50] | 0.44 |

### ETN (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.6% | +25.9% | -34.5% | +34.7% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.6% | 0.46 | 3 | 84% | -0.38 | [-0.80, -0.02] | 0.06 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.34 | [-0.95, +0.33] | 0.30 |
| MACD > signal | +30.7% | +6.6% | -31.4% | +22.7% | 0.40 | 49 | 51% | -0.44 | [-1.13, +0.28] | 0.22 |
| RSI 30/70 | +15.7% | +3.5% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.48 | [-1.49, +0.60] | 0.35 |
| Trailing stop 20% | +189.9% | +28.9% | -23.6% | +30.5% | 0.99 | 2 | 92% | +0.15 | [-0.10, +0.47] | 0.29 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.49 | [-1.29, +0.34] | 0.24 |

### TSLA (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +81.1% | +15.2% | -53.8% | +58.5% | 0.53 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -29.5% | -8.0% | -62.9% | +40.6% | -0.01 | 4 | 48% | -0.54 | [-1.40, +0.26] | 0.17 |
| Close > 50-day SMA | +39.7% | +8.3% | -41.1% | +38.9% | 0.40 | 43 | 53% | -0.13 | [-0.86, +0.65] | 0.75 |
| MACD > signal | +345.7% | +42.9% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.54 | [-0.13, +1.24] | 0.13 |
| RSI 30/70 | +56.8% | +11.3% | -52.7% | +41.5% | 0.46 | 4 | 45% | -0.07 | [-0.70, +0.64] | 0.84 |
| Trailing stop 20% | +41.1% | +8.6% | -47.9% | +46.5% | 0.41 | 11 | 73% | -0.12 | [-0.73, +0.45] | 0.69 |
| Volume breakout | +40.5% | +8.4% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.09 | [-0.99, +0.88] | 0.86 |

### AMZN (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +142.8% | +23.6% | -32.2% | +33.9% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +41.0% | +8.5% | -41.4% | +28.4% | 0.43 | 2 | 76% | -0.36 | [-0.97, +0.18] | 0.21 |
| Close > 50-day SMA | +22.1% | +4.9% | -47.1% | +23.4% | 0.32 | 37 | 64% | -0.47 | [-1.15, +0.19] | 0.20 |
| MACD > signal | +1.8% | +0.4% | -27.4% | +23.0% | 0.13 | 51 | 50% | -0.66 | [-1.38, +0.05] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.05 | [-0.71, +0.79] | 0.91 |
| Trailing stop 20% | +95.5% | +17.3% | -29.6% | +30.3% | 0.68 | 3 | 88% | -0.11 | [-0.45, +0.23] | 0.49 |
| Volume breakout | +3.8% | +0.9% | -38.8% | +19.2% | 0.14 | 12 | 46% | -0.65 | [-1.50, +0.17] | 0.14 |

### IBM (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +180.6% | +27.9% | -37.5% | +32.1% | 0.93 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +75.3% | +14.3% | -28.7% | +22.8% | 0.70 | 2 | 72% | -0.23 | [-0.93, +0.42] | 0.50 |
| Close > 50-day SMA | +67.7% | +13.1% | -43.2% | +26.0% | 0.61 | 28 | 62% | -0.32 | [-0.80, +0.25] | 0.23 |
| MACD > signal | +154.5% | +25.0% | -43.1% | +24.6% | 1.03 | 29 | 52% | +0.10 | [-0.47, +0.83] | 0.75 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.41 | [-0.71, +1.33] | 0.43 |
| Trailing stop 20% | +113.0% | +19.8% | -45.9% | +30.9% | 0.74 | 3 | 92% | -0.19 | [-0.43, +0.01] | 0.08 |
| Volume breakout | +62.6% | +12.3% | -31.5% | +17.7% | 0.74 | 11 | 42% | -0.19 | [-1.13, +0.81] | 0.66 |

### GEV (2025-01-13 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +113.6% | +47.6% | -41.7% | +56.7% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +54.4% | -38.3% | +53.1% | 1.09 | 1 | 92% | +0.11 | [-0.22, +0.49] | 0.53 |
| Close > 50-day SMA | +77.3% | +34.2% | -34.6% | +42.5% | 0.91 | 16 | 60% | -0.07 | [-0.68, +0.56] | 0.83 |
| MACD > signal | +38.3% | +18.1% | -39.5% | +41.7% | 0.61 | 18 | 48% | -0.36 | [-1.23, +0.52] | 0.39 |
| RSI 30/70 | +26.7% | +12.9% | -41.7% | +37.5% | 0.51 | 1 | 35% | -0.46 | [-1.59, +0.64] | 0.42 |
| Trailing stop 20% | +42.6% | +20.0% | -47.5% | +48.6% | 0.62 | 5 | 82% | -0.35 | [-0.96, +0.20] | 0.23 |
| Volume breakout | +24.5% | +11.9% | -24.6% | +32.5% | 0.51 | 3 | 33% | -0.46 | [-1.76, +0.66] | 0.44 |

### CEG (2022-11-02 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +206.8% | +31.2% | -50.7% | +49.5% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.8% | -50.7% | +42.9% | 0.59 | 3 | 70% | -0.20 | [-0.67, +0.22] | 0.39 |
| Close > 50-day SMA | +133.9% | +22.9% | -43.6% | +36.9% | 0.74 | 49 | 56% | -0.05 | [-0.57, +0.52] | 0.85 |
| MACD > signal | +20.7% | +4.7% | -48.1% | +36.8% | 0.30 | 43 | 49% | -0.49 | [-1.13, +0.17] | 0.13 |
| RSI 30/70 | +107.9% | +19.4% | -31.6% | +33.1% | 0.70 | 3 | 39% | -0.10 | [-0.81, +0.67] | 0.80 |
| Trailing stop 20% | +99.4% | +18.2% | -58.4% | +44.1% | 0.60 | 9 | 84% | -0.20 | [-0.61, +0.20] | 0.36 |
| Volume breakout | +85.9% | +16.2% | -30.2% | +30.2% | 0.65 | 9 | 38% | -0.15 | [-0.82, +0.56] | 0.70 |

### VST (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +634.4% | +60.9% | -48.8% | +52.4% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +501.6% | +53.4% | -48.8% | +43.6% | 1.21 | 3 | 65% | +0.03 | [-0.33, +0.45] | 0.88 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.4% | +37.9% | 0.47 | 44 | 62% | -0.71 | [-1.34, -0.09] | 0.03 |
| MACD > signal | +92.7% | +17.0% | -49.9% | +37.6% | 0.61 | 47 | 52% | -0.56 | [-1.21, +0.14] | 0.09 |
| RSI 30/70 | +183.5% | +28.2% | -27.3% | +25.1% | 1.11 | 2 | 13% | -0.06 | [-0.94, +0.75] | 0.89 |
| Trailing stop 20% | +263.1% | +36.0% | -56.3% | +44.2% | 0.92 | 9 | 85% | -0.25 | [-0.73, +0.21] | 0.28 |
| Volume breakout | +279.6% | +37.5% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.00 | [-0.74, +0.80] | 0.99 |

### DELL (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1088.6% | +80.5% | -59.6% | +60.2% | 1.27 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +460.3% | +50.9% | -52.7% | +53.7% | 1.03 | 3 | 71% | -0.25 | [-0.68, +0.19] | 0.26 |
| Close > 50-day SMA | +1326.9% | +88.6% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.25 | [-0.26, +0.81] | 0.34 |
| MACD > signal | +212.2% | +31.2% | -57.7% | +44.2% | 0.83 | 45 | 53% | -0.45 | [-1.13, +0.23] | 0.20 |
| RSI 30/70 | +163.5% | +26.0% | -25.6% | +29.5% | 0.93 | 4 | 19% | -0.35 | [-1.26, +0.53] | 0.48 |
| Trailing stop 20% | +1103.0% | +81.0% | -55.9% | +51.1% | 1.41 | 7 | 79% | +0.13 | [-0.29, +0.59] | 0.53 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.20 | [-0.93, +0.41] | 0.53 |

### TSM (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +478.2% | +52.0% | -36.8% | +40.5% | 1.24 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.53 | [-1.02, -0.11] | 0.01 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.5% | 0.96 | 37 | 68% | -0.27 | [-0.83, +0.26] | 0.33 |
| MACD > signal | +124.3% | +21.3% | -32.1% | +28.6% | 0.82 | 45 | 50% | -0.42 | [-1.07, +0.28] | 0.17 |
| RSI 30/70 | +45.6% | +9.4% | -23.0% | +19.7% | 0.55 | 3 | 14% | -0.68 | [-1.58, +0.20] | 0.11 |
| Trailing stop 20% | +366.6% | +44.4% | -30.6% | +36.7% | 1.19 | 5 | 90% | -0.05 | [-0.46, +0.32] | 0.77 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.59 | [-1.36, +0.14] | 0.13 |

### BE (2022-10-11 to 2026-12-24)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1174.4% | +83.6% | -66.5% | +91.7% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +531.3% | +55.2% | -67.6% | +76.3% | 0.95 | 5 | 61% | -0.15 | [-0.77, +0.39] | 0.60 |
| Close > 50-day SMA | +371.7% | +44.8% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.24 | [-0.77, +0.27] | 0.37 |
| MACD > signal | +121.2% | +20.9% | -60.0% | +66.3% | 0.60 | 43 | 52% | -0.51 | [-1.27, +0.10] | 0.14 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.41 | [-1.33, +0.42] | 0.33 |
| Trailing stop 20% | +209.3% | +30.9% | -60.6% | +74.9% | 0.71 | 19 | 62% | -0.39 | [-0.91, +0.13] | 0.13 |
| Volume breakout | +224.4% | +32.4% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.36 | [-1.13, +0.32] | 0.35 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 118 trading days of history, needs 452); SPCX (only 136 trading days of history, needs 452).

### ALAB

Walk-forward test on 243 unseen days (2026-01-07 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.526 | 0.464 | 0.25 | 0.746 | 0.746 |
| Logistic regression | 0.494 | 0.519 | 0.798 | 0.5 | 0.257 | 0.292 | 0.746 |
| Gradient boosting | 0.498 | 0.519 | 0.76 | 0.49 | 0.275 | 0.658 | 0.746 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.7 | 0.0 |  |  |
| Ridge regression | 681.4 | -0.0322 | 0.477 | 0.844 |
| Gradient boosting | 699.4 | -0.0875 | 0.465 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.7%
  P(up) | Gradient boosting        58.7%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.50%
  80% range low                    -7.49%
  80% range high                   +9.19%
  daily volatility                 +6.47%
```

Best out-of-sample AUC **0.500**; smallest p-value against a naive baseline 0.760, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.523 | 0.526 | 0.585 | 0.487 | 0.25 | 1.159 | 1.054 |
| Logistic regression | 0.494 | 0.526 | 0.943 | 0.477 | 0.259 | 0.806 | 1.054 |
| Gradient boosting | 0.512 | 0.526 | 0.766 | 0.503 | 0.266 | 0.876 | 1.054 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.7 | 0.0 |  |  |
| Ridge regression | 427.9 | -0.015 | 0.492 | 0.765 |
| Gradient boosting | 433.1 | -0.0399 | 0.479 | 0.957 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.2%
  P(up) | Gradient boosting        59.5%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.75%
  80% range low                    -5.90%
  80% range high                   +7.86%
  daily volatility                 +5.32%
```

Best out-of-sample AUC **0.503**; smallest p-value against a naive baseline 0.765, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.512 | 0.512 | 0.517 | 0.511 | 0.251 | 0.277 | 0.277 |
| Logistic regression | 0.505 | 0.512 | 0.649 | 0.505 | 0.259 | 0.288 | 0.277 |
| Gradient boosting | 0.523 | 0.512 | 0.32 | 0.497 | 0.269 | 0.408 | 0.277 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 317.1 | 0.0 |  |  |
| Ridge regression | 320.0 | -0.0186 | 0.492 | 0.708 |
| Gradient boosting | 323.4 | -0.0402 | 0.537 | 0.791 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.9%
  P(up) | Gradient boosting        68.1%
  P(up) | historical base rate     53.6%
  expected return (ridge)          -0.15%
  80% range low                    -5.55%
  80% range high                   +5.56%
  daily volatility                 +4.34%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.465 | 0.249 | 0.815 | 0.816 |
| Logistic regression | 0.534 | 0.535 | 0.551 | 0.546 | 0.252 | 0.716 | 0.816 |
| Gradient boosting | 0.534 | 0.535 | 0.551 | 0.55 | 0.259 | 0.396 | 0.816 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.1 | 0.0 |  |  |
| Ridge regression | 501.1 | -0.016 | 0.548 | 0.794 |
| Gradient boosting | 512.9 | -0.0646 | 0.475 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.5%
  P(up) | Gradient boosting        32.0%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +1.09%
  80% range low                    -4.79%
  80% range high                   +7.33%
  daily volatility                 +4.67%
```

Best out-of-sample AUC **0.550**; smallest p-value against a naive baseline 0.551, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.503 | 0.251 | 0.943 | 0.944 |
| Logistic regression | 0.537 | 0.51 | 0.108 | 0.538 | 0.254 | 0.359 | 0.944 |
| Gradient boosting | 0.494 | 0.51 | 0.791 | 0.534 | 0.261 | 0.025 | 0.944 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.2 | 0.0 |  |  |
| Ridge regression | 209.9 | -0.0259 | 0.501 | 0.974 |
| Gradient boosting | 213.2 | -0.0585 | 0.535 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.5%
  P(up) | Gradient boosting        48.7%
  P(up) | historical base rate     53.2%
  expected return (ridge)          +0.09%
  80% range low                    -3.04%
  80% range high                   +3.32%
  daily volatility                 +2.48%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.467 | 0.25 |  | 0.017 |
| Logistic regression | 0.537 | 0.515 | 0.163 | 0.55 | 0.249 | 0.181 | 0.017 |
| Gradient boosting | 0.501 | 0.515 | 0.766 | 0.522 | 0.262 | -0.509 | 0.017 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 361.1 | 0.0 |  |  |
| Ridge regression | 361.3 | -0.0011 | 0.512 | 0.533 |
| Gradient boosting | 369.2 | -0.0454 | 0.537 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.7%
  P(up) | Gradient boosting        31.4%
  P(up) | historical base rate     48.7%
  expected return (ridge)          -0.79%
  80% range low                    -3.90%
  80% range high                   +2.41%
  daily volatility                 +2.48%
```

Best out-of-sample AUC **0.550**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.517 | 0.459 | 0.251 | 0.199 | 0.2 |
| Logistic regression | 0.519 | 0.519 | 0.517 | 0.534 | 0.254 | 0.288 | 0.2 |
| Gradient boosting | 0.535 | 0.519 | 0.234 | 0.544 | 0.259 | 0.288 | 0.2 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.3 | 0.0 |  |  |
| Ridge regression | 257.3 | -0.0077 | 0.515 | 0.651 |
| Gradient boosting | 263.1 | -0.054 | 0.508 | 0.972 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.1%
  P(up) | Gradient boosting        49.5%
  P(up) | historical base rate     54.2%
  expected return (ridge)          -0.35%
  80% range low                    -3.99%
  80% range high                   +3.42%
  daily volatility                 +2.90%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.517 | 0.46 | 0.25 | 0.744 | 0.744 |
| Logistic regression | 0.51 | 0.503 | 0.383 | 0.498 | 0.254 | 0.959 | 0.744 |
| Gradient boosting | 0.521 | 0.503 | 0.209 | 0.536 | 0.262 | 0.675 | 0.744 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.4 | 0.0 |  |  |
| Ridge regression | 376.6 | -0.0279 | 0.499 | 0.974 |
| Gradient boosting | 378.9 | -0.0404 | 0.506 | 0.971 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.2%
  P(up) | Gradient boosting        38.9%
  P(up) | historical base rate     51.1%
  expected return (ridge)          -0.42%
  80% range low                    -4.78%
  80% range high                   +4.14%
  daily volatility                 +3.49%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.519 | 0.519 | 0.517 | 0.453 | 0.25 | 0.674 | 0.675 |
| Logistic regression | 0.53 | 0.519 | 0.32 | 0.542 | 0.251 | 0.731 | 0.675 |
| Gradient boosting | 0.534 | 0.519 | 0.261 | 0.528 | 0.264 | 0.692 | 0.675 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.7 | 0.0 |  |  |
| Ridge regression | 217.3 | -0.0243 | 0.53 | 0.924 |
| Gradient boosting | 225.9 | -0.1073 | 0.517 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.0%
  P(up) | Gradient boosting        50.7%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -0.02%
  80% range low                    -2.36%
  80% range high                   +2.37%
  daily volatility                 +1.85%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.474 | 0.25 | 0.492 | 0.492 |
| Logistic regression | 0.534 | 0.535 | 0.551 | 0.508 | 0.252 | 0.599 | 0.492 |
| Gradient boosting | 0.514 | 0.535 | 0.857 | 0.537 | 0.259 | 0.486 | 0.492 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.4 | 0.0 |  |  |
| Ridge regression | 261.7 | -0.0181 | 0.537 | 0.896 |
| Gradient boosting | 261.5 | -0.0159 | 0.539 | 0.814 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.0%
  P(up) | Gradient boosting        68.3%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.41%
  80% range low                    -3.78%
  80% range high                   +3.08%
  daily volatility                 +2.69%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.551, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 238 unseen days (2026-01-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.527 | 0.46 | 0.249 | 0.726 | 0.727 |
| Logistic regression | 0.5 | 0.538 | 0.891 | 0.51 | 0.258 | 0.381 | 0.727 |
| Gradient boosting | 0.534 | 0.538 | 0.578 | 0.529 | 0.269 | 1.086 | 0.727 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 348.5 | 0.0 |  |  |
| Ridge regression | 358.4 | -0.0576 | 0.538 | 0.907 |
| Gradient boosting | 364.4 | -0.0933 | 0.517 | 0.957 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.5%
  P(up) | Gradient boosting        53.6%
  P(up) | historical base rate     54.5%
  expected return (ridge)          +0.08%
  80% range low                    -4.89%
  80% range high                   +5.31%
  daily volatility                 +3.97%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.578, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 535 unseen days (2024-11-05 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.489 | 0.251 | 0.443 | 0.443 |
| Logistic regression | 0.471 | 0.505 | 0.945 | 0.491 | 0.26 | -0.016 | 0.443 |
| Gradient boosting | 0.475 | 0.505 | 0.923 | 0.472 | 0.274 | -0.064 | 0.443 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.2 | 0.0 |  |  |
| Ridge regression | 359.1 | -0.0455 | 0.473 | 0.986 |
| Gradient boosting | 360.2 | -0.0517 | 0.508 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.3%
  P(up) | Gradient boosting        60.6%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.66%
  80% range low                    -4.68%
  80% range high                   +3.53%
  daily volatility                 +3.22%
```

Best out-of-sample AUC **0.491**; smallest p-value against a naive baseline 0.923, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.508 | 0.508 | 0.517 | 0.483 | 0.251 | 0.407 | 0.407 |
| Logistic regression | 0.492 | 0.508 | 0.791 | 0.488 | 0.258 | 0.814 | 0.407 |
| Gradient boosting | 0.512 | 0.508 | 0.449 | 0.53 | 0.266 | 0.986 | 0.407 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 386.5 | 0.0 |  |  |
| Ridge regression | 389.1 | -0.0135 | 0.501 | 0.732 |
| Gradient boosting | 397.9 | -0.0603 | 0.506 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.3%
  P(up) | Gradient boosting        41.4%
  P(up) | historical base rate     53.2%
  expected return (ridge)          -1.29%
  80% range low                    -4.72%
  80% range high                   +2.26%
  daily volatility                 +2.76%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.465 | 0.25 | 1.056 | 1.056 |
| Logistic regression | 0.499 | 0.515 | 0.791 | 0.512 | 0.255 | -0.023 | 1.056 |
| Gradient boosting | 0.517 | 0.515 | 0.483 | 0.513 | 0.266 | 0.272 | 1.056 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 430.9 | 0.0 |  |  |
| Ridge regression | 437.4 | -0.0306 | 0.497 | 0.984 |
| Gradient boosting | 446.7 | -0.075 | 0.543 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.8%
  P(up) | Gradient boosting        49.9%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.15%
  80% range low                    -6.26%
  80% range high                   +6.35%
  daily volatility                 +4.92%
```

Best out-of-sample AUC **0.513**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.523 | 0.523 | 0.517 | 0.464 | 0.25 | 0.865 | 0.865 |
| Logistic regression | 0.535 | 0.523 | 0.29 | 0.534 | 0.251 | 0.859 | 0.865 |
| Gradient boosting | 0.519 | 0.523 | 0.585 | 0.531 | 0.258 | 1.125 | 0.865 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.4 | 0.0 |  |  |
| Ridge regression | 277.4 | 0.0004 | 0.514 | 0.493 |
| Gradient boosting | 284.9 | -0.0546 | 0.499 | 0.963 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.2%
  P(up) | Gradient boosting        38.8%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.52%
  80% range low                    -3.60%
  80% range high                   +4.82%
  daily volatility                 +3.27%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 551 unseen days (2024-10-14 to 2026-12-23).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.477 | 0.514 | 0.96 | 0.467 | 0.251 | 0.012 | 1.777 |
| Logistic regression | 0.49 | 0.514 | 0.875 | 0.466 | 0.266 | 1.28 | 1.777 |
| Gradient boosting | 0.53 | 0.514 | 0.234 | 0.492 | 0.267 | 1.856 | 1.777 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.7 | 0.0 |  |  |
| Ridge regression | 689.2 | -0.0527 | 0.468 | 0.999 |
| Gradient boosting | 686.5 | -0.0445 | 0.488 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.8%
  P(up) | Gradient boosting        23.2%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +0.30%
  80% range low                    -8.15%
  80% range high                   +9.54%
  daily volatility                 +6.87%
```

Best out-of-sample AUC **0.492**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.89 | True | 94.07 | +42.4% | +15.2% | +17.5% | -4.9% | 26.6 | 92.62 | 97.24 | 89.73 | -3.1% | 107 | 9911.0 | 309.0 |  |
| V | 2 | +0.81 | True | 447.41 | +18.9% | +33.6% | +22.7% | +0.0% | 26.1 | 431.23 | 448.3 | 415.84 | -3.6% | 23 | 9918.0 | 354.0 |  |
| LLY | 3 | +0.77 | True | 1349.81 | +32.1% | +12.0% | +29.7% | -6.5% | 26.5 | 1317.44 | 1431.4 | 1252.71 | -4.9% | 7 | 9222.0 | 453.0 |  |
| AAPL | 4 | +0.77 | True | 345.67 | +30.5% | +22.0% | +22.0% | -3.6% | 32.7 | 345.58 | 359.26 | 332.33 | -3.8% | 28 | 9676.0 | 371.0 |  |
| XOM | 5 | +0.74 | True | 160.16 | +36.0% | +18.8% | +27.6% | -13.9% | 13.1 | 157.77 | 163.64 | 151.11 | -4.2% | 63 | 9939.0 | 420.0 |  |
| PG | 6 | +0.73 | True | 176.49 | +24.0% | +20.1% | +20.2% | -0.3% | 23.7 | 174.13 | 177.43 | 169.06 | -2.9% | 57 | 9925.0 | 289.0 |  |
| COST | 7 | +0.58 | True | 1051.81 | +32.1% | +13.9% | +19.6% | -4.8% | 42.0 | 1036.23 | 1107.25 | 1001.15 | -3.4% | 9 | 9326.0 | 316.0 |  |
| JNJ | 8 | +0.58 | True | 257.76 | +37.2% | +2.2% | +25.9% | -9.3% | 22.9 | 252.55 | 276.06 | 242.13 | -4.1% | 39 | 9849.0 | 406.0 |  |
| AMD | 9 | +0.48 | True | 481.10 | +92.3% | -7.8% | +96.6% | -25.9% | 27.3 | 453.83 | 513.87 | 386.82 | -14.8% | 14 | 6354.0 | 938.0 |  |
| MSFT | 10 | +0.46 | True | 466.63 | +2.8% | +25.6% | +32.3% | -15.9% | 19.3 | 456.63 | 493.84 | 429.48 | -5.9% | 21 | 9589.0 | 570.0 |  |
| AMT | 11 | +0.43 | True | 204.29 | +9.0% | +17.6% | +30.1% | +0.0% | 29.2 | 191.19 | 204.7 | 183.54 | -4.0% | 52 | 9942.0 | 398.0 |  |
| LIN | 12 | +0.40 | True | 508.25 | +22.8% | -1.6% | +17.8% | -6.4% | 26.0 | 500.07 | 532.04 | 483.71 | -3.3% | 19 | 9501.0 | 311.0 |  |
| AMZN | 13 | +0.32 | True | 274.21 | +8.7% | +17.8% | +35.5% | -3.5% | 25.1 | 259.69 | 274.76 | 245.29 | -5.5% | 38 | 9868.0 | 547.0 |  |
| GE | 14 | -0.00 | True | 360.12 | +1.3% | -2.1% | +35.5% | -5.4% | 38.5 | 338.71 | 360.84 | 319.75 | -5.6% | 29 | 9823.0 | 550.0 |  |
| AVGO | 15 | -0.07 | True | 398.38 | -13.3% | +9.5% | +63.6% | -16.8% | 12.9 | 350.39 | 400.59 | 315.32 | -10.0% | 28 | 9811.0 | 982.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 118 trading days of history, needs 252); SPCX (only 136 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.2 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.2 | 5.6 | 6.3 | 4.5 | 0.2 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.2 | 6.7 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.9 | 3.7 | 2.1 | 4.3 | 4.5 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.4 | 0.6 | 3.8 | 4.7 | 4.5 | 0.7 |
| ETN | 4.5 | 4.1 | 2.1 | 2.1 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.1 | 0.0 | 4.5 | 5.9 | 4.5 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.6 | 2.1 | 4.2 | 4.5 | 6.6 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 3.0 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.2 |
| CEG | 4.5 | 3.7 | 2.3 | 1.4 | 4.2 | 5.3 | 4.5 | 1.6 |
| VST | 4.5 | 3.5 | 2.0 | 0.0 | 5.0 | 5.8 | 4.5 | 0.0 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.3 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.9 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.4 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.4 | 8.1 | 1.2 | 3.9 | 4.5 | 9.5 |
| XOM | 4.5 | 6.4 | 14.2 | 17.7 | -0.5 | -0.9 | 4.5 | 20.7 |
| UNH | 4.5 | 5.0 | 5.6 | 3.6 | 0.5 | 1.4 | 4.5 | 4.2 |
| COST | 4.5 | 8.3 | 16.2 | 17.7 | -0.7 | -1.1 | 4.5 | 20.8 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.3 | 4.9 | 1.8 | 4.1 | 4.5 | 5.8 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.7% | 1.71 | 12.81 | 12.4% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.82 | 7.5% | TSM |
| Risk parity | 12.6% | 2.69 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.81 | 7.09 | 20.8% | COST |

Concentration warnings:

- ALAB and MRVL have correlation 0.71: they tend to fall together
- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-24):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +55.5% | +30.1% | 1.62 | -24.5% |
| Inverse volatility | +38.1% | +21.5% | 1.61 | -16.3% |
| Risk parity | +29.4% | +16.5% | 1.64 | -11.4% |
| Minimum variance | +12.1% | +10.2% | 1.16 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,174 stock-days (18 watchlist stocks, 2021-12-28 to 2026-12-24), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 847 | -5.3% | +0.32% | 50% |
| down 1-3% | 2953 | -1.7% | +0.06% | 52% |
| within 1% | 10970 | +0.0% | +0.02% | 51% |
| up 1-3% | 3420 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-23 to 2026-12-23 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +38.8% a year (worst drawdown -38.3%) against +30.9% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.18 (95% block-bootstrap CI [-0.03, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +30.9% | 35.6% | 0.94 | -46.4% |
| Board on the pre-market price | +38.8% | 35.1% | 1.11 | -38.3% |
| Equal-weight watchlist | +43.7% | 35.8% | 1.19 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
