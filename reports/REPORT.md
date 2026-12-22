# stocklab report
Generated 2026-12-22 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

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

**Trading the labels** (2022-03-18 to 2026-12-21): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +51.4% | 33.5% | 1.41 | -38.6% | 99% | 6.6 |
| Equal-weight watchlist | +44.3% | 35.2% | 1.22 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.6% | 17.4% | 0.77 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.19, 95% block-bootstrap CI [-0.21, +0.57].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 233 | 51 | +1.5% | 59% | 0.20 |
| HOLD | 120 | 43 | -0.7% | 49% | 0.57 |
| WATCH | 195 | 51 | +0.3% | 45% | 0.82 |
| AVOID | 34 | 22 | +0.4% | 45% | 0.87 |
| REDUCE | 182 | 53 | -1.5% | 34% | 0.24 |
| SELL | 80 | 35 | +2.2% | 51% | 0.59 |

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
| below_sma50 | 5d | 1088 | +0.18% | +0.72% | -0.54% | 0.001 | 0.049 | 39% | 36% | useful |
| below_sma50 | 21d | 1075 | +2.47% | +3.03% | -0.57% | 0.076 | 0.405 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1020 | +8.41% | +9.87% | -1.46% | 0.032 | 0.357 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 537 | +0.26% | +0.65% | -0.39% | 0.079 | 0.405 | 35% | 36% | weak (not significant) |
| below_sma200 | 21d | 525 | +2.10% | +2.75% | -0.65% | 0.126 | 0.519 | 35% | 36% | weak (not significant) |
| below_sma200 | 63d | 487 | +9.79% | +8.83% | +0.96% | 0.814 | 1.000 | 35% | 36% | no edge |
| death_cross | 5d | 162 | +0.03% | +0.69% | -0.66% | 0.086 | 0.405 | 33% | 36% | weak (not significant) |
| death_cross | 21d | 153 | +4.04% | +2.93% | +1.10% | 0.839 | 1.000 | 33% | 36% | no edge |
| death_cross | 63d | 140 | +16.11% | +9.30% | +6.81% | 0.998 | 1.000 | 33% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.81% | -0.38% | 0.080 | 0.405 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.35% | -0.26% | 0.333 | 0.785 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.21% | -0.51% | 0.330 | 0.785 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.78% | +1.04% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.27% | +0.37% | 0.774 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 625 | +10.32% | +11.06% | -0.74% | 0.249 | 0.785 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1636 | +0.92% | +0.75% | +0.17% | 0.863 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1606 | +3.48% | +3.14% | +0.34% | 0.842 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1534 | +10.89% | +10.37% | +0.52% | 0.780 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1054 | +0.85% | +0.75% | +0.10% | 0.696 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1046 | +2.25% | +3.16% | -0.90% | 0.012 | 0.198 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 999 | +9.62% | +10.49% | -0.87% | 0.159 | 0.583 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.31% | +0.72% | +0.58% | 0.995 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 741 | +3.40% | +2.99% | +0.41% | 0.791 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 687 | +12.42% | +9.77% | +2.66% | 0.996 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 410 | +1.27% | +0.87% | +0.40% | 0.859 | 1.000 | 49% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.26% | +3.71% | -0.44% | 0.293 | 0.785 | 49% | 36% | weak (not significant) |
| drawdown_20 | 63d | 379 | +13.98% | +12.47% | +1.52% | 0.816 | 1.000 | 49% | 36% | no edge |
| volatility_spike | 5d | 359 | +1.10% | +0.80% | +0.31% | 0.819 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 349 | +2.87% | +3.30% | -0.43% | 0.295 | 0.785 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.95% | -0.21% | 0.450 | 0.991 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1377 | +0.83% | +0.75% | +0.09% | 0.676 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1347 | +3.55% | +3.16% | +0.39% | 0.864 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1284 | +11.56% | +10.42% | +1.14% | 0.934 | 1.000 | 36% | 36% | no edge |

**1 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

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

