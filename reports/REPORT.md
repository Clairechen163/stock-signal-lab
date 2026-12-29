# stocklab report
Generated 2026-12-29 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-28 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 274.04 | -0.1% | +12.1% | 1/18 | 1/15 | 260.68 | 274.76 | 246.88 | buy rank 1/18; +9% vs 200-day average; distribution days |
| AMD | BUY | 484.13 | +0.6% | +19.2% | 2/18 | 1/15 | 483.88 | 513.87 | 418.98 | buy rank 2/18; +5% vs 200-day average; 20%+ off high |
| IBM | BUY | 281.79 | -1.0% | +15.7% | 3/18 | 1/15 | 272.07 | 286.76 | 255.47 | buy rank 3/18; +16% vs 200-day average; distribution days |
| TSLA | BUY | 385.83 | -2.0% | +1.5% | 6/18 | 1/15 | 384.79 | 425.61 | 352.46 | buy rank 6/18; +2% vs 200-day average; distribution days |
| SPCX | WATCH* | 154.47 | -0.4% | +21.2% | 5/18 | 2/10 | 144.39 | 155.46 | 130.76 | +9% vs 50-day average; distribution days, 20%+ off high (provisional: 137 days of history) |
| CEG | WATCH | 275.06 | -2.0% | +16.9% | 8/18 | 4/15 | 257.72 | 282.22 | 237.42 | +1% vs 200-day average; death cross, distribution days, 20%+ off high |
| VST | WATCH | 147.99 | -0.5% | +22.2% | 10/18 | 3/15 | 135.51 | 149.04 | 124.19 | +1% vs 200-day average; death cross, distribution days |
| BE | AVOID | 214.14 | +0.8% | +40.1% | 11/18 | 5/15 |  |  |  | -6% vs 200-day average; below 200-day, death cross, 20%+ off high |
| SKHY | AVOID* | 121.48 | -2.4% | +9.3% | 16/18 | 3/10 |  |  |  | -8% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 119 days of history) |
| DELL | REDUCE | 357.63 | -3.3% | +20.4% | 4/18 | 7/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSM | REDUCE | 348.03 | -0.0% | +2.0% | 7/18 | 7/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 336.07 | +0.2% | +5.7% | 9/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 285.76 | -1.2% | +5.5% | 12/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 816.09 | +0.3% | +14.1% | 13/18 | 6/15 |  |  |  | -14% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 161.91 | +0.8% | +23.7% | 14/18 | 7/15 |  |  |  | -18% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | REDUCE | 141.85 | +0.0% | -4.8% | 15/18 | 7/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike |
| FSLR | REDUCE | 149.97 | +0.1% | +1.4% | 17/18 | 7/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 208.85 | +0.9% | +9.7% | 18/18 | 7/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-24 to 2026-12-28): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +42.4% | 34.2% | 1.21 | -35.6% | 98% | 6.6 |
| Equal-weight watchlist | +42.4% | 35.2% | 1.18 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +12.4% | 17.4% | 0.76 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.03, 95% block-bootstrap CI [-0.44, +0.41].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 218 | 51 | +1.0% | 53% | 0.39 |
| HOLD | 114 | 40 | +0.2% | 40% | 0.91 |
| WATCH | 188 | 52 | +0.7% | 50% | 0.50 |
| AVOID | 47 | 28 | -1.1% | 43% | 0.59 |
| REDUCE | 193 | 49 | -1.4% | 45% | 0.31 |
| SELL | 84 | 34 | +1.9% | 56% | 0.34 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 208.85 on 2026-12-28)
  RSI 49 | -56.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                267.72  (price is below, -22.0%)
    50-day SMA                 223.51  (price is below, -6.6%)
    Chandelier stop            186.83  (price is above, +11.8%)
```

```
AMD  HOLD  (score 1/15, close 484.13 on 2026-12-28)
  RSI 52 | -25.5% from 52-week high
  Triggered:
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 483.88  (price is above, +0.1%)
    200-day SMA                459.51  (price is above, +5.4%)
    Chandelier stop            418.29  (price is above, +15.7%)
```

```
NVDA  REDUCE  (score 7/15, close 141.85 on 2026-12-28)
  RSI 47 | -40.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                197.36  (price is below, -28.1%)
    50-day SMA                 165.52  (price is below, -14.3%)
    Chandelier stop            134.83  (price is above, +5.2%)
```

```
MRVL  REDUCE  (score 7/15, close 161.91 on 2026-12-28)
  RSI 50 | -48.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                197.15  (price is below, -17.9%)
    50-day SMA                 170.19  (price is below, -4.9%)
    Chandelier stop            143.12  (price is above, +13.1%)
```

```
GOOG  REDUCE  (score 7/15, close 285.76 on 2026-12-28)
  RSI 53 | -28.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                330.81  (price is below, -13.6%)
    50-day SMA                 288.23  (price is below, -0.9%)
    Chandelier stop            272.15  (price is above, +5.0%)
```

```
FSLR  REDUCE  (score 7/15, close 149.97 on 2026-12-28)
  RSI 47 | -52.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                203.15  (price is below, -26.2%)
    50-day SMA                 161.37  (price is below, -7.1%)
    Chandelier stop            136.29  (price is above, +10.0%)
```

```
SKHY  WATCH  (score 3/10, close 121.48 on 2026-12-28)
  RSI 45 | -38.8% from high since listing
  Only 119 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 131.90  (price is below, -7.9%)
    Chandelier stop            117.11  (price is above, +3.7%)
```

```
ETN  REDUCE  (score 7/15, close 336.07 on 2026-12-28)
  RSI 50 | -26.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.62  (price is below, -14.0%)
    50-day SMA                 347.06  (price is below, -3.2%)
    Chandelier stop            326.76  (price is above, +2.8%)
