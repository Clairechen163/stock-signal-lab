# stocklab report
Generated 2026-12-23 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-21 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | 504.94 | -1.5% | +3.2% | 1/18 | 1/15 | 491.97 | 513.87 | 421.03 | buy rank 1/18; +11% vs 200-day average; 20%+ off high |
| AMZN | BUY | 269.62 | +2.0% | +4.8% | 2/18 | 1/15 | 256.74 | 270.16 | 240.29 | buy rank 2/18; +8% vs 200-day average; distribution days |
| IBM | BUY | 281.44 | +1.8% | +25.7% | 4/18 | 0/15 | 263.72 | 286.76 | 244.52 | buy rank 4/18; +16% vs 200-day average; no sell warnings |
| TSLA | BUY | 391.54 | -0.5% | +4.6% | 6/18 | 1/15 | 384.03 | 425.61 | 347.58 | buy rank 6/18; +3% vs 200-day average; volatility spike |
| SPCX | WATCH* | 151.77 | -1.4% | +9.6% | 5/18 | 2/10 | 141.81 | 154.31 | 127.16 | +7% vs 50-day average; distribution days, 20%+ off high (provisional: 133 days of history) |
| CEG | WATCH | 280.73 | +2.6% | +11.4% | 8/18 | 4/15 | 258.23 | 281.29 | 234.60 | +3% vs 200-day average; death cross, distribution days, 20%+ off high |
| VST | WATCH | 148.90 | +6.5% | +19.9% | 10/18 | 3/15 | 135.12 | 149.20 | 122.15 | +1% vs 200-day average; death cross, distribution days |
| SKHY | AVOID* | 131.37 | -0.7% | +10.2% | 15/18 | 3/10 |  |  |  | -2% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 115 days of history) |
| DELL | REDUCE | 355.68 | +0.4% | +13.8% | 3/18 | 6/15 |  |  |  | -3% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 358.04 | +0.8% | +2.0% | 7/18 | 8/15 |  |  |  | -10% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ETN | REDUCE | 337.04 | +0.5% | +2.0% | 9/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 285.87 | +2.6% | +5.6% | 11/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 822.17 | +0.6% | +8.7% | 12/18 | 6/15 |  |  |  | -13% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 210.72 | -1.0% | +25.3% | 13/18 | 6/15 |  |  |  | -7% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 174.90 | -0.2% | +26.3% | 14/18 | 7/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 224.49 | -6.7% | +6.1% | 17/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| FSLR | REDUCE | 153.15 | +2.4% | +0.8% | 18/18 | 7/15 |  |  |  | -25% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | SELL | 141.44 | +0.2% | -3.0% | 16/18 | 10/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-21 to 2026-12-21): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +45.7% | 34.8% | 1.26 | -37.9% | 100% | 6.7 |
| Equal-weight watchlist | +44.0% | 35.2% | 1.21 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.3% | 17.4% | 0.76 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.04, 95% block-bootstrap CI [-0.42, +0.48].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 233 | 51 | -0.7% | 49% | 0.46 |
| HOLD | 112 | 40 | -1.0% | 45% | 0.49 |
| WATCH | 197 | 52 | +2.0% | 40% | 0.24 |
| AVOID | 31 | 18 | +0.9% | 39% | 0.76 |
| REDUCE | 188 | 54 | +0.5% | 48% | 0.74 |
| SELL | 83 | 38 | -2.4% | 39% | 0.18 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 224.49 on 2026-12-21)
  RSI 53 | -53.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                265.95  (price is below, -15.6%)
    50-day SMA                 231.82  (price is below, -3.2%)
    Chandelier stop            180.27  (price is above, +24.5%)
```

```
AMD  HOLD  (score 1/15, close 504.94 on 2026-12-21)
  RSI 56 | -22.2% from 52-week high
  Triggered:
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 491.97  (price is above, +2.6%)
    200-day SMA                453.91  (price is above, +11.2%)
    Chandelier stop            448.60  (price is above, +12.6%)
```

```
NVDA  EXIT  (score 10/15, close 141.44 on 2026-12-21)
  RSI 46 | -40.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                198.23  (price is below, -28.6%)
    50-day SMA                 172.17  (price is below, -17.8%)
    Chandelier stop            143.71  (price is below, -1.6%)
```

```
MRVL  REDUCE  (score 7/15, close 174.90 on 2026-12-21)
  RSI 58 | -44.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                195.73  (price is below, -10.6%)
    50-day SMA                 177.64  (price is below, -1.5%)
    Chandelier stop            140.88  (price is above, +24.1%)
```

```
GOOG  REDUCE  (score 7/15, close 285.87 on 2026-12-21)
  RSI 54 | -28.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                331.18  (price is below, -13.7%)
    50-day SMA                 293.02  (price is below, -2.4%)
    Chandelier stop            267.79  (price is above, +6.8%)
```

```
FSLR  REDUCE  (score 7/15, close 153.15 on 2026-12-21)
  RSI 51 | -51.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                204.09  (price is below, -25.0%)
    50-day SMA                 163.79  (price is below, -6.5%)
    Chandelier stop            136.49  (price is above, +12.2%)
```

```
SKHY  WATCH  (score 3/10, close 131.37 on 2026-12-21)
  RSI 51 | -33.9% from high since listing
  Only 115 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 134.18  (price is below, -2.1%)
    Chandelier stop            114.60  (price is above, +14.6%)
```

```
ETN  REDUCE  (score 7/15, close 337.04 on 2026-12-21)
  RSI 50 | -26.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.97  (price is below, -13.8%)
    50-day SMA                 353.55  (price is below, -4.7%)
    Chandelier stop            322.06  (price is above, +4.7%)