### AMD (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +773.0% | +67.8% | -63.0% | +59.6% | 1.16 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +373.4% | +45.0% | -39.1% | +51.3% | 0.98 | 1 | 68% | -0.19 | [-0.67, +0.28] | 0.45 |
| Close > 50-day SMA | +143.5% | +23.7% | -50.7% | +44.0% | 0.70 | 37 | 54% | -0.46 | [-1.05, +0.03] | 0.09 |
| MACD > signal | +300.5% | +39.3% | -42.4% | +42.2% | 0.99 | 41 | 51% | -0.17 | [-0.74, +0.34] | 0.55 |
| RSI 30/70 | +72.1% | +13.8% | -54.7% | +35.0% | 0.54 | 3 | 35% | -0.62 | [-1.50, +0.28] | 0.18 |
| Trailing stop 20% | +232.7% | +33.3% | -58.9% | +51.2% | 0.82 | 11 | 73% | -0.35 | [-0.87, +0.11] | 0.14 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.36 | [-1.05, +0.29] | 0.30 |

### NVDA (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1117.7% | +81.7% | -50.1% | +52.1% | 1.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.27 | [-0.79, +0.14] | 0.26 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.29 | [-0.98, +0.36] | 0.39 |
| MACD > signal | +124.9% | +21.4% | -53.5% | +34.4% | 0.73 | 41 | 51% | -0.67 | [-1.41, +0.03] | 0.07 |
| RSI 30/70 | +4.7% | +1.1% | -36.3% | +23.5% | 0.15 | 1 | 5% | -1.25 | [-2.17, -0.19] | 0.02 |
| Trailing stop 20% | +904.0% | +73.5% | -36.6% | +44.6% | 1.46 | 7 | 89% | +0.06 | [-0.40, +0.49] | 0.82 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.24 | [-1.15, +0.55] | 0.61 |

### MRVL (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +339.7% | +42.4% | -61.3% | +68.5% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.41 | [-0.84, -0.00] | 0.05 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.37 | [-1.00, +0.19] | 0.24 |
| MACD > signal | +194.6% | +29.4% | -62.5% | +50.6% | 0.76 | 43 | 52% | -0.10 | [-0.82, +0.62] | 0.79 |
| RSI 30/70 | +82.1% | +15.4% | -32.1% | +33.2% | 0.60 | 2 | 22% | -0.26 | [-1.16, +0.65] | 0.57 |
| Trailing stop 20% | +128.6% | +21.8% | -53.3% | +57.4% | 0.63 | 14 | 76% | -0.23 | [-0.73, +0.26] | 0.37 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.33 | [-1.25, +0.48] | 0.44 |

### GOOG (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +192.4% | +29.2% | -35.0% | +32.0% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.02 | [-0.44, +0.46] | 0.92 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.22 | [-0.91, +0.46] | 0.55 |
| MACD > signal | +26.0% | +5.7% | -26.1% | +22.3% | 0.36 | 44 | 51% | -0.60 | [-1.26, +0.07] | 0.08 |
| RSI 30/70 | +51.4% | +10.4% | -19.5% | +17.7% | 0.65 | 4 | 25% | -0.31 | [-1.18, +0.65] | 0.51 |
| Trailing stop 20% | +66.2% | +12.9% | -40.4% | +29.3% | 0.56 | 6 | 90% | -0.40 | [-0.85, -0.02] | 0.06 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.02 | [-0.81, +0.86] | 0.97 |

### FSLR (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +16.8% | +3.8% | -60.0% | +55.4% | 0.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +7.3% | +1.7% | -51.1% | +41.2% | 0.24 | 4 | 56% | -0.10 | [-0.71, +0.48] | 0.75 |
| Close > 50-day SMA | +26.8% | +5.8% | -46.8% | +39.8% | 0.34 | 29 | 47% | -0.00 | [-0.58, +0.54] | 1.00 |
| MACD > signal | -59.6% | -19.4% | -74.1% | +41.0% | -0.32 | 48 | 50% | -0.66 | [-1.36, -0.01] | 0.06 |
| RSI 30/70 | +31.0% | +6.7% | -42.8% | +31.4% | 0.36 | 2 | 29% | +0.02 | [-0.88, +0.78] | 0.97 |
| Trailing stop 20% | -3.9% | -0.9% | -57.9% | +44.9% | 0.20 | 12 | 67% | -0.14 | [-0.71, +0.37] | 0.59 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.33 | [-1.19, +0.47] | 0.43 |