```

```
TSLA  HOLD  (score 1/15, close 385.83 on 2026-12-28)
  RSI 52 | -18.8% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 383.44  (price is above, +0.6%)
    Chandelier stop            382.01  (price is above, +1.0%)
    200-day SMA                378.87  (price is above, +1.8%)
```

```
SPCX  WATCH  (score 2/10, close 154.47 on 2026-12-28)
  RSI 61 | -26.9% from high since listing
  Only 137 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.70  (price is above, +9.0%)
    Chandelier stop            139.45  (price is above, +10.8%)
```

```
AMZN  HOLD  (score 1/15, close 274.04 on 2026-12-28)
  RSI 63 | -3.5% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 258.08  (price is above, +6.2%)
    Chandelier stop            254.89  (price is above, +7.5%)
    200-day SMA                251.21  (price is above, +9.1%)
```

```
IBM  HOLD  (score 1/15, close 281.79 on 2026-12-28)
  RSI 63 | -13.2% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    Chandelier stop            265.44  (price is above, +6.2%)
    50-day SMA                 254.86  (price is above, +10.6%)
    200-day SMA                243.66  (price is above, +15.6%)
```

```
GEV  REDUCE  (score 6/15, close 816.09 on 2026-12-28)
  RSI 55 | -30.5% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.48  (price is below, -13.5%)
    50-day SMA                 801.03  (price is above, +1.9%)
    Chandelier stop            759.82  (price is above, +7.4%)
```

```
CEG  WATCH  (score 4/15, close 275.06 on 2026-12-28)
  RSI 58 | -24.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                271.65  (price is above, +1.3%)
    50-day SMA                 257.72  (price is above, +6.7%)
    Chandelier stop            253.07  (price is above, +8.7%)
```

```
VST  WATCH  (score 3/15, close 147.99 on 2026-12-28)
  RSI 64 | -17.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    200-day SMA                146.95  (price is above, +0.7%)
    Chandelier stop            134.74  (price is above, +9.8%)
    50-day SMA                 134.26  (price is above, +10.2%)
```

```
DELL  REDUCE  (score 7/15, close 357.63 on 2026-12-28)
  RSI 52 | -39.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                372.20  (price is below, -3.9%)
    50-day SMA                 367.05  (price is below, -2.6%)
    Chandelier stop            313.44  (price is above, +14.1%)
```

```
TSM  REDUCE  (score 7/15, close 348.03 on 2026-12-28)
  RSI 47 | -28.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                399.82  (price is below, -13.0%)
    50-day SMA                 373.61  (price is below, -6.8%)
    Chandelier stop            336.29  (price is above, +3.5%)