```

```
TSLA  HOLD  (score 1/15, close 391.54 on 2026-12-21)
  RSI 55 | -19.9% from 52-week high
  Triggered:
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 381.78  (price is above, +2.6%)
    200-day SMA                379.05  (price is above, +3.3%)
    Chandelier stop            375.83  (price is above, +4.2%)
```

```
SPCX  WATCH  (score 2/10, close 151.77 on 2026-12-21)
  RSI 60 | -28.2% from high since listing
  Only 133 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.81  (price is above, +7.0%)
    Chandelier stop            134.99  (price is above, +12.4%)
```

```
AMZN  HOLD  (score 1/15, close 269.62 on 2026-12-21)
  RSI 61 | -5.1% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.74  (price is above, +5.0%)
    200-day SMA                249.99  (price is above, +7.9%)
    Chandelier stop            249.34  (price is above, +8.1%)
```

```
IBM  HOLD  (score 0/15, close 281.44 on 2026-12-21)
  RSI 65 | -13.3% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            261.54  (price is above, +7.6%)
    50-day SMA                 250.59  (price is above, +12.3%)
    200-day SMA                242.92  (price is above, +15.9%)
```

```
GEV  REDUCE  (score 6/15, close 822.17 on 2026-12-21)
  RSI 57 | -30.0% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.98  (price is below, -12.9%)
    50-day SMA                 813.49  (price is above, +1.1%)
    Chandelier stop            741.78  (price is above, +10.8%)
```

```
CEG  WATCH  (score 4/15, close 280.73 on 2026-12-21)
  RSI 63 | -22.9% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                272.25  (price is above, +3.1%)
    50-day SMA                 258.23  (price is above, +8.7%)
    Chandelier stop            247.88  (price is above, +13.3%)
```

```
VST  WATCH  (score 3/15, close 148.90 on 2026-12-21)
  RSI 65 | -17.0% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    200-day SMA                147.43  (price is above, +1.0%)
    50-day SMA                 135.12  (price is above, +10.2%)
    Chandelier stop            130.56  (price is above, +14.0%)
```

```
DELL  REDUCE  (score 6/15, close 355.68 on 2026-12-21)
  RSI 52 | -39.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 380.87  (price is below, -6.6%)
    200-day SMA                367.94  (price is below, -3.3%)
    Chandelier stop            307.09  (price is above, +15.8%)
```

```
TSM  REDUCE  (score 8/15, close 358.04 on 2026-12-21)
  RSI 51 | -26.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                399.71  (price is below, -10.4%)
    50-day SMA                 380.47  (price is below, -5.9%)
    Chandelier stop            336.51  (price is above, +6.4%)