### ETN (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.2% | +25.9% | -34.5% | +34.7% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.38 | [-0.81, -0.00] | 0.06 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.34 | [-0.97, +0.28] | 0.27 |
| MACD > signal | +30.5% | +6.6% | -31.4% | +22.7% | 0.40 | 49 | 51% | -0.44 | [-1.14, +0.30] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.48 | [-1.47, +0.61] | 0.36 |
| Trailing stop 20% | +188.0% | +28.7% | -23.6% | +30.5% | 0.98 | 2 | 92% | +0.14 | [-0.11, +0.47] | 0.31 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.49 | [-1.31, +0.30] | 0.24 |

### TSLA (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +75.5% | +14.4% | -53.8% | +58.5% | 0.52 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -29.9% | -8.1% | -62.9% | +40.6% | -0.01 | 4 | 48% | -0.53 | [-1.39, +0.26] | 0.19 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.12 | [-0.87, +0.70] | 0.76 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.55 | [-0.11, +1.27] | 0.13 |
| RSI 30/70 | +52.0% | +10.5% | -52.7% | +41.5% | 0.45 | 4 | 45% | -0.07 | [-0.77, +0.63] | 0.84 |
| Trailing stop 20% | +36.8% | +7.8% | -47.9% | +46.5% | 0.39 | 11 | 73% | -0.13 | [-0.71, +0.46] | 0.68 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.08 | [-0.95, +0.90] | 0.88 |

### AMZN (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +137.1% | +22.9% | -32.2% | +34.0% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +38.6% | +8.1% | -41.4% | +28.4% | 0.42 | 2 | 76% | -0.36 | [-0.98, +0.19] | 0.21 |
| Close > 50-day SMA | +20.1% | +4.5% | -47.1% | +23.4% | 0.30 | 37 | 64% | -0.47 | [-1.15, +0.22] | 0.21 |
| MACD > signal | -0.6% | -0.2% | -27.4% | +23.0% | 0.11 | 52 | 50% | -0.67 | [-1.40, +0.08] | 0.08 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.06 | [-0.69, +0.80] | 0.85 |
| Trailing stop 20% | +90.9% | +16.7% | -29.6% | +30.3% | 0.66 | 3 | 88% | -0.12 | [-0.43, +0.24] | 0.47 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.65 | [-1.44, +0.22] | 0.15 |

### IBM (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +177.1% | +27.6% | -37.5% | +32.1% | 0.92 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +73.4% | +14.0% | -28.7% | +22.8% | 0.69 | 2 | 71% | -0.23 | [-0.93, +0.49] | 0.50 |
| Close > 50-day SMA | +65.9% | +12.9% | -43.2% | +26.0% | 0.60 | 28 | 62% | -0.32 | [-0.79, +0.26] | 0.24 |
| MACD > signal | +151.7% | +24.7% | -43.1% | +24.6% | 1.02 | 29 | 52% | +0.10 | [-0.48, +0.88] | 0.77 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.42 | [-0.67, +1.36] | 0.41 |
| Trailing stop 20% | +110.4% | +19.4% | -45.9% | +30.9% | 0.73 | 3 | 92% | -0.19 | [-0.42, +0.01] | 0.09 |
| Volume breakout | +60.8% | +12.0% | -31.5% | +17.7% | 0.73 | 11 | 41% | -0.19 | [-1.12, +0.78] | 0.65 |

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

### VST (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +625.9% | +60.6% | -48.8% | +52.4% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +494.9% | +53.1% | -48.8% | +43.6% | 1.20 | 3 | 66% | +0.03 | [-0.34, +0.47] | 0.90 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.70 | [-1.33, -0.10] | 0.03 |
| MACD > signal | +92.6% | +17.0% | -49.9% | +37.6% | 0.61 | 47 | 52% | -0.56 | [-1.18, +0.16] | 0.09 |
| RSI 30/70 | +183.3% | +28.2% | -27.3% | +25.1% | 1.11 | 2 | 12% | -0.06 | [-0.96, +0.80] | 0.89 |
| Trailing stop 20% | +259.1% | +35.7% | -56.3% | +44.2% | 0.92 | 9 | 85% | -0.25 | [-0.72, +0.21] | 0.26 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.01 | [-0.73, +0.85] | 0.99 |