```

```
BE  WATCH  (score 5/15, close 214.14 on 2026-12-28)
  RSI 56 | -38.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                228.79  (price is below, -6.4%)
    50-day SMA                 197.16  (price is above, +8.6%)
    Chandelier stop            187.07  (price is above, +14.5%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1089 | +0.36% | +0.73% | -0.38% | 0.022 | 0.363 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1077 | +2.84% | +3.01% | -0.16% | 0.358 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1022 | +8.65% | +9.74% | -1.09% | 0.091 | 0.750 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 538 | +0.59% | +0.67% | -0.08% | 0.375 | 1.000 | 35% | 36% | weak (not significant) |
| below_sma200 | 21d | 529 | +2.87% | +2.72% | +0.14% | 0.603 | 1.000 | 35% | 36% | no edge |
| below_sma200 | 63d | 488 | +10.21% | +8.74% | +1.48% | 0.907 | 1.000 | 35% | 36% | no edge |
| death_cross | 5d | 163 | +0.82% | +0.75% | +0.07% | 0.555 | 1.000 | 30% | 36% | no edge |
| death_cross | 21d | 154 | +6.05% | +2.87% | +3.18% | 0.998 | 1.000 | 30% | 36% | no edge |
| death_cross | 63d | 141 | +17.24% | +9.18% | +8.05% | 0.999 | 1.000 | 30% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.82% | -0.40% | 0.068 | 0.750 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 504 | +3.09% | +3.34% | -0.25% | 0.327 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 492 | +10.66% | +11.07% | -0.41% | 0.363 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.80% | +1.03% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.28% | +0.36% | 0.770 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 627 | +10.15% | +10.90% | -0.75% | 0.236 | 1.000 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1639 | +0.95% | +0.76% | +0.19% | 0.897 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1615 | +3.66% | +3.13% | +0.53% | 0.956 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1533 | +10.88% | +10.30% | +0.58% | 0.817 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1050 | +0.87% | +0.77% | +0.10% | 0.684 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1043 | +2.24% | +3.14% | -0.90% | 0.013 | 0.363 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 997 | +9.52% | +10.40% | -0.88% | 0.150 | 0.993 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 765 | +1.38% | +0.74% | +0.64% | 0.995 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 758 | +3.68% | +2.99% | +0.69% | 0.912 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 681 | +12.34% | +9.64% | +2.70% | 0.997 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 411 | +1.69% | +0.89% | +0.80% | 0.985 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 21d | 405 | +4.13% | +3.69% | +0.44% | 0.724 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 63d | 382 | +14.22% | +12.36% | +1.86% | 0.863 | 1.000 | 48% | 36% | no edge |
| volatility_spike | 5d | 361 | +1.08% | +0.81% | +0.27% | 0.796 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 356 | +2.91% | +3.33% | -0.41% | 0.299 | 1.000 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.90% | -0.15% | 0.476 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1368 | +0.98% | +0.76% | +0.22% | 0.899 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1346 | +3.80% | +3.14% | +0.66% | 0.967 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1278 | +11.75% | +10.31% | +1.44% | 0.971 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 119 trading days of history, needs 452); SPCX (only 137 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +45.3% | +20.9% | -63.2% | +99.2% | 0.69 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.3% | -74.0% | +89.2% | -0.25 | 3 | 75% | -0.93 | [-1.78, -0.26] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.6% | -66.4% | +68.1% | 0.29 | 11 | 49% | -0.40 | [-1.52, +0.61] | 0.45 |
| MACD > signal | +34.0% | +16.0% | -70.4% | +69.4% | 0.56 | 23 | 52% | -0.13 | [-1.27, +1.00] | 0.79 |
| RSI 30/70 | +7.1% | +3.5% | -50.3% | +47.9% | 0.31 | 1 | 22% | -0.38 | [-1.80, +1.05] | 0.61 |
| Trailing stop 20% | -23.5% | -12.7% | -69.1% | +70.0% | 0.16 | 10 | 53% | -0.53 | [-1.67, +0.43] | 0.33 |
| Volume breakout | +91.8% | +39.1% | -55.7% | +61.2% | 0.84 | 4 | 39% | +0.16 | [-1.00, +1.21] | 0.79 |

### AMD (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +765.0% | +67.4% | -63.0% | +59.6% | 1.16 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +353.9% | +43.5% | -39.1% | +51.4% | 0.96 | 1 | 68% | -0.20 | [-0.69, +0.23] | 0.41 |
| Close > 50-day SMA | +136.4% | +22.8% | -53.5% | +44.1% | 0.68 | 38 | 54% | -0.48 | [-1.10, +0.05] | 0.09 |
| MACD > signal | +284.0% | +37.9% | -42.4% | +42.3% | 0.97 | 41 | 51% | -0.19 | [-0.79, +0.34] | 0.51 |
| RSI 30/70 | +70.5% | +13.6% | -54.7% | +35.1% | 0.54 | 3 | 35% | -0.62 | [-1.59, +0.23] | 0.17 |
| Trailing stop 20% | +229.6% | +33.0% | -58.9% | +51.2% | 0.81 | 11 | 73% | -0.35 | [-0.84, +0.10] | 0.15 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.36 | [-1.05, +0.31] | 0.29 |

### NVDA (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1169.4% | +83.5% | -50.1% | +52.0% | 1.42 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.28 | [-0.81, +0.14] | 0.22 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.31 | [-0.97, +0.40] | 0.36 |
| MACD > signal | +134.4% | +22.6% | -54.6% | +34.3% | 0.76 | 41 | 51% | -0.66 | [-1.41, +0.05] | 0.07 |
| RSI 30/70 | +5.0% | +1.2% | -36.3% | +23.7% | 0.16 | 1 | 6% | -1.26 | [-2.19, -0.34] | 0.01 |
| Trailing stop 20% | +943.6% | +75.1% | -36.6% | +44.4% | 1.48 | 7 | 89% | +0.06 | [-0.39, +0.53] | 0.79 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.26 | [-1.22, +0.54] | 0.57 |

### MRVL (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +343.3% | +42.7% | -61.3% | +68.5% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.42 | [-0.86, -0.02] | 0.06 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.37 | [-1.01, +0.16] | 0.22 |
| MACD > signal | +189.7% | +28.9% | -62.5% | +50.7% | 0.75 | 42 | 52% | -0.11 | [-0.85, +0.62] | 0.79 |
| RSI 30/70 | +68.6% | +13.3% | -32.1% | +33.4% | 0.54 | 2 | 22% | -0.32 | [-1.18, +0.59] | 0.46 |
| Trailing stop 20% | +148.9% | +24.3% | -53.3% | +57.3% | 0.66 | 14 | 76% | -0.20 | [-0.71, +0.27] | 0.44 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.33 | [-1.18, +0.45] | 0.44 |

### GOOG (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +196.9% | +29.7% | -35.0% | +32.0% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.01 | [-0.48, +0.51] | 0.98 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.23 | [-0.89, +0.43] | 0.52 |
| MACD > signal | +27.8% | +6.0% | -26.3% | +22.3% | 0.37 | 44 | 51% | -0.60 | [-1.28, +0.07] | 0.09 |
| RSI 30/70 | +51.3% | +10.4% | -19.5% | +17.7% | 0.65 | 4 | 25% | -0.33 | [-1.25, +0.60] | 0.48 |
| Trailing stop 20% | +68.9% | +13.3% | -40.4% | +29.3% | 0.57 | 6 | 89% | -0.40 | [-0.85, +0.00] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.01 | [-0.84, +0.78] | 0.98 |

### FSLR (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +21.5% | +4.8% | -60.0% | +55.4% | 0.36 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +14.0% | +3.2% | -51.1% | +41.1% | 0.28 | 4 | 56% | -0.08 | [-0.69, +0.53] | 0.78 |
| Close > 50-day SMA | +34.7% | +7.4% | -46.8% | +39.8% | 0.37 | 29 | 47% | +0.02 | [-0.59, +0.59] | 0.94 |
| MACD > signal | -60.4% | -19.8% | -74.1% | +41.0% | -0.34 | 48 | 51% | -0.69 | [-1.34, -0.09] | 0.03 |
| RSI 30/70 | +28.3% | +6.1% | -42.8% | +31.4% | 0.34 | 2 | 30% | -0.02 | [-0.96, +0.73] | 0.97 |
| Trailing stop 20% | +2.1% | +0.5% | -57.9% | +44.9% | 0.23 | 12 | 66% | -0.12 | [-0.69, +0.37] | 0.61 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.35 | [-1.25, +0.48] | 0.42 |

### ETN (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +165.5% | +26.3% | -34.5% | +34.7% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.39 | [-0.83, -0.03] | 0.06 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.35 | [-0.98, +0.30] | 0.29 |
| MACD > signal | +32.2% | +6.9% | -31.4% | +22.7% | 0.41 | 49 | 51% | -0.44 | [-1.15, +0.27] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.49 | [-1.48, +0.65] | 0.33 |
| Trailing stop 20% | +192.4% | +29.2% | -23.6% | +30.5% | 1.00 | 2 | 92% | +0.15 | [-0.09, +0.48] | 0.28 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.50 | [-1.39, +0.37] | 0.24 |

### TSLA (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +88.1% | +16.3% | -53.8% | +58.4% | 0.55 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -30.9% | -8.4% | -62.9% | +40.6% | -0.02 | 4 | 48% | -0.57 | [-1.44, +0.22] | 0.16 |
| Close > 50-day SMA | +36.9% | +7.8% | -41.1% | +38.9% | 0.39 | 43 | 53% | -0.16 | [-0.95, +0.62] | 0.68 |
| MACD > signal | +337.0% | +42.2% | -40.5% | +41.1% | 1.06 | 42 | 51% | +0.51 | [-0.17, +1.28] | 0.16 |
| RSI 30/70 | +63.0% | +12.4% | -52.7% | +41.3% | 0.49 | 4 | 45% | -0.06 | [-0.75, +0.61] | 0.88 |
| Trailing stop 20% | +46.7% | +9.6% | -47.9% | +46.3% | 0.43 | 11 | 73% | -0.12 | [-0.72, +0.51] | 0.70 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.11 | [-1.04, +0.88] | 0.81 |

### AMZN (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +156.2% | +25.2% | -32.2% | +33.9% | 0.83 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +40.9% | +8.5% | -41.4% | +28.4% | 0.43 | 2 | 76% | -0.40 | [-0.99, +0.19] | 0.17 |
| Close > 50-day SMA | +22.1% | +4.9% | -47.1% | +23.4% | 0.32 | 37 | 64% | -0.51 | [-1.23, +0.20] | 0.14 |
| MACD > signal | +1.7% | +0.4% | -27.4% | +23.0% | 0.13 | 51 | 51% | -0.70 | [-1.47, +0.06] | 0.08 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.01 | [-0.76, +0.72] | 0.98 |
| Trailing stop 20% | +106.4% | +18.9% | -29.6% | +30.2% | 0.72 | 3 | 88% | -0.11 | [-0.47, +0.23] | 0.49 |
| Volume breakout | +3.7% | +0.9% | -38.8% | +19.2% | 0.14 | 12 | 46% | -0.69 | [-1.59, +0.13] | 0.12 |

### IBM (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +172.2% | +27.0% | -37.5% | +32.0% | 0.91 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +73.6% | +14.1% | -28.7% | +22.8% | 0.69 | 2 | 72% | -0.22 | [-0.92, +0.43] | 0.52 |
| Close > 50-day SMA | +66.1% | +12.9% | -43.2% | +26.0% | 0.60 | 28 | 62% | -0.31 | [-0.77, +0.26] | 0.24 |
| MACD > signal | +152.0% | +24.7% | -43.1% | +24.6% | 1.02 | 29 | 52% | +0.11 | [-0.44, +0.87] | 0.74 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.43 | [-0.61, +1.36] | 0.39 |
| Trailing stop 20% | +106.6% | +18.9% | -45.9% | +30.8% | 0.72 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.09 |
| Volume breakout | +61.0% | +12.1% | -31.5% | +17.7% | 0.73 | 11 | 42% | -0.18 | [-1.17, +0.78] | 0.68 |

### GEV (2025-01-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +114.3% | +47.7% | -41.7% | +56.7% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +54.2% | -38.3% | +53.1% | 1.08 | 1 | 91% | +0.11 | [-0.22, +0.50] | 0.51 |
| Close > 50-day SMA | +77.7% | +34.2% | -34.6% | +42.5% | 0.91 | 16 | 60% | -0.07 | [-0.69, +0.58] | 0.82 |
| MACD > signal | +38.7% | +18.2% | -39.5% | +41.7% | 0.61 | 18 | 48% | -0.36 | [-1.26, +0.53] | 0.39 |
| RSI 30/70 | +27.1% | +13.1% | -41.7% | +37.4% | 0.52 | 1 | 36% | -0.46 | [-1.63, +0.61] | 0.41 |
| Trailing stop 20% | +43.0% | +20.1% | -47.5% | +48.5% | 0.62 | 5 | 83% | -0.35 | [-0.94, +0.20] | 0.23 |
| Volume breakout | +24.5% | +11.9% | -24.6% | +32.4% | 0.51 | 3 | 33% | -0.46 | [-1.74, +0.68] | 0.44 |

### CEG (2022-11-02 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +200.7% | +30.5% | -50.7% | +49.4% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.8% | -50.7% | +42.9% | 0.59 | 3 | 70% | -0.19 | [-0.65, +0.24] | 0.41 |
| Close > 50-day SMA | +129.2% | +22.2% | -43.6% | +36.9% | 0.73 | 49 | 56% | -0.06 | [-0.55, +0.51] | 0.84 |
| MACD > signal | +18.3% | +4.1% | -48.1% | +36.8% | 0.29 | 43 | 49% | -0.49 | [-1.12, +0.16] | 0.15 |
| RSI 30/70 | +103.8% | +18.8% | -31.6% | +33.1% | 0.68 | 3 | 39% | -0.10 | [-0.78, +0.65] | 0.79 |
| Trailing stop 20% | +95.4% | +17.6% | -58.4% | +44.1% | 0.59 | 9 | 84% | -0.20 | [-0.63, +0.21] | 0.35 |
| Volume breakout | +82.2% | +15.6% | -31.4% | +30.2% | 0.63 | 9 | 38% | -0.15 | [-0.85, +0.55] | 0.66 |

### VST (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +631.4% | +60.8% | -48.8% | +52.4% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +502.1% | +53.5% | -48.8% | +43.6% | 1.21 | 3 | 65% | +0.03 | [-0.33, +0.45] | 0.87 |
| Close > 50-day SMA | +53.3% | +10.7% | -67.4% | +37.9% | 0.46 | 44 | 63% | -0.71 | [-1.34, -0.06] | 0.03 |
| MACD > signal | +91.8% | +16.8% | -49.9% | +37.6% | 0.61 | 47 | 52% | -0.57 | [-1.17, +0.16] | 0.08 |
| RSI 30/70 | +182.0% | +28.1% | -27.3% | +25.1% | 1.11 | 2 | 13% | -0.06 | [-0.93, +0.77] | 0.89 |
| Trailing stop 20% | +261.6% | +35.9% | -56.3% | +44.2% | 0.92 | 9 | 85% | -0.25 | [-0.72, +0.17] | 0.30 |
| Volume breakout | +277.7% | +37.4% | -31.2% | +31.4% | 1.17 | 9 | 43% | +0.00 | [-0.75, +0.88] | 1.00 |

### DELL (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1033.3% | +78.6% | -59.6% | +60.3% | 1.26 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +442.0% | +49.7% | -52.7% | +53.7% | 1.01 | 3 | 71% | -0.25 | [-0.69, +0.17] | 0.26 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.25, +0.80] | 0.31 |
| MACD > signal | +197.6% | +29.8% | -57.7% | +44.2% | 0.80 | 45 | 53% | -0.46 | [-1.14, +0.25] | 0.19 |
| RSI 30/70 | +154.9% | +25.0% | -25.6% | +29.5% | 0.90 | 4 | 19% | -0.36 | [-1.26, +0.57] | 0.46 |
| Trailing stop 20% | +1085.7% | +80.5% | -55.9% | +51.0% | 1.40 | 7 | 79% | +0.15 | [-0.26, +0.59] | 0.52 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.19 | [-0.86, +0.46] | 0.56 |

### TSM (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +479.8% | +52.2% | -36.8% | +40.4% | 1.24 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.53 | [-1.01, -0.14] | 0.01 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.28 | [-0.83, +0.26] | 0.31 |
| MACD > signal | +124.3% | +21.3% | -32.1% | +28.6% | 0.82 | 45 | 50% | -0.42 | [-1.08, +0.22] | 0.18 |
| RSI 30/70 | +52.7% | +10.6% | -23.0% | +19.4% | 0.62 | 3 | 13% | -0.62 | [-1.50, +0.23] | 0.17 |
| Trailing stop 20% | +368.0% | +44.6% | -30.6% | +36.6% | 1.19 | 5 | 90% | -0.05 | [-0.43, +0.32] | 0.77 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.59 | [-1.39, +0.12] | 0.11 |

### BE (2022-10-13 to 2026-12-28)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1204.3% | +84.7% | -66.5% | +91.7% | 1.11 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +541.0% | +55.9% | -67.6% | +76.3% | 0.96 | 5 | 61% | -0.15 | [-0.77, +0.38] | 0.60 |
| Close > 50-day SMA | +375.5% | +45.1% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.25 | [-0.81, +0.27] | 0.35 |
| MACD > signal | +123.0% | +21.1% | -60.0% | +66.3% | 0.60 | 43 | 52% | -0.51 | [-1.22, +0.10] | 0.14 |
| RSI 30/70 | +150.4% | +24.5% | -61.8% | +47.0% | 0.70 | 4 | 47% | -0.41 | [-1.33, +0.39] | 0.34 |
| Trailing stop 20% | +216.6% | +31.7% | -60.6% | +74.9% | 0.72 | 19 | 62% | -0.39 | [-0.90, +0.11] | 0.14 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.37 | [-1.13, +0.33] | 0.33 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 119 trading days of history, needs 452); SPCX (only 137 trading days of history, needs 452).