```

```
BE  REDUCE  (score 6/15, close 210.72 on 2026-12-21)
  RSI 56 | -39.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                227.64  (price is below, -7.4%)
    50-day SMA                 200.17  (price is above, +5.3%)
    Chandelier stop            182.93  (price is above, +15.2%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1087 | +0.32% | +0.72% | -0.40% | 0.019 | 0.322 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1074 | +2.56% | +3.01% | -0.46% | 0.121 | 0.781 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1019 | +8.53% | +9.86% | -1.34% | 0.046 | 0.506 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 537 | +0.54% | +0.67% | -0.13% | 0.311 | 0.936 | 35% | 36% | weak (not significant) |
| below_sma200 | 21d | 525 | +2.30% | +2.74% | -0.44% | 0.225 | 0.936 | 35% | 36% | weak (not significant) |
| below_sma200 | 63d | 487 | +10.03% | +8.80% | +1.23% | 0.858 | 1.000 | 35% | 36% | no edge |
| death_cross | 5d | 162 | +0.82% | +0.69% | +0.12% | 0.611 | 1.000 | 32% | 36% | no edge |
| death_cross | 21d | 153 | +4.63% | +2.91% | +1.72% | 0.942 | 1.000 | 32% | 36% | no edge |
| death_cross | 63d | 140 | +16.79% | +9.43% | +7.36% | 0.999 | 1.000 | 32% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.81% | -0.39% | 0.075 | 0.623 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.35% | -0.25% | 0.330 | 0.936 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.19% | -0.50% | 0.340 | 0.936 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.79% | +1.04% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.27% | +0.37% | 0.756 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 625 | +10.32% | +11.05% | -0.73% | 0.247 | 0.936 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1636 | +0.94% | +0.75% | +0.19% | 0.881 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1606 | +3.49% | +3.14% | +0.35% | 0.856 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1534 | +10.91% | +10.38% | +0.54% | 0.797 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1051 | +0.82% | +0.75% | +0.07% | 0.636 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1043 | +2.24% | +3.16% | -0.92% | 0.014 | 0.322 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 996 | +9.60% | +10.48% | -0.88% | 0.142 | 0.781 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 769 | +1.32% | +0.73% | +0.59% | 0.993 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 740 | +3.39% | +3.01% | +0.38% | 0.768 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 686 | +12.43% | +9.73% | +2.70% | 0.993 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 410 | +1.58% | +0.87% | +0.71% | 0.977 | 1.000 | 49% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.49% | +3.69% | -0.20% | 0.400 | 1.000 | 49% | 36% | weak (not significant) |
| drawdown_20 | 63d | 379 | +14.27% | +12.46% | +1.81% | 0.869 | 1.000 | 49% | 36% | no edge |
| volatility_spike | 5d | 359 | +1.10% | +0.80% | +0.31% | 0.813 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 349 | +2.87% | +3.28% | -0.41% | 0.297 | 0.936 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +11.05% | -0.30% | 0.435 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1377 | +0.93% | +0.75% | +0.18% | 0.858 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1347 | +3.62% | +3.13% | +0.49% | 0.916 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1284 | +11.65% | +10.42% | +1.22% | 0.951 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 115 trading days of history, needs 452); SPCX (only 133 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +56.2% | +25.6% | -63.2% | +99.4% | 0.73 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.6% | -74.0% | +89.5% | -0.25 | 3 | 75% | -0.98 | [-1.83, -0.28] | 0.02 |
| Close > 50-day SMA | +0.3% | +0.2% | -66.4% | +68.2% | 0.35 | 10 | 49% | -0.38 | [-1.58, +0.65] | 0.48 |
| MACD > signal | +44.1% | +20.5% | -70.4% | +69.5% | 0.61 | 23 | 52% | -0.12 | [-1.25, +1.11] | 0.83 |
| RSI 30/70 | +15.1% | +7.4% | -50.3% | +47.7% | 0.38 | 1 | 21% | -0.34 | [-1.75, +1.11] | 0.65 |
| Trailing stop 20% | -17.8% | -9.5% | -69.1% | +70.1% | 0.21 | 10 | 53% | -0.52 | [-1.69, +0.50] | 0.36 |
| Volume breakout | +91.8% | +39.5% | -55.7% | +61.4% | 0.85 | 4 | 39% | +0.12 | [-1.02, +1.15] | 0.83 |

### AMD (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +775.7% | +68.0% | -63.0% | +59.6% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +373.4% | +45.0% | -39.1% | +51.3% | 0.98 | 1 | 68% | -0.19 | [-0.67, +0.26] | 0.44 |
| Close > 50-day SMA | +143.5% | +23.7% | -50.7% | +44.0% | 0.70 | 37 | 54% | -0.47 | [-1.03, +0.04] | 0.09 |
| MACD > signal | +300.5% | +39.3% | -42.4% | +42.2% | 0.99 | 41 | 51% | -0.17 | [-0.73, +0.34] | 0.54 |
| RSI 30/70 | +72.7% | +13.9% | -54.7% | +35.0% | 0.55 | 3 | 35% | -0.62 | [-1.53, +0.27] | 0.18 |
| Trailing stop 20% | +233.7% | +33.4% | -58.9% | +51.2% | 0.82 | 11 | 72% | -0.35 | [-0.87, +0.11] | 0.15 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.36 | [-1.04, +0.29] | 0.29 |

### NVDA (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1126.5% | +82.1% | -50.1% | +52.1% | 1.41 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.8% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.27 | [-0.80, +0.13] | 0.23 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.30 | [-0.99, +0.36] | 0.38 |
| MACD > signal | +126.5% | +21.6% | -53.5% | +34.4% | 0.74 | 41 | 51% | -0.67 | [-1.42, +0.00] | 0.07 |
| RSI 30/70 | +4.7% | +1.1% | -36.3% | +23.5% | 0.15 | 1 | 5% | -1.25 | [-2.21, -0.21] | 0.01 |
| Trailing stop 20% | +911.3% | +73.9% | -36.6% | +44.6% | 1.46 | 7 | 89% | +0.06 | [-0.39, +0.49] | 0.81 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.24 | [-1.13, +0.52] | 0.60 |

### MRVL (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +358.4% | +43.9% | -61.3% | +68.5% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.43 | [-0.87, -0.01] | 0.05 |
| Close > 50-day SMA | +65.8% | +12.9% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.38 | [-1.01, +0.18] | 0.22 |
| MACD > signal | +207.1% | +30.8% | -62.5% | +50.6% | 0.78 | 43 | 52% | -0.09 | [-0.80, +0.67] | 0.78 |
| RSI 30/70 | +82.1% | +15.4% | -32.1% | +33.2% | 0.60 | 2 | 22% | -0.27 | [-1.14, +0.63] | 0.57 |
| Trailing stop 20% | +138.3% | +23.1% | -53.3% | +57.4% | 0.64 | 14 | 76% | -0.23 | [-0.72, +0.25] | 0.36 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.34 | [-1.25, +0.48] | 0.41 |

### GOOG (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +194.4% | +29.5% | -35.0% | +32.0% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.7% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.01 | [-0.44, +0.50] | 0.96 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.22 | [-0.90, +0.48] | 0.53 |
| MACD > signal | +26.8% | +5.8% | -26.1% | +22.3% | 0.37 | 44 | 51% | -0.60 | [-1.26, +0.07] | 0.08 |
| RSI 30/70 | +51.4% | +10.4% | -19.5% | +17.7% | 0.65 | 4 | 25% | -0.32 | [-1.16, +0.60] | 0.49 |
| Trailing stop 20% | +67.4% | +13.1% | -40.4% | +29.3% | 0.57 | 6 | 90% | -0.40 | [-0.86, -0.02] | 0.06 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.02 | [-0.83, +0.84] | 0.97 |

### FSLR (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +16.6% | +3.7% | -60.0% | +55.4% | 0.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +7.1% | +1.7% | -51.1% | +41.2% | 0.24 | 4 | 56% | -0.10 | [-0.72, +0.49] | 0.74 |
| Close > 50-day SMA | +26.5% | +5.8% | -46.8% | +39.8% | 0.34 | 29 | 47% | -0.00 | [-0.57, +0.55] | 0.99 |
| MACD > signal | -59.6% | -19.5% | -74.1% | +41.0% | -0.32 | 48 | 50% | -0.66 | [-1.31, +0.00] | 0.05 |
| RSI 30/70 | +31.0% | +6.7% | -42.8% | +31.4% | 0.36 | 2 | 29% | +0.02 | [-0.86, +0.79] | 0.97 |
| Trailing stop 20% | -4.1% | -1.0% | -57.9% | +45.0% | 0.20 | 12 | 67% | -0.14 | [-0.72, +0.39] | 0.60 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.33 | [-1.24, +0.47] | 0.44 |

### ETN (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.1% | +25.9% | -34.5% | +34.7% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.8% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.38 | [-0.81, +0.02] | 0.07 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.34 | [-0.94, +0.29] | 0.28 |
| MACD > signal | +30.5% | +6.6% | -31.4% | +22.7% | 0.40 | 49 | 51% | -0.44 | [-1.13, +0.29] | 0.22 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.48 | [-1.46, +0.61] | 0.35 |
| Trailing stop 20% | +187.9% | +28.8% | -23.6% | +30.5% | 0.98 | 2 | 92% | +0.14 | [-0.10, +0.45] | 0.30 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.49 | [-1.34, +0.31] | 0.25 |

### TSLA (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +80.8% | +15.2% | -53.8% | +58.5% | 0.53 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -29.9% | -8.1% | -62.9% | +40.7% | -0.01 | 4 | 48% | -0.54 | [-1.38, +0.25] | 0.19 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.14 | [-0.88, +0.70] | 0.72 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.54 | [-0.13, +1.28] | 0.13 |
| RSI 30/70 | +56.6% | +11.3% | -52.7% | +41.5% | 0.46 | 4 | 45% | -0.07 | [-0.73, +0.62] | 0.85 |
| Trailing stop 20% | +40.9% | +8.5% | -47.9% | +46.5% | 0.41 | 11 | 73% | -0.12 | [-0.72, +0.48] | 0.68 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.09 | [-0.97, +0.90] | 0.86 |

### AMZN (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +140.2% | +23.3% | -32.2% | +34.0% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +38.6% | +8.1% | -41.4% | +28.4% | 0.42 | 2 | 76% | -0.37 | [-0.98, +0.19] | 0.19 |
| Close > 50-day SMA | +20.1% | +4.5% | -47.1% | +23.4% | 0.30 | 37 | 64% | -0.48 | [-1.16, +0.21] | 0.20 |
| MACD > signal | +0.6% | +0.2% | -27.4% | +23.0% | 0.12 | 52 | 50% | -0.66 | [-1.42, +0.04] | 0.07 |
| RSI 30/70 | +94.0% | +17.2% | -22.0% | +21.7% | 0.84 | 4 | 33% | +0.05 | [-0.69, +0.76] | 0.88 |
| Trailing stop 20% | +93.4% | +17.1% | -29.6% | +30.3% | 0.67 | 3 | 88% | -0.11 | [-0.43, +0.23] | 0.47 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.66 | [-1.48, +0.19] | 0.14 |

### IBM (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +177.0% | +27.6% | -37.5% | +32.1% | 0.92 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +73.4% | +14.1% | -28.7% | +22.8% | 0.69 | 2 | 72% | -0.23 | [-0.94, +0.50] | 0.51 |
| Close > 50-day SMA | +65.9% | +12.9% | -43.2% | +26.0% | 0.60 | 28 | 62% | -0.32 | [-0.79, +0.27] | 0.23 |
| MACD > signal | +151.7% | +24.7% | -43.1% | +24.6% | 1.02 | 29 | 52% | +0.10 | [-0.47, +0.88] | 0.77 |
| RSI 30/70 | +142.2% | +23.6% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.42 | [-0.67, +1.33] | 0.40 |
| Trailing stop 20% | +110.3% | +19.5% | -45.9% | +30.9% | 0.73 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.10 |
| Volume breakout | +60.8% | +12.0% | -31.5% | +17.7% | 0.73 | 11 | 41% | -0.19 | [-1.11, +0.77] | 0.65 |

### GEV (2025-01-13 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +115.8% | +48.8% | -41.7% | +56.9% | 0.99 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +54.8% | -38.3% | +53.3% | 1.09 | 1 | 92% | +0.10 | [-0.22, +0.47] | 0.56 |
| Close > 50-day SMA | +79.1% | +35.1% | -32.7% | +42.6% | 0.92 | 15 | 60% | -0.06 | [-0.68, +0.58] | 0.84 |
| MACD > signal | +39.7% | +18.8% | -39.0% | +41.8% | 0.62 | 18 | 47% | -0.36 | [-1.19, +0.54] | 0.41 |
| RSI 30/70 | +28.0% | +13.6% | -41.7% | +37.5% | 0.53 | 1 | 35% | -0.46 | [-1.51, +0.71] | 0.40 |
| Trailing stop 20% | +44.2% | +20.8% | -45.9% | +48.7% | 0.63 | 5 | 82% | -0.35 | [-0.97, +0.19] | 0.21 |
| Volume breakout | +24.5% | +12.0% | -24.6% | +32.6% | 0.51 | 3 | 34% | -0.47 | [-1.69, +0.79] | 0.45 |

### CEG (2022-11-02 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +206.9% | +31.3% | -50.7% | +49.5% | 0.80 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.9% | -50.7% | +42.9% | 0.60 | 3 | 70% | -0.20 | [-0.65, +0.22] | 0.40 |
| Close > 50-day SMA | +133.9% | +22.9% | -43.6% | +36.9% | 0.74 | 49 | 56% | -0.05 | [-0.57, +0.44] | 0.81 |
| MACD > signal | +20.7% | +4.7% | -48.1% | +36.9% | 0.31 | 43 | 49% | -0.49 | [-1.13, +0.14] | 0.13 |
| RSI 30/70 | +108.0% | +19.5% | -31.6% | +33.1% | 0.70 | 3 | 39% | -0.10 | [-0.76, +0.65] | 0.83 |
| Trailing stop 20% | +99.5% | +18.3% | -58.4% | +44.2% | 0.60 | 9 | 84% | -0.20 | [-0.67, +0.19] | 0.33 |
| Volume breakout | +86.0% | +16.3% | -30.0% | +30.2% | 0.65 | 9 | 38% | -0.15 | [-0.83, +0.56] | 0.69 |

### VST (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +621.9% | +60.4% | -48.8% | +52.5% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +491.6% | +53.0% | -48.8% | +43.6% | 1.20 | 3 | 66% | +0.03 | [-0.35, +0.44] | 0.89 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.70 | [-1.36, -0.10] | 0.03 |
| MACD > signal | +92.6% | +17.0% | -49.9% | +37.6% | 0.61 | 47 | 52% | -0.56 | [-1.17, +0.15] | 0.09 |
| RSI 30/70 | +183.3% | +28.3% | -27.3% | +25.1% | 1.11 | 2 | 12% | -0.05 | [-0.97, +0.82] | 0.89 |
| Trailing stop 20% | +257.1% | +35.6% | -56.3% | +44.2% | 0.91 | 9 | 85% | -0.25 | [-0.72, +0.22] | 0.27 |
| Volume breakout | +278.5% | +37.5% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.01 | [-0.72, +0.84] | 0.98 |

### DELL (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1040.1% | +78.9% | -59.6% | +60.3% | 1.26 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +439.0% | +49.6% | -52.7% | +53.7% | 1.01 | 3 | 71% | -0.25 | [-0.71, +0.18] | 0.27 |
| Close > 50-day SMA | +1326.9% | +88.8% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.25, +0.83] | 0.30 |
| MACD > signal | +199.4% | +30.0% | -57.7% | +44.1% | 0.80 | 45 | 53% | -0.46 | [-1.13, +0.20] | 0.19 |
| RSI 30/70 | +153.5% | +24.9% | -25.6% | +29.4% | 0.90 | 4 | 19% | -0.36 | [-1.32, +0.58] | 0.46 |
| Trailing stop 20% | +1099.4% | +81.1% | -55.9% | +51.1% | 1.41 | 7 | 79% | +0.15 | [-0.26, +0.66] | 0.48 |
| Volume breakout | +378.1% | +45.4% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.19 | [-0.87, +0.48] | 0.58 |