### DELL (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1020.0% | +78.1% | -59.6% | +60.2% | 1.25 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +439.0% | +49.5% | -52.7% | +53.7% | 1.01 | 3 | 71% | -0.24 | [-0.69, +0.18] | 0.29 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.23, +0.84] | 0.28 |
| MACD > signal | +194.1% | +29.4% | -57.7% | +44.1% | 0.79 | 45 | 53% | -0.46 | [-1.12, +0.18] | 0.18 |
| RSI 30/70 | +153.5% | +24.9% | -25.6% | +29.4% | 0.90 | 4 | 19% | -0.35 | [-1.29, +0.53] | 0.47 |
| Trailing stop 20% | +1078.2% | +80.2% | -55.9% | +51.1% | 1.40 | 7 | 79% | +0.15 | [-0.27, +0.64] | 0.48 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.18 | [-0.84, +0.45] | 0.59 |

### TSM (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +465.3% | +51.2% | -36.8% | +40.6% | 1.22 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.51 | [-1.00, -0.12] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.26 | [-0.79, +0.27] | 0.37 |
| MACD > signal | +116.8% | +20.3% | -32.1% | +28.7% | 0.79 | 46 | 50% | -0.43 | [-1.02, +0.19] | 0.16 |
| RSI 30/70 | +49.8% | +10.1% | -23.0% | +19.7% | 0.59 | 3 | 14% | -0.63 | [-1.45, +0.25] | 0.14 |
| Trailing stop 20% | +343.5% | +42.7% | -30.6% | +36.8% | 1.15 | 5 | 90% | -0.07 | [-0.46, +0.30] | 0.70 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.57 | [-1.34, +0.14] | 0.14 |

### BE (2022-10-07 to 2026-12-21)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1103.5% | +81.2% | -66.5% | +91.7% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +501.0% | +53.5% | -67.6% | +76.3% | 0.94 | 5 | 62% | -0.15 | [-0.77, +0.41] | 0.61 |
| Close > 50-day SMA | +367.9% | +44.6% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.23 | [-0.77, +0.28] | 0.39 |
| MACD > signal | +119.4% | +20.6% | -60.0% | +66.3% | 0.59 | 43 | 52% | -0.49 | [-1.27, +0.14] | 0.16 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.40 | [-1.31, +0.40] | 0.35 |
| Trailing stop 20% | +192.1% | +29.2% | -60.6% | +74.9% | 0.70 | 19 | 62% | -0.39 | [-0.88, +0.10] | 0.13 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.08, +0.34] | 0.35 |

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

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.527 | 0.766 | 0.48 | 0.25 | 1.126 | 1.092 |
| Logistic regression | 0.498 | 0.527 | 0.921 | 0.478 | 0.258 | 0.791 | 1.092 |
| Gradient boosting | 0.476 | 0.527 | 0.992 | 0.49 | 0.271 | 0.549 | 1.092 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.3 | 0.0 |  |  |
| Ridge regression | 428.5 | -0.0196 | 0.496 | 0.835 |
| Gradient boosting | 434.4 | -0.048 | 0.478 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.4%
  P(up) | Gradient boosting        50.3%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -0.33%
  80% range low                    -8.39%
  80% range high                   +8.44%
  daily volatility                 +6.58%
```

Best out-of-sample AUC **0.490**; smallest p-value against a naive baseline 0.835, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.511 | 0.251 | 0.295 | 0.296 |
| Logistic regression | 0.498 | 0.511 | 0.739 | 0.504 | 0.259 | 0.259 | 0.296 |
| Gradient boosting | 0.5 | 0.511 | 0.71 | 0.487 | 0.271 | 0.196 | 0.296 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.3 | 0.0 |  |  |
| Ridge regression | 319.6 | -0.0208 | 0.487 | 0.733 |
| Gradient boosting | 322.9 | -0.0418 | 0.525 | 0.794 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.4%
  P(up) | Gradient boosting        50.5%
  P(up) | historical base rate     53.5%
  expected return (ridge)          -1.12%
  80% range low                    -11.01%
  80% range high                   +9.87%
  daily volatility                 +8.22%
```