### ALAB

Walk-forward test on 244 unseen days (2026-01-07 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.526 | 0.463 | 0.25 | 0.753 | 0.753 |
| Logistic regression | 0.496 | 0.52 | 0.798 | 0.499 | 0.257 | 0.301 | 0.753 |
| Gradient boosting | 0.5 | 0.52 | 0.76 | 0.49 | 0.274 | 0.666 | 0.753 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 669.4 | 0.0 |  |  |
| Ridge regression | 680.0 | -0.0321 | 0.48 | 0.844 |
| Gradient boosting | 698.0 | -0.0874 | 0.467 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.8%
  P(up) | Gradient boosting        85.3%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +1.47%
  80% range low                    -6.60%
  80% range high                   +10.24%
  daily volatility                 +6.47%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.760, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.529 | 0.711 | 0.484 | 0.25 | 1.184 | 1.098 |
| Logistic regression | 0.482 | 0.529 | 0.988 | 0.474 | 0.259 | 0.518 | 1.098 |
| Gradient boosting | 0.507 | 0.529 | 0.857 | 0.492 | 0.269 | 0.841 | 1.098 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.5 | 0.0 |  |  |
| Ridge regression | 428.7 | -0.0199 | 0.476 | 0.821 |
| Gradient boosting | 434.4 | -0.0471 | 0.487 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      60.4%
  P(up) | Gradient boosting        68.3%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +1.33%
  80% range low                    -5.32%
  80% range high                   +8.44%
  daily volatility                 +5.29%
```

Best out-of-sample AUC **0.492**; smallest p-value against a naive baseline 0.821, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.503 | 0.251 | 0.292 | 0.292 |
| Logistic regression | 0.504 | 0.513 | 0.681 | 0.504 | 0.259 | 0.326 | 0.292 |
| Gradient boosting | 0.507 | 0.513 | 0.617 | 0.49 | 0.271 | 0.306 | 0.292 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.4 | 0.0 |  |  |
| Ridge regression | 319.7 | -0.0209 | 0.493 | 0.737 |
| Gradient boosting | 322.6 | -0.0395 | 0.522 | 0.796 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.7%
  P(up) | Gradient boosting        59.0%
  P(up) | historical base rate     53.7%
  expected return (ridge)          -0.41%
  80% range low                    -5.71%
  80% range high                   +5.18%
  daily volatility                 +4.26%
```

Best out-of-sample AUC **0.504**; smallest p-value against a naive baseline 0.617, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.466 | 0.249 | 0.792 | 0.792 |
| Logistic regression | 0.542 | 0.535 | 0.383 | 0.548 | 0.253 | 0.946 | 0.792 |
| Gradient boosting | 0.54 | 0.535 | 0.416 | 0.558 | 0.256 | 0.84 | 0.792 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.3 | 0.0 |  |  |
| Ridge regression | 500.6 | -0.0131 | 0.562 | 0.759 |
| Gradient boosting | 510.8 | -0.0549 | 0.487 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.5%
  P(up) | Gradient boosting        38.8%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +1.75%
  80% range low                    -4.15%
  80% range high                   +8.01%
  daily volatility                 +4.66%
```

Best out-of-sample AUC **0.558**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.503 | 0.251 | 0.924 | 0.924 |
| Logistic regression | 0.545 | 0.509 | 0.048 | 0.537 | 0.253 | 0.418 | 0.924 |
| Gradient boosting | 0.524 | 0.509 | 0.261 | 0.542 | 0.26 | 0.414 | 0.924 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.4 | 0.0 |  |  |
| Ridge regression | 210.0 | -0.0247 | 0.498 | 0.969 |
| Gradient boosting | 213.5 | -0.0597 | 0.505 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.4%
  P(up) | Gradient boosting        29.7%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -0.07%
  80% range low                    -3.16%
  80% range high                   +3.11%
  daily volatility                 +2.45%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.048, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.471 | 0.25 |  | 0.034 |
| Logistic regression | 0.525 | 0.515 | 0.32 | 0.546 | 0.249 | 0.062 | 0.034 |
| Gradient boosting | 0.505 | 0.515 | 0.681 | 0.517 | 0.263 | 0.232 | 0.034 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 360.9 | 0.0 |  |  |
| Ridge regression | 361.4 | -0.0024 | 0.511 | 0.574 |
| Gradient boosting | 370.4 | -0.053 | 0.505 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.0%
  P(up) | Gradient boosting        50.6%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.15%
  80% range low                    -3.27%
  80% range high                   +3.08%
  daily volatility                 +2.48%
```

Best out-of-sample AUC **0.546**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.455 | 0.251 | 0.217 | 0.217 |
| Logistic regression | 0.515 | 0.52 | 0.618 | 0.525 | 0.256 | 0.262 | 0.217 |
| Gradient boosting | 0.529 | 0.52 | 0.351 | 0.542 | 0.259 | 0.266 | 0.217 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.3 | 0.0 |  |  |
| Ridge regression | 257.6 | -0.0105 | 0.516 | 0.703 |
| Gradient boosting | 264.5 | -0.0652 | 0.496 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.7%
  P(up) | Gradient boosting        51.4%
  P(up) | historical base rate     54.3%
  expected return (ridge)          +0.29%
  80% range low                    -3.36%
  80% range high                   +4.08%
  daily volatility                 +2.90%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.461 | 0.25 | 0.722 | 0.722 |
| Logistic regression | 0.511 | 0.5 | 0.32 | 0.5 | 0.254 | 0.906 | 0.722 |
| Gradient boosting | 0.538 | 0.5 | 0.04 | 0.535 | 0.261 | 0.979 | 0.722 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.9 | 0.0 |  |  |
| Ridge regression | 377.6 | -0.0311 | 0.502 | 0.983 |
| Gradient boosting | 381.1 | -0.0504 | 0.549 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        36.0%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +0.12%
  80% range low                    -4.29%
  80% range high                   +4.73%
  daily volatility                 +3.51%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.040, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.455 | 0.25 | 0.679 | 0.679 |
| Logistic regression | 0.525 | 0.518 | 0.383 | 0.543 | 0.251 | 0.712 | 0.679 |
| Gradient boosting | 0.536 | 0.518 | 0.209 | 0.529 | 0.263 | 0.549 | 0.679 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.4 | -0.0236 | 0.544 | 0.917 |
| Gradient boosting | 225.8 | -0.1037 | 0.518 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.9%
  P(up) | Gradient boosting        46.5%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.12%
  80% range low                    -1.99%
  80% range high                   +2.27%
  daily volatility                 +1.66%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.476 | 0.25 | 0.489 | 0.49 |
| Logistic regression | 0.547 | 0.535 | 0.289 | 0.506 | 0.253 | 0.833 | 0.49 |
| Gradient boosting | 0.522 | 0.535 | 0.739 | 0.526 | 0.261 | 0.501 | 0.49 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.6 | 0.0 |  |  |
| Ridge regression | 261.7 | -0.0158 | 0.545 | 0.882 |
| Gradient boosting | 262.6 | -0.0227 | 0.515 | 0.869 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.9%
  P(up) | Gradient boosting        52.3%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.36%
  80% range low                    -3.69%
  80% range high                   +3.10%
  daily volatility                 +2.66%
```

Best out-of-sample AUC **0.526**; smallest p-value against a naive baseline 0.289, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 239 unseen days (2026-01-14 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.54 | 0.54 | 0.527 | 0.457 | 0.249 | 0.73 | 0.731 |
| Logistic regression | 0.502 | 0.54 | 0.891 | 0.507 | 0.258 | 0.386 | 0.731 |
| Gradient boosting | 0.531 | 0.54 | 0.628 | 0.529 | 0.268 | 1.084 | 0.731 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 347.7 | 0.0 |  |  |
| Ridge regression | 357.6 | -0.0577 | 0.536 | 0.907 |
| Gradient boosting | 364.1 | -0.0961 | 0.519 | 0.96 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.4%
  P(up) | Gradient boosting        37.7%
  P(up) | historical base rate     54.6%
  expected return (ridge)          +0.55%
  80% range low                    -4.43%
  80% range high                   +5.79%
  daily volatility                 +3.96%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.628, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 536 unseen days (2024-11-05 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.491 | 0.251 | 0.425 | 0.426 |
| Logistic regression | 0.472 | 0.504 | 0.935 | 0.492 | 0.26 | -0.016 | 0.426 |
| Gradient boosting | 0.479 | 0.504 | 0.878 | 0.473 | 0.274 | -0.02 | 0.426 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.0 | 0.0 |  |  |
| Ridge regression | 358.8 | -0.0451 | 0.474 | 0.986 |
| Gradient boosting | 360.1 | -0.0527 | 0.507 | 0.977 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.0%
  P(up) | Gradient boosting        48.1%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.03%
  80% range low                    -3.87%
  80% range high                   +4.10%
  daily volatility                 +3.11%
```

Best out-of-sample AUC **0.492**; smallest p-value against a naive baseline 0.878, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.484 | 0.251 | 0.384 | 0.384 |
| Logistic regression | 0.495 | 0.507 | 0.739 | 0.494 | 0.258 | 0.908 | 0.384 |
| Gradient boosting | 0.511 | 0.507 | 0.449 | 0.533 | 0.267 | 0.634 | 0.384 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 385.9 | 0.0 |  |  |
| Ridge regression | 388.4 | -0.0131 | 0.5 | 0.721 |
| Gradient boosting | 396.4 | -0.0557 | 0.515 | 0.978 |

Forecast for the next session:

```
  P(up) | Logistic regression      43.6%
  P(up) | Gradient boosting        52.3%
  P(up) | historical base rate     53.1%
  expected return (ridge)          -0.29%
  80% range low                    -3.78%
  80% range high                   +3.32%
  daily volatility                 +2.78%
```

Best out-of-sample AUC **0.533**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.453 | 0.25 | 1.043 | 1.043 |
| Logistic regression | 0.493 | 0.515 | 0.857 | 0.505 | 0.256 | 0.04 | 1.043 |
| Gradient boosting | 0.511 | 0.515 | 0.585 | 0.506 | 0.268 | 0.232 | 1.043 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.4 | 0.0 |  |  |
| Ridge regression | 438.2 | -0.0316 | 0.478 | 0.989 |
| Gradient boosting | 447.2 | -0.0748 | 0.522 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        32.1%
  P(up) | historical base rate     52.2%
  expected return (ridge)          -0.22%
  80% range low                    -6.43%
  80% range high                   +6.41%
  daily volatility                 +5.01%
```

Best out-of-sample AUC **0.506**; smallest p-value against a naive baseline 0.585, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.472 | 0.25 | 0.892 | 0.892 |
| Logistic regression | 0.529 | 0.522 | 0.383 | 0.527 | 0.252 | 0.787 | 0.892 |
| Gradient boosting | 0.52 | 0.522 | 0.551 | 0.521 | 0.262 | 1.143 | 0.892 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.5 | 0.0 |  |  |
| Ridge regression | 277.6 | -0.0009 | 0.509 | 0.515 |
| Gradient boosting | 285.1 | -0.0558 | 0.493 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.6%
  P(up) | Gradient boosting        45.9%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.69%
  80% range low                    -3.40%
  80% range high                   +4.95%
  daily volatility                 +3.24%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-16 to 2026-12-24).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.478 | 0.516 | 0.967 | 0.459 | 0.251 | 0.128 | 1.784 |
| Logistic regression | 0.473 | 0.516 | 0.982 | 0.458 | 0.268 | 0.985 | 1.784 |
| Gradient boosting | 0.493 | 0.516 | 0.875 | 0.463 | 0.273 | 1.396 | 1.784 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.3 | 0.0 |  |  |
| Ridge regression | 692.1 | -0.0598 | 0.464 | 1.0 |
| Gradient boosting | 688.7 | -0.0492 | 0.48 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.6%
  P(up) | Gradient boosting        62.6%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +0.78%
  80% range low                    -7.66%
  80% range high                   +9.98%
  daily volatility                 +6.82%
```

Best out-of-sample AUC **0.463**; smallest p-value against a naive baseline 0.875, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.92 | True | 94.86 | +41.9% | +16.1% | +17.5% | -4.1% | 26.8 | 94.78 | 97.24 | 91.93 | -3.0% | 105 | 9952.0 | 299.0 |  |
| V | 2 | +0.84 | True | 447.08 | +20.4% | +31.3% | +22.7% | -0.1% | 26.1 | 432.1 | 448.3 | 417.43 | -3.4% | 23 | 9938.0 | 337.0 |  |
| AAPL | 3 | +0.78 | True | 343.76 | +30.3% | +22.2% | +22.0% | -4.1% | 32.5 | 342.68 | 354.76 | 329.61 | -3.8% | 29 | 9938.0 | 379.0 |  |
| XOM | 4 | +0.77 | True | 161.40 | +36.1% | +20.1% | +27.5% | -13.3% | 13.2 | 157.83 | 163.64 | 151.45 | -4.0% | 63 | 9943.0 | 402.0 |  |
| LLY | 5 | +0.75 | True | 1346.24 | +30.1% | +9.7% | +29.7% | -6.7% | 26.5 | 1315.24 | 1431.4 | 1253.25 | -4.7% | 7 | 9207.0 | 434.0 |  |
| PG | 6 | +0.73 | True | 175.35 | +23.4% | +19.8% | +20.1% | -1.0% | 23.6 | 174.25 | 177.43 | 169.28 | -2.8% | 57 | 9932.0 | 283.0 |  |
| COST | 7 | +0.58 | True | 1053.08 | +28.9% | +14.7% | +19.6% | -4.7% | 42.0 | 1038.29 | 1107.25 | 1004.58 | -3.2% | 9 | 9345.0 | 303.0 |  |
| JNJ | 8 | +0.57 | True | 259.13 | +34.6% | +1.2% | +25.9% | -8.9% | 23.0 | 254.08 | 271.5 | 243.97 | -4.0% | 39 | 9909.0 | 394.0 |  |
| AMT | 9 | +0.49 | True | 204.34 | +9.9% | +22.5% | +30.1% | +0.0% | 29.2 | 192.16 | 204.75 | 184.81 | -3.8% | 52 | 9992.0 | 383.0 |  |
| LIN | 10 | +0.46 | True | 510.27 | +24.7% | +0.5% | +17.8% | -6.1% | 26.1 | 509.53 | 529.98 | 493.8 | -3.1% | 19 | 9681.0 | 299.0 |  |
| AMD | 11 | +0.45 | True | 484.13 | +88.8% | -10.3% | +96.4% | -25.5% | 27.4 | 483.88 | 513.87 | 418.98 | -13.4% | 15 | 7258.0 | 974.0 |  |
| MSFT | 12 | +0.45 | True | 463.73 | +1.2% | +26.3% | +32.2% | -16.4% | 19.1 | 455.18 | 488.17 | 429.18 | -5.7% | 21 | 9559.0 | 546.0 |  |
| AMZN | 13 | +0.27 | True | 274.04 | +5.2% | +14.1% | +35.3% | -3.5% | 25.1 | 260.68 | 274.76 | 246.88 | -5.3% | 38 | 9906.0 | 525.0 |  |
| GE | 14 | +0.00 | True | 359.23 | +0.6% | -3.5% | +35.0% | -5.5% | 38.4 | 340.05 | 360.37 | 322.01 | -5.3% | 29 | 9861.0 | 523.0 |  |
| AVGO | 15 | -0.05 | True | 404.12 | -13.6% | +8.9% | +63.6% | -15.6% | 13.1 | 355.01 | 404.93 | 320.86 | -9.6% | 28 | 9940.0 | 956.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 119 trading days of history, needs 252); SPCX (only 137 trading days of history, needs 252).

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
| ETN | 4.5 | 4.1 | 2.1 | 2.0 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.8 | 2.1 | 0.0 | 4.5 | 5.9 | 4.5 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.6 | 2.1 | 4.2 | 4.5 | 6.6 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 2.9 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.2 |
| CEG | 4.5 | 3.7 | 2.3 | 1.4 | 4.2 | 5.3 | 4.5 | 1.7 |
| VST | 4.5 | 3.5 | 2.0 | 0.0 | 5.0 | 5.8 | 4.5 | 0.0 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.3 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.9 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.4 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.4 | 8.2 | 1.2 | 3.9 | 4.5 | 9.6 |
| XOM | 4.5 | 6.4 | 14.1 | 17.6 | -0.5 | -0.9 | 4.5 | 20.6 |
| UNH | 4.5 | 5.0 | 5.6 | 3.5 | 0.5 | 1.4 | 4.5 | 4.2 |
| COST | 4.5 | 8.3 | 16.3 | 17.9 | -0.7 | -1.1 | 4.5 | 21.0 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.2 | 4.8 | 1.8 | 4.1 | 4.5 | 5.7 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.7% | 1.71 | 12.81 | 12.4% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.81 | 7.5% | TSM |
| Risk parity | 12.6% | 2.70 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.81 | 7.07 | 21.0% | COST |

Concentration warnings:

- ALAB and MRVL have correlation 0.71: they tend to fall together
- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-28):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +55.2% | +30.1% | 1.61 | -24.5% |
| Inverse volatility | +37.9% | +21.5% | 1.60 | -16.3% |
| Risk parity | +29.2% | +16.5% | 1.64 | -11.4% |
| Minimum variance | +12.1% | +10.2% | 1.17 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,166 stock-days (18 watchlist stocks, 2021-12-30 to 2026-12-28), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2959 | -1.7% | +0.06% | 52% |
| within 1% | 10956 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-25 to 2026-12-24 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +40.7% a year (worst drawdown -39.1%) against +42.3% (-38.5%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.02 (95% block-bootstrap CI [-0.17, +0.15]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +42.3% | 35.8% | 1.17 | -38.5% |
| Board on the pre-market price | +40.7% | 35.4% | 1.14 | -39.1% |
| Equal-weight watchlist | +42.1% | 35.8% | 1.16 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