### TSM (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +500.9% | +53.5% | -36.8% | +40.5% | 1.26 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.8% | -36.8% | +37.6% | 0.71 | 3 | 83% | -0.55 | [-1.03, -0.17] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.30 | [-0.83, +0.23] | 0.29 |
| MACD > signal | +130.7% | +22.1% | -32.1% | +28.6% | 0.84 | 45 | 50% | -0.42 | [-1.01, +0.18] | 0.19 |
| RSI 30/70 | +49.8% | +10.1% | -23.0% | +19.7% | 0.59 | 3 | 14% | -0.67 | [-1.52, +0.24] | 0.11 |
| Trailing stop 20% | +371.4% | +44.9% | -30.6% | +36.7% | 1.19 | 5 | 90% | -0.07 | [-0.45, +0.31] | 0.72 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.61 | [-1.37, +0.13] | 0.11 |

### BE (2022-10-10 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1104.2% | +81.3% | -66.5% | +91.7% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +501.4% | +53.6% | -67.6% | +76.4% | 0.94 | 5 | 62% | -0.15 | [-0.76, +0.40] | 0.62 |
| Close > 50-day SMA | +367.9% | +44.6% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.23 | [-0.76, +0.25] | 0.38 |
| MACD > signal | +119.4% | +20.7% | -60.0% | +66.3% | 0.59 | 43 | 52% | -0.50 | [-1.29, +0.13] | 0.15 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.1% | 0.69 | 4 | 48% | -0.40 | [-1.32, +0.42] | 0.35 |
| Trailing stop 20% | +192.3% | +29.2% | -60.6% | +74.9% | 0.70 | 19 | 62% | -0.39 | [-0.89, +0.13] | 0.14 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.10, +0.32] | 0.35 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 115 trading days of history, needs 452); SPCX (only 133 trading days of history, needs 452).