Best out-of-sample AUC **0.504**; smallest p-value against a naive baseline 0.710, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.464 | 0.249 | 0.906 | 0.906 |
| Logistic regression | 0.533 | 0.538 | 0.618 | 0.553 | 0.251 | 0.981 | 0.906 |
| Gradient boosting | 0.533 | 0.538 | 0.618 | 0.551 | 0.258 | 0.7 | 0.906 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 496.7 | 0.0 |  |  |
| Ridge regression | 500.9 | -0.0168 | 0.544 | 0.813 |
| Gradient boosting | 511.1 | -0.0588 | 0.493 | 0.993 |

Forecast for the next session:

```
  P(up) | Logistic regression      33.6%
  P(up) | Gradient boosting        18.7%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -0.98%
  80% range low                    -9.08%
  80% range high                   +7.85%
  daily volatility                 +6.66%
```

Best out-of-sample AUC **0.553**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.499 | 0.251 | 0.955 | 0.955 |
| Logistic regression | 0.525 | 0.511 | 0.261 | 0.531 | 0.254 | 0.131 | 0.955 |
| Gradient boosting | 0.513 | 0.511 | 0.483 | 0.525 | 0.264 | 0.121 | 0.955 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.4 | 0.0 |  |  |
| Ridge regression | 210.0 | -0.0249 | 0.505 | 0.97 |
| Gradient boosting | 213.8 | -0.0627 | 0.515 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.3%
  P(up) | Gradient boosting        46.3%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -0.10%
  80% range low                    -3.67%
  80% range high                   +3.60%
  daily volatility                 +2.84%
```

Best out-of-sample AUC **0.531**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.471 | 0.25 |  | 0.054 |
| Logistic regression | 0.522 | 0.513 | 0.351 | 0.541 | 0.25 | -0.06 | 0.054 |
| Gradient boosting | 0.513 | 0.513 | 0.517 | 0.525 | 0.263 | -0.021 | 0.054 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 361.6 | 0.0 |  |  |
| Ridge regression | 363.1 | -0.0082 | 0.513 | 0.721 |
| Gradient boosting | 371.2 | -0.0539 | 0.527 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        58.4%
  P(up) | historical base rate     49.0%
  expected return (ridge)          +0.01%
  80% range low                    -4.51%
  80% range high                   +4.74%
  daily volatility                 +3.61%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.463 | 0.251 | 0.234 | 0.235 |
| Logistic regression | 0.525 | 0.522 | 0.449 | 0.529 | 0.254 | 0.547 | 0.235 |
| Gradient boosting | 0.544 | 0.522 | 0.163 | 0.542 | 0.258 | 0.232 | 0.235 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.3 | 0.0 |  |  |
| Ridge regression | 257.5 | -0.0098 | 0.524 | 0.696 |
| Gradient boosting | 264.1 | -0.0617 | 0.515 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.7%
  P(up) | Gradient boosting        66.1%
  P(up) | historical base rate     54.3%
  expected return (ridge)          -0.27%
  80% range low                    -4.96%
  80% range high                   +4.66%
  daily volatility                 +3.76%
```

Best out-of-sample AUC **0.542**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.517 | 0.473 | 0.25 | 0.674 | 0.675 |
| Logistic regression | 0.511 | 0.502 | 0.351 | 0.502 | 0.254 | 0.704 | 0.675 |
| Gradient boosting | 0.513 | 0.502 | 0.32 | 0.529 | 0.263 | 0.502 | 0.675 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.8 | 0.0 |  |  |
| Ridge regression | 378.8 | -0.0266 | 0.504 | 0.962 |
| Gradient boosting | 380.3 | -0.0346 | 0.52 | 0.948 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.0%
  P(up) | Gradient boosting        44.4%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +0.01%
  80% range low                    -5.73%
  80% range high                   +6.08%
  daily volatility                 +4.60%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.445 | 0.25 | 0.659 | 0.659 |
| Logistic regression | 0.535 | 0.516 | 0.209 | 0.544 | 0.251 | 1.006 | 0.659 |
| Gradient boosting | 0.509 | 0.516 | 0.65 | 0.52 | 0.266 | 0.335 | 0.659 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.5 | -0.0238 | 0.536 | 0.926 |
| Gradient boosting | 226.4 | -0.1092 | 0.513 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      45.6%
  P(up) | Gradient boosting        65.4%
  P(up) | historical base rate     51.6%
  expected return (ridge)          -0.24%
  80% range low                    -3.06%
  80% range high                   +2.65%
  daily volatility                 +2.23%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.482 | 0.249 | 0.491 | 0.491 |
| Logistic regression | 0.544 | 0.538 | 0.416 | 0.502 | 0.252 | 0.76 | 0.491 |
| Gradient boosting | 0.515 | 0.538 | 0.876 | 0.527 | 0.259 | 0.507 | 0.491 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.6 | 0.0 |  |  |
| Ridge regression | 261.8 | -0.017 | 0.529 | 0.883 |
| Gradient boosting | 261.9 | -0.0182 | 0.52 | 0.852 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.1%
  P(up) | Gradient boosting        72.1%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.59%
  80% range low                    -4.01%
  80% range high                   +2.95%
  daily volatility                 +2.73%
```

Best out-of-sample AUC **0.527**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 235 unseen days (2026-01-14 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.54 | 0.54 | 0.527 | 0.456 | 0.249 | 0.751 | 0.752 |
| Logistic regression | 0.502 | 0.54 | 0.893 | 0.507 | 0.258 | 0.387 | 0.752 |
| Gradient boosting | 0.54 | 0.54 | 0.527 | 0.53 | 0.268 | 1.197 | 0.752 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.0 | 0.0 |  |  |
| Ridge regression | 360.1 | -0.0588 | 0.536 | 0.911 |
| Gradient boosting | 364.9 | -0.087 | 0.519 | 0.946 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.5%
  P(up) | Gradient boosting        57.4%
  P(up) | historical base rate     54.6%
  expected return (ridge)          -0.95%
  80% range low                    -6.82%
  80% range high                   +5.30%
  daily volatility                 +4.77%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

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
| Gradient boosting | 361.2 | -0.052 | 0.511 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      45.0%
  P(up) | Gradient boosting        44.1%
  P(up) | historical base rate     52.1%
  expected return (ridge)          -0.44%
  80% range low                    -5.17%
  80% range high                   +4.52%
  daily volatility                 +3.80%
```

Best out-of-sample AUC **0.489**; smallest p-value against a naive baseline 0.896, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.482 | 0.251 | 0.456 | 0.456 |
| Logistic regression | 0.489 | 0.511 | 0.857 | 0.491 | 0.259 | 0.815 | 0.456 |
| Gradient boosting | 0.533 | 0.511 | 0.163 | 0.545 | 0.264 | 1.156 | 0.456 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.5 | 0.0 |  |  |
| Ridge regression | 390.8 | -0.0171 | 0.493 | 0.778 |
| Gradient boosting | 398.7 | -0.0588 | 0.509 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.5%
  P(up) | Gradient boosting        60.6%
  P(up) | historical base rate     53.2%
  expected return (ridge)          -0.36%
  80% range low                    -4.96%
  80% range high                   +4.45%
  daily volatility                 +3.68%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.466 | 0.25 | 1.05 | 1.05 |
| Logistic regression | 0.48 | 0.516 | 0.96 | 0.51 | 0.255 | -0.314 | 1.05 |
| Gradient boosting | 0.511 | 0.516 | 0.618 | 0.509 | 0.267 | 0.257 | 1.05 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 430.9 | 0.0 |  |  |
| Ridge regression | 437.6 | -0.0312 | 0.484 | 0.981 |
| Gradient boosting | 447.2 | -0.0768 | 0.518 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.3%
  P(up) | Gradient boosting        32.9%
  P(up) | historical base rate     52.0%
  expected return (ridge)          -0.18%
  80% range low                    -9.31%
  80% range high                   +9.88%
  daily volatility                 +7.49%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.525 | 0.517 | 0.471 | 0.25 | 0.93 | 0.931 |