### ALAB

Walk-forward test on 240 unseen days (2026-01-07 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.521 | 0.521 | 0.526 | 0.462 | 0.25 | 0.829 | 0.83 |
| Logistic regression | 0.496 | 0.521 | 0.8 | 0.499 | 0.257 | 0.387 | 0.83 |
| Gradient boosting | 0.492 | 0.521 | 0.834 | 0.483 | 0.276 | 0.643 | 0.83 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.9 | 0.0 |  |  |
| Ridge regression | 684.1 | -0.0334 | 0.479 | 0.852 |
| Gradient boosting | 702.7 | -0.0906 | 0.458 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.7%
  P(up) | Gradient boosting        37.1%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -1.11%
  80% range low                    -12.09%
  80% range high                   +11.24%
  daily volatility                 +9.18%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.800, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.512 | 0.526 | 0.766 | 0.486 | 0.25 | 1.121 | 1.078 |
| Logistic regression | 0.495 | 0.526 | 0.933 | 0.471 | 0.259 | 0.849 | 1.078 |
| Gradient boosting | 0.49 | 0.526 | 0.96 | 0.496 | 0.268 | 0.896 | 1.078 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.6 | 0.0 |  |  |
| Ridge regression | 428.6 | -0.0188 | 0.497 | 0.819 |
| Gradient boosting | 434.2 | -0.0459 | 0.468 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.8%
  P(up) | Gradient boosting        40.2%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.32%
  80% range low                    -8.38%
  80% range high                   +8.45%
  daily volatility                 +6.58%
```

Best out-of-sample AUC **0.496**; smallest p-value against a naive baseline 0.819, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.512 | 0.512 | 0.517 | 0.508 | 0.251 | 0.296 | 0.296 |
| Logistic regression | 0.501 | 0.512 | 0.711 | 0.502 | 0.259 | 0.253 | 0.296 |
| Gradient boosting | 0.506 | 0.512 | 0.618 | 0.487 | 0.27 | 0.317 | 0.296 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.6 | 0.0 |  |  |
| Ridge regression | 320.3 | -0.023 | 0.494 | 0.75 |
| Gradient boosting | 325.1 | -0.0543 | 0.503 | 0.852 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.1%
  P(up) | Gradient boosting        52.9%
  P(up) | historical base rate     53.6%
  expected return (ridge)          -1.06%
  80% range low                    -10.96%
  80% range high                   +9.93%
  daily volatility                 +8.22%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.537 | 0.537 | 0.517 | 0.475 | 0.249 | 0.894 | 0.895 |
| Logistic regression | 0.541 | 0.537 | 0.449 | 0.553 | 0.251 | 1.011 | 0.895 |
| Gradient boosting | 0.537 | 0.537 | 0.517 | 0.545 | 0.259 | 0.502 | 0.895 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.1 | 0.0 |  |  |
| Ridge regression | 500.4 | -0.0131 | 0.543 | 0.752 |
| Gradient boosting | 508.5 | -0.0465 | 0.514 | 0.982 |

Forecast for the next session:

```
  P(up) | Logistic regression      33.8%
  P(up) | Gradient boosting        19.0%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -0.94%
  80% range low                    -9.05%
  80% range high                   +7.88%
  daily volatility                 +6.66%
```

Best out-of-sample AUC **0.553**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.502 | 0.251 | 0.944 | 0.945 |
| Logistic regression | 0.53 | 0.51 | 0.185 | 0.534 | 0.254 | 0.383 | 0.945 |
| Gradient boosting | 0.528 | 0.51 | 0.209 | 0.534 | 0.262 | 0.601 | 0.945 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.6 | 0.0 |  |  |
| Ridge regression | 210.2 | -0.0252 | 0.501 | 0.971 |
| Gradient boosting | 214.1 | -0.0643 | 0.515 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.6%
  P(up) | Gradient boosting        45.4%
  P(up) | historical base rate     53.1%
  expected return (ridge)          -0.10%
  80% range low                    -3.67%
  80% range high                   +3.61%
  daily volatility                 +2.84%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.185, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.514 | 0.514 | 0.517 | 0.468 | 0.25 |  | 0.029 |
| Logistic regression | 0.517 | 0.514 | 0.449 | 0.545 | 0.249 | -0.3 | 0.029 |
| Gradient boosting | 0.515 | 0.514 | 0.483 | 0.525 | 0.261 | 0.064 | 0.029 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 361.7 | 0.0 |  |  |
| Ridge regression | 362.3 | -0.0033 | 0.515 | 0.598 |
| Gradient boosting | 372.0 | -0.0578 | 0.512 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.6%
  P(up) | Gradient boosting        52.5%
  P(up) | historical base rate     48.9%
  expected return (ridge)          +0.02%
  80% range low                    -4.50%
  80% range high                   +4.75%
  daily volatility                 +3.61%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.521 | 0.521 | 0.517 | 0.458 | 0.251 | 0.219 | 0.22 |
| Logistic regression | 0.512 | 0.521 | 0.681 | 0.533 | 0.254 | 0.33 | 0.22 |
| Gradient boosting | 0.554 | 0.521 | 0.067 | 0.545 | 0.257 | 0.518 | 0.22 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.5 | 0.0 |  |  |
| Ridge regression | 257.6 | -0.0086 | 0.526 | 0.667 |
| Gradient boosting | 263.2 | -0.0531 | 0.517 | 0.962 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.2%
  P(up) | Gradient boosting        68.7%
  P(up) | historical base rate     54.3%
  expected return (ridge)          -0.26%
  80% range low                    -4.96%
  80% range high                   +4.67%
  daily volatility                 +3.76%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.067, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.517 | 0.469 | 0.25 | 0.746 | 0.746 |
| Logistic regression | 0.514 | 0.503 | 0.319 | 0.501 | 0.254 | 0.867 | 0.746 |
| Gradient boosting | 0.546 | 0.503 | 0.022 | 0.546 | 0.258 | 1.148 | 0.746 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 372.1 | 0.0 |  |  |
| Ridge regression | 377.7 | -0.0303 | 0.506 | 0.982 |
| Gradient boosting | 377.3 | -0.0278 | 0.515 | 0.889 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.3%
  P(up) | Gradient boosting        46.7%
  P(up) | historical base rate     51.0%
  expected return (ridge)          +0.01%
  80% range low                    -5.72%
  80% range high                   +6.09%
  daily volatility                 +4.60%
```

Best out-of-sample AUC **0.546**; smallest p-value against a naive baseline 0.022, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.455 | 0.25 | 0.644 | 0.645 |
| Logistic regression | 0.528 | 0.515 | 0.29 | 0.543 | 0.251 | 0.878 | 0.645 |
| Gradient boosting | 0.515 | 0.515 | 0.517 | 0.519 | 0.265 | 0.313 | 0.645 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 215.1 | 0.0 |  |  |
| Ridge regression | 217.7 | -0.0247 | 0.543 | 0.931 |
| Gradient boosting | 227.2 | -0.1156 | 0.508 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      45.5%
  P(up) | Gradient boosting        65.2%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.24%
  80% range low                    -3.06%
  80% range high                   +2.65%
  daily volatility                 +2.23%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.537 | 0.537 | 0.517 | 0.478 | 0.249 | 0.49 | 0.491 |
| Logistic regression | 0.541 | 0.537 | 0.449 | 0.506 | 0.252 | 0.623 | 0.491 |
| Gradient boosting | 0.517 | 0.537 | 0.838 | 0.532 | 0.258 | 0.719 | 0.491 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.8 | 0.0 |  |  |
| Ridge regression | 262.0 | -0.017 | 0.532 | 0.883 |
| Gradient boosting | 261.8 | -0.0152 | 0.546 | 0.798 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.0%
  P(up) | Gradient boosting        68.9%
  P(up) | historical base rate     55.4%
  expected return (ridge)          -0.60%
  80% range low                    -4.01%
  80% range high                   +2.95%
  daily volatility                 +2.73%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 235 unseen days (2026-01-14 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.54 | 0.54 | 0.527 | 0.456 | 0.249 | 0.751 | 0.752 |
| Logistic regression | 0.502 | 0.54 | 0.893 | 0.507 | 0.258 | 0.387 | 0.752 |
| Gradient boosting | 0.536 | 0.54 | 0.578 | 0.53 | 0.268 | 1.16 | 0.752 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.0 | 0.0 |  |  |
| Ridge regression | 360.1 | -0.0588 | 0.536 | 0.911 |
| Gradient boosting | 364.9 | -0.087 | 0.519 | 0.946 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.7%
  P(up) | Gradient boosting        57.4%
  P(up) | historical base rate     54.6%
  expected return (ridge)          -0.95%
  80% range low                    -6.83%
  80% range high                   +5.29%
  daily volatility                 +4.77%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.578, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 532 unseen days (2024-11-05 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.506 | 0.506 | 0.517 | 0.487 | 0.251 | 0.444 | 0.445 |
| Logistic regression | 0.47 | 0.506 | 0.955 | 0.489 | 0.261 | -0.016 | 0.445 |
| Gradient boosting | 0.479 | 0.506 | 0.896 | 0.471 | 0.275 | -0.001 | 0.445 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.2 | 0.0 |  |  |
| Ridge regression | 360.1 | -0.0455 | 0.472 | 0.986 |
| Gradient boosting | 361.1 | -0.0514 | 0.511 | 0.974 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.9%
  P(up) | Gradient boosting        44.1%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.43%
  80% range low                    -5.16%
  80% range high                   +4.53%
  daily volatility                 +3.80%
```

Best out-of-sample AUC **0.489**; smallest p-value against a naive baseline 0.896, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.51 | 0.51 | 0.517 | 0.48 | 0.251 | 0.449 | 0.449 |
| Logistic regression | 0.49 | 0.51 | 0.837 | 0.491 | 0.258 | 0.931 | 0.449 |
| Gradient boosting | 0.517 | 0.51 | 0.383 | 0.524 | 0.268 | 1.071 | 0.449 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.8 | 0.0 |  |  |
| Ridge regression | 390.4 | -0.013 | 0.501 | 0.723 |
| Gradient boosting | 399.9 | -0.0632 | 0.501 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.6%
  P(up) | Gradient boosting        59.7%
  P(up) | historical base rate     53.3%
  expected return (ridge)          -0.36%
  80% range low                    -4.96%
  80% range high                   +4.45%
  daily volatility                 +3.68%
```

Best out-of-sample AUC **0.524**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.47 | 0.25 | 1.036 | 1.036 |
| Logistic regression | 0.49 | 0.515 | 0.892 | 0.508 | 0.255 | -0.079 | 1.036 |
| Gradient boosting | 0.508 | 0.515 | 0.65 | 0.506 | 0.268 | 0.36 | 1.036 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.2 | 0.0 |  |  |
| Ridge regression | 437.9 | -0.0315 | 0.486 | 0.984 |
| Gradient boosting | 445.6 | -0.068 | 0.523 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.0%
  P(up) | Gradient boosting        39.6%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.17%
  80% range low                    -9.31%
  80% range high                   +9.88%
  daily volatility                 +7.49%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.650, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.525 | 0.517 | 0.47 | 0.25 | 0.904 | 0.904 |
| Logistic regression | 0.532 | 0.525 | 0.383 | 0.529 | 0.251 | 0.74 | 0.904 |
| Gradient boosting | 0.532 | 0.525 | 0.383 | 0.53 | 0.26 | 1.46 | 0.904 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.6 | 0.0 |  |  |
| Ridge regression | 277.8 | -0.001 | 0.505 | 0.516 |
| Gradient boosting | 284.3 | -0.0484 | 0.505 | 0.948 |

Forecast for the next session:

```
  P(up) | Logistic regression      39.8%
  P(up) | Gradient boosting        33.7%
  P(up) | historical base rate     51.9%
  expected return (ridge)          -0.55%
  80% range low                    -6.67%
  80% range high                   +5.98%
  daily volatility                 +4.96%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 549 unseen days (2024-10-11 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.483 | 0.514 | 0.932 | 0.472 | 0.251 | -0.248 | 1.766 |
| Logistic regression | 0.483 | 0.514 | 0.932 | 0.466 | 0.267 | 1.181 | 1.766 |
| Gradient boosting | 0.488 | 0.514 | 0.892 | 0.473 | 0.27 | 1.162 | 1.766 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.6 | 0.0 |  |  |
| Ridge regression | 691.1 | -0.0558 | 0.466 | 0.999 |
| Gradient boosting | 686.7 | -0.0425 | 0.479 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.5%
  P(up) | Gradient boosting        49.4%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +0.62%
  80% range low                    -10.07%
  80% range high                   +12.58%
  daily volatility                 +8.76%
```

Best out-of-sample AUC **0.473**; smallest p-value against a naive baseline 0.892, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.76 | True | 92.78 | +39.2% | +16.9% | +17.5% | -6.2% | 26.4 | 91.18 | 97.27 | 87.98 | -3.5% | 109 | 9939.0 | 349.0 |  |
| V | 2 | +0.72 | True | 432.70 | +17.2% | +32.2% | +22.7% | -1.6% | 25.6 | 427.41 | 440.6 | 410.95 | -3.9% | 23 | 9830.0 | 379.0 |  |
| AMD | 3 | +0.71 | True | 504.94 | +143.3% | -2.9% | +95.9% | -22.2% | 27.0 | 491.97 | 513.87 | 421.03 | -14.4% | 14 | 6888.0 | 993.0 |  |
| LLY | 4 | +0.69 | True | 1314.47 | +28.6% | +19.0% | +30.2% | -8.9% | 26.0 | 1279.75 | 1431.4 | 1210.32 | -5.4% | 7 | 8958.0 | 486.0 |  |
| AAPL | 5 | +0.64 | True | 342.01 | +28.7% | +16.4% | +22.2% | -4.6% | 32.3 | 334.64 | 359.26 | 319.89 | -4.4% | 29 | 9704.0 | 428.0 |  |
| PG | 6 | +0.58 | True | 173.06 | +18.7% | +16.3% | +20.5% | -2.3% | 23.4 | 167.25 | 177.43 | 161.74 | -3.3% | 59 | 9868.0 | 325.0 |  |
| JNJ | 7 | +0.45 | True | 254.43 | +30.3% | +7.5% | +25.9% | -10.5% | 22.6 | 248.61 | 277.01 | 236.96 | -4.7% | 40 | 9944.0 | 466.0 |  |
| MSFT | 8 | +0.45 | True | 458.76 | +3.8% | +23.2% | +33.0% | -17.3% | 18.9 | 443.43 | 497.12 | 412.78 | -6.9% | 22 | 9756.0 | 674.0 |  |
| COST | 9 | +0.43 | True | 1030.56 | +28.3% | +11.0% | +20.2% | -6.7% | 41.8 | 1029.56 | 1107.25 | 991.02 | -3.7% | 9 | 9266.0 | 347.0 |  |
| AMT | 10 | +0.34 | True | 199.07 | +8.2% | +12.2% | +31.0% | +0.0% | 28.7 | 188.22 | 199.47 | 179.95 | -4.4% | 53 | 9976.0 | 439.0 |  |
| LIN | 11 | +0.32 | True | 500.50 | +23.0% | -1.7% | +17.9% | -7.9% | 25.7 | 491.43 | 532.04 | 473.3 | -3.7% | 20 | 9829.0 | 363.0 |  |
| AMZN | 12 | +0.30 | True | 269.62 | +13.5% | +15.2% | +35.7% | -5.1% | 25.0 | 256.74 | 270.16 | 240.29 | -6.4% | 38 | 9756.0 | 625.0 |  |
| AVGO | 13 | +0.08 | True | 399.79 | +5.9% | +5.6% | +63.4% | -16.5% | 12.6 | 336.73 | 400.59 | 299.81 | -11.0% | 27 | 9092.0 | 997.0 |  |
| GE | 14 | +0.01 | True | 349.22 | +6.3% | -1.8% | +35.4% | -8.3% | 37.3 | 333.32 | 349.92 | 313.27 | -6.0% | 30 | 9999.0 | 602.0 |  |
| IBM | 15 | -0.09 | True | 281.44 | -23.4% | +7.7% | +34.6% | -13.3% | 21.2 | 263.72 | 286.76 | 244.52 | -7.3% | 37 | 9758.0 | 710.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 115 trading days of history, needs 252); SPCX (only 133 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.3 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.1 | 5.6 | 6.3 | 4.5 | 0.1 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.1 | 6.6 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.9 | 3.6 | 2.1 | 4.3 | 4.5 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.4 | 0.6 | 3.9 | 4.6 | 4.5 | 0.7 |
| ETN | 4.5 | 4.1 | 2.1 | 2.0 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.1 | 0.1 | 4.5 | 5.9 | 4.5 | 0.1 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.7 | 2.2 | 4.3 | 4.5 | 6.6 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 3.0 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.2 |
| CEG | 4.5 | 3.7 | 2.3 | 1.3 | 4.2 | 5.3 | 4.5 | 1.6 |
| VST | 4.5 | 3.5 | 2.1 | 0.1 | 4.9 | 5.8 | 4.5 | 0.1 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.2 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.8 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.5 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.3 | 8.1 | 1.3 | 3.9 | 4.5 | 9.5 |
| XOM | 4.5 | 6.4 | 14.1 | 17.7 | -0.5 | -0.9 | 4.5 | 20.7 |
| UNH | 4.5 | 5.0 | 5.7 | 3.6 | 0.5 | 1.4 | 4.5 | 4.2 |
| COST | 4.5 | 8.3 | 16.3 | 17.9 | -0.7 | -1.1 | 4.5 | 21.0 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.2 | 4.8 | 1.8 | 4.1 | 4.5 | 5.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.81 | 12.5% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.84 | 7.5% | TSM |
| Risk parity | 12.7% | 2.69 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.81 | 7.06 | 21.0% | COST |

Concentration warnings:

- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.76: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-21):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +56.5% | +30.2% | 1.63 | -24.5% |
| Inverse volatility | +38.4% | +21.6% | 1.61 | -16.3% |
| Risk parity | +29.3% | +16.5% | 1.64 | -11.4% |
| Minimum variance | +11.5% | +10.3% | 1.11 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,133 stock-days (18 watchlist stocks, 2021-12-27 to 2026-12-21), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2940 | -1.7% | +0.05% | 51% |
| within 1% | 10954 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-22 to 2026-12-18 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +39.1% a year (worst drawdown -41.1%) against +44.4% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.09 (95% block-bootstrap CI [-0.25, +0.06]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +44.4% | 36.1% | 1.20 | -42.1% |
| Board on the pre-market price | +39.1% | 35.5% | 1.11 | -41.1% |
| Equal-weight watchlist | +44.4% | 35.7% | 1.21 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