| Logistic regression | 0.54 | 0.525 | 0.261 | 0.525 | 0.252 | 0.806 | 0.931 |
| Gradient boosting | 0.524 | 0.525 | 0.551 | 0.524 | 0.26 | 1.166 | 0.931 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.6 | 0.0 |  |  |
| Ridge regression | 277.8 | -0.0015 | 0.511 | 0.523 |
| Gradient boosting | 284.8 | -0.0524 | 0.495 | 0.965 |

Forecast for the next session:

```
  P(up) | Logistic regression      39.2%
  P(up) | Gradient boosting        35.7%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -0.60%
  80% range low                    -6.72%
  80% range high                   +5.93%
  daily volatility                 +4.96%
```

Best out-of-sample AUC **0.525**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-10 to 2026-12-18).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.484 | 0.515 | 0.932 | 0.473 | 0.251 | 0.131 | 1.785 |
| Logistic regression | 0.478 | 0.515 | 0.96 | 0.47 | 0.265 | 1.014 | 1.785 |
| Gradient boosting | 0.52 | 0.515 | 0.416 | 0.484 | 0.267 | 1.587 | 1.785 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.3 | 0.0 |  |  |
| Ridge regression | 689.0 | -0.0504 | 0.471 | 0.998 |
| Gradient boosting | 688.2 | -0.048 | 0.476 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.5%
  P(up) | Gradient boosting        52.2%
  P(up) | historical base rate     49.5%
  expected return (ridge)          +0.62%
  80% range low                    -10.07%
  80% range high                   +12.58%
  daily volatility                 +8.76%
```

Best out-of-sample AUC **0.484**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.77 | True | 92.78 | +39.2% | +16.9% | +17.5% | -6.2% | 26.3 | 91.18 | 97.27 | 87.98 | -3.5% | 109 | 9939.0 | 349.0 |  |
| V | 2 | +0.72 | True | 432.70 | +17.2% | +32.2% | +22.7% | -1.6% | 25.3 | 427.41 | 440.6 | 410.95 | -3.9% | 23 | 9830.0 | 379.0 |  |
| AMD | 3 | +0.71 | True | 504.94 | +143.3% | -2.9% | +95.9% | -22.2% | 28.6 | 491.97 | 513.87 | 421.03 | -14.4% | 14 | 6888.0 | 993.0 |  |
| LLY | 4 | +0.70 | True | 1314.47 | +28.6% | +19.0% | +30.2% | -8.9% | 25.8 | 1279.75 | 1431.4 | 1210.32 | -5.4% | 7 | 8958.0 | 486.0 |  |
| AAPL | 5 | +0.64 | True | 342.01 | +28.7% | +16.4% | +22.2% | -4.6% | 32.3 | 334.64 | 359.26 | 319.89 | -4.4% | 29 | 9704.0 | 428.0 |  |
| PG | 6 | +0.58 | True | 173.06 | +18.7% | +16.3% | +20.5% | -2.3% | 23.3 | 167.25 | 177.43 | 161.74 | -3.3% | 59 | 9868.0 | 325.0 |  |
| JNJ | 7 | +0.46 | True | 254.43 | +30.3% | +7.5% | +25.9% | -10.5% | 22.6 | 248.61 | 277.01 | 236.96 | -4.7% | 40 | 9944.0 | 466.0 |  |
| MSFT | 8 | +0.45 | True | 458.76 | +3.8% | +23.2% | +33.0% | -17.3% | 19.0 | 443.43 | 497.12 | 412.78 | -6.9% | 22 | 9756.0 | 674.0 |  |
| COST | 9 | +0.43 | True | 1030.56 | +28.3% | +11.0% | +20.2% | -6.7% | 41.1 | 1029.56 | 1107.25 | 991.02 | -3.7% | 9 | 9266.0 | 347.0 |  |
| AMT | 10 | +0.34 | True | 199.07 | +8.2% | +12.2% | +31.0% | +0.0% | 28.5 | 188.22 | 199.47 | 179.95 | -4.4% | 53 | 9976.0 | 439.0 |  |
| LIN | 11 | +0.33 | True | 500.50 | +23.0% | -1.7% | +17.9% | -7.9% | 25.6 | 491.43 | 532.04 | 473.3 | -3.7% | 20 | 9829.0 | 363.0 |  |
| AMZN | 12 | +0.31 | True | 269.62 | +13.5% | +15.2% | +35.7% | -5.1% | 24.7 | 256.74 | 270.16 | 240.29 | -6.4% | 38 | 9756.0 | 625.0 |  |
| AVGO | 13 | +0.07 | True | 399.79 | +5.9% | +5.6% | +63.4% | -16.5% | 13.0 | 336.73 | 400.59 | 299.81 | -11.0% | 27 | 9092.0 | 997.0 |  |
| GE | 14 | +0.01 | True | 349.22 | +6.3% | -1.8% | +35.4% | -8.3% | 37.4 | 333.32 | 349.92 | 313.27 | -6.0% | 30 | 9999.0 | 602.0 |  |
| IBM | 15 | -0.09 | True | 281.44 | -23.4% | +7.7% | +34.6% | -13.3% | 21.2 | 263.72 | 286.76 | 244.52 | -7.3% | 37 | 9758.0 | 710.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 115 trading days of history, needs 252); SPCX (only 133 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.6 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.2 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.4 | 2.1 | 0.1 | 5.6 | 6.3 | 4.7 | 0.1 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.6 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.3 | 4.2 | 3.6 | 2.1 | 4.3 | 4.8 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.6 | 3.9 | 4.6 | 4.7 | 0.7 |
| ETN | 4.5 | 4.1 | 2.4 | 2.0 | 5.3 | 7.0 | 4.7 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.4 | 0.1 | 4.5 | 5.9 | 4.7 | 0.1 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.7 | 2.2 | 4.3 | 4.8 | 6.6 |
| IBM | 4.5 | 3.7 | 5.0 | 2.5 | 1.0 | 1.6 | 4.8 | 3.0 |
| GEV | 4.5 | 3.4 | 2.3 | 1.9 | 5.8 | 6.4 | 4.7 | 2.2 |
| CEG | 4.5 | 3.7 | 2.7 | 1.3 | 4.2 | 5.3 | 4.7 | 1.6 |
| VST | 4.5 | 3.5 | 2.4 | 0.1 | 4.9 | 5.8 | 4.7 | 0.1 |
| DELL | 4.5 | 2.2 | 1.5 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 3.9 | 2.0 | 0.0 | 5.8 | 7.5 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.5 | 6.5 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.4 | 8.1 | 1.3 | 3.9 | 4.9 | 9.5 |
| XOM | 4.5 | 6.4 | 0.0 | 17.7 | -0.5 | -0.9 | -0.0 | 20.7 |
| UNH | 4.5 | 5.0 | 6.9 | 3.6 | 0.5 | 1.4 | 4.8 | 4.2 |
| COST | 4.5 | 8.3 | 21.4 | 17.9 | -0.7 | -1.1 | 5.2 | 21.0 |
| TLT | 4.5 | 12.9 | 21.5 | 30.0 | 0.1 | 0.9 | 5.5 | 18.0 |
| GLD | 4.5 | 6.0 | 5.0 | 4.8 | 1.8 | 4.1 | 4.8 | 5.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.81 | 12.5% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.84 | 7.5% | TSM |
| Risk parity | 14.6% | 2.37 | 20.96 | 5.5% | TLT |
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

Across 19,146 stock-days (18 watchlist stocks, 2021-12-23 to 2026-12-21), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 837 | -5.3% | +0.31% | 50% |
| down 1-3% | 2940 | -1.7% | +0.05% | 51% |
| within 1% | 10966 | +0.0% | +0.02% | 51% |
| up 1-3% | 3419 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-21 to 2026-12-18 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +46.2% a year (worst drawdown -38.8%) against +48.3% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.02 (95% block-bootstrap CI [-0.24, +0.15]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +48.3% | 34.7% | 1.31 | -40.9% |
| Board on the pre-market price | +46.2% | 34.0% | 1.29 | -38.8% |
| Equal-weight watchlist | +44.0% | 35.7% | 1.20 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
