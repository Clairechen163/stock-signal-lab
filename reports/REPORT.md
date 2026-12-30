# stocklab report
Generated 2026-12-30 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-29 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 273.99 | -0.0% | +7.8% | 1/18 | 0/15 | 261.45 | 274.76 | 248.31 | buy rank 1/18; +9% vs 200-day average; no sell warnings |
| AMD | BUY | 476.95 | -1.5% | +12.3% | 2/18 | 2/15 | 459.27 | 513.87 | 397.63 | buy rank 2/18; +3% vs 200-day average; below 50-day, 20%+ off high |
| IBM | BUY | 284.51 | +1.0% | +14.7% | 3/18 | 1/15 | 274.03 | 286.76 | 258.10 | buy rank 3/18; +17% vs 200-day average; distribution days |
| TSLA | BUY | 384.24 | -0.4% | -3.9% | 6/18 | 0/15 | 384.03 | 425.61 | 353.06 | buy rank 6/18; +1% vs 200-day average; no sell warnings |
| SPCX | WATCH* | 154.50 | +0.0% | +15.7% | 5/18 | 2/10 | 145.22 | 155.46 | 131.68 | +9% vs 50-day average; distribution days, 20%+ off high (provisional: 138 days of history) |
| CEG | WATCH | 278.82 | +1.4% | +17.1% | 7/18 | 4/15 | 257.96 | 282.22 | 237.83 | +3% vs 200-day average; death cross, distribution days, 20%+ off high |
| VST | AVOID | 146.81 | -0.8% | +19.9% | 10/18 | 5/15 |  |  |  | -0% vs 200-day average; below 200-day, death cross, distribution days |
| BE | AVOID | 208.51 | -2.6% | +27.9% | 12/18 | 5/15 |  |  |  | -9% vs 200-day average; below 200-day, death cross, 20%+ off high |
| DELL | REDUCE | 357.18 | -0.1% | +12.7% | 4/18 | 7/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSM | REDUCE | 342.59 | -1.6% | -2.7% | 8/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 333.16 | -0.9% | +2.2% | 9/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 281.75 | -1.4% | +3.5% | 11/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 809.29 | -0.8% | +10.1% | 13/18 | 6/15 |  |  |  | -14% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 159.62 | -1.4% | +13.6% | 14/18 | 7/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | REDUCE | 140.11 | -1.2% | -6.7% | 15/18 | 7/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike |
| FSLR | REDUCE | 149.60 | -0.2% | -0.1% | 16/18 | 7/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 197.75 | -5.3% | -4.4% | 18/18 | 7/15 |  |  |  | -26% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| SKHY | SELL* | 117.32 | -3.4% | -1.8% | 17/18 | 6/10 |  |  |  | -11% vs 50-day average; below 50-day, MACD bearish, distribution days, 20%+ off high, below chandelier stop (provisional: 120 days of history) |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-25 to 2026-12-29): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +49.3% | 33.5% | 1.36 | -38.6% | 99% | 6.6 |
| Equal-weight watchlist | +41.9% | 35.2% | 1.17 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +12.1% | 17.4% | 0.75 | -22.1% |  |  |

Sharpe difference vs equal weight: +0.19, 95% block-bootstrap CI [-0.22, +0.59].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 232 | 53 | +1.0% | 53% | 0.34 |
| HOLD | 115 | 38 | -0.0% | 45% | 0.98 |
| WATCH | 186 | 52 | +0.8% | 42% | 0.62 |
| AVOID | 39 | 23 | +0.2% | 43% | 0.92 |
| REDUCE | 198 | 50 | +0.4% | 42% | 0.76 |
| SELL | 75 | 34 | +0.5% | 59% | 0.77 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 197.75 on 2026-12-29)
  RSI 45 | -59.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                268.11  (price is below, -26.2%)
    50-day SMA                 221.75  (price is below, -10.8%)
    Chandelier stop            188.08  (price is above, +5.1%)
```

```
AMD  HOLD  (score 2/15, close 476.95 on 2026-12-29)
  RSI 51 | -26.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 482.85  (price is below, -1.2%)
    200-day SMA                460.93  (price is above, +3.5%)
    Chandelier stop            423.18  (price is above, +12.7%)
```

```
NVDA  REDUCE  (score 7/15, close 140.11 on 2026-12-29)
  RSI 46 | -41.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                197.16  (price is below, -28.9%)
    50-day SMA                 164.04  (price is below, -14.6%)
    Chandelier stop            135.79  (price is above, +3.2%)
```

```
MRVL  REDUCE  (score 7/15, close 159.62 on 2026-12-29)
  RSI 49 | -49.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                197.51  (price is below, -19.2%)
    50-day SMA                 168.82  (price is below, -5.5%)
    Chandelier stop            144.87  (price is above, +10.2%)
```

```
GOOG  REDUCE  (score 7/15, close 281.75 on 2026-12-29)
  RSI 50 | -29.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                330.71  (price is below, -14.8%)
    50-day SMA                 287.13  (price is below, -1.9%)
    Chandelier stop            272.82  (price is above, +3.3%)
```

```
FSLR  REDUCE  (score 7/15, close 149.60 on 2026-12-29)
  RSI 47 | -53.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                202.92  (price is below, -26.3%)
    50-day SMA                 160.91  (price is below, -7.0%)
    Chandelier stop            136.93  (price is above, +9.3%)
```

```
SKHY  EXIT  (score 6/10, close 117.32 on 2026-12-29)
  RSI 43 | -40.9% from high since listing
  Only 120 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 131.52  (price is below, -10.8%)
    Chandelier stop            117.74  (price is below, -0.4%)
```

```
ETN  REDUCE  (score 7/15, close 333.16 on 2026-12-29)
  RSI 49 | -27.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.52  (price is below, -14.7%)
    50-day SMA                 345.92  (price is below, -3.7%)
    Chandelier stop            328.39  (price is above, +1.5%)
```

```
TSLA  HOLD  (score 0/15, close 384.24 on 2026-12-29)
  RSI 51 | -16.4% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            384.05  (price is above, +0.0%)
    50-day SMA                 384.03  (price is above, +0.1%)
    200-day SMA                378.84  (price is above, +1.4%)
```

```
SPCX  WATCH  (score 2/10, close 154.50 on 2026-12-29)
  RSI 61 | -26.9% from high since listing
  Only 138 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.87  (price is above, +8.9%)
    Chandelier stop            139.60  (price is above, +10.7%)
```

```
AMZN  HOLD  (score 0/15, close 273.99 on 2026-12-29)
  RSI 63 | -3.5% from 52-week high
  Triggered: none
  Levels to watch:
    50-day SMA                 258.56  (price is above, +6.0%)
    Chandelier stop            255.89  (price is above, +7.1%)
    200-day SMA                251.54  (price is above, +8.9%)
```

```
IBM  HOLD  (score 1/15, close 284.51 on 2026-12-29)
  RSI 65 | -12.4% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    Chandelier stop            266.43  (price is above, +6.8%)
    50-day SMA                 255.94  (price is above, +11.2%)
    200-day SMA                243.88  (price is above, +16.7%)
```

```
GEV  REDUCE  (score 6/15, close 809.29 on 2026-12-29)
  RSI 54 | -31.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.51  (price is below, -14.2%)
    50-day SMA                 798.80  (price is above, +1.3%)
    Chandelier stop            765.21  (price is above, +5.8%)
```

```
CEG  WATCH  (score 4/15, close 278.82 on 2026-12-29)
  RSI 60 | -23.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                271.54  (price is above, +2.7%)
    50-day SMA                 257.88  (price is above, +8.1%)
    Chandelier stop            253.32  (price is above, +10.1%)
```

```
VST  WATCH  (score 5/15, close 146.81 on 2026-12-29)
  RSI 62 | -18.0% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    200-day SMA                146.89  (price is below, -0.1%)
    Chandelier stop            135.42  (price is above, +8.4%)
    50-day SMA                 134.16  (price is above, +9.4%)
```

```
DELL  REDUCE  (score 7/15, close 357.18 on 2026-12-29)
  RSI 52 | -39.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                373.23  (price is below, -4.3%)
    50-day SMA                 365.17  (price is below, -2.2%)
    Chandelier stop            317.15  (price is above, +12.6%)
```

```
TSM  REDUCE  (score 7/15, close 342.59 on 2026-12-29)
  RSI 45 | -29.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                399.86  (price is below, -14.3%)
    50-day SMA                 372.23  (price is below, -8.0%)
    Chandelier stop            338.25  (price is above, +1.3%)
```

```
BE  WATCH  (score 5/15, close 208.51 on 2026-12-29)
  RSI 53 | -39.7% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                229.06  (price is below, -9.0%)
    50-day SMA                 196.91  (price is above, +5.9%)
    Chandelier stop            187.97  (price is above, +10.9%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1092 | +0.58% | +0.74% | -0.16% | 0.193 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1077 | +2.94% | +2.99% | -0.05% | 0.466 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1023 | +8.81% | +9.69% | -0.88% | 0.138 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 539 | +1.05% | +0.67% | +0.38% | 0.919 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 21d | 529 | +3.07% | +2.73% | +0.34% | 0.736 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 63d | 488 | +10.54% | +8.70% | +1.84% | 0.946 | 1.000 | 34% | 36% | no edge |
| death_cross | 5d | 163 | +2.25% | +0.74% | +1.51% | 0.999 | 1.000 | 27% | 36% | no edge |
| death_cross | 21d | 156 | +6.61% | +2.88% | +3.73% | 1.000 | 1.000 | 27% | 36% | no edge |
| death_cross | 63d | 142 | +18.16% | +9.09% | +9.06% | 1.000 | 1.000 | 27% | 36% | no edge |
| rsi_divergence | 5d | 504 | +0.45% | +0.81% | -0.36% | 0.096 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.11% | +3.33% | -0.22% | 0.371 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 490 | +10.71% | +11.01% | -0.30% | 0.408 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.79% | +1.04% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 647 | +3.64% | +3.26% | +0.38% | 0.780 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 627 | +10.15% | +10.87% | -0.72% | 0.245 | 1.000 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1637 | +1.05% | +0.76% | +0.29% | 0.970 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1613 | +3.70% | +3.12% | +0.58% | 0.961 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1532 | +10.95% | +10.28% | +0.67% | 0.833 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1050 | +0.86% | +0.76% | +0.10% | 0.684 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1043 | +2.22% | +3.14% | -0.93% | 0.010 | 0.330 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 997 | +9.48% | +10.38% | -0.90% | 0.149 | 1.000 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 763 | +1.34% | +0.74% | +0.60% | 0.993 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 756 | +3.58% | +2.98% | +0.59% | 0.884 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 679 | +12.21% | +9.61% | +2.60% | 0.991 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 412 | +2.28% | +0.89% | +1.38% | 1.000 | 1.000 | 47% | 36% | no edge |
| drawdown_20 | 21d | 406 | +4.39% | +3.69% | +0.70% | 0.815 | 1.000 | 47% | 36% | no edge |
| drawdown_20 | 63d | 383 | +14.63% | +12.33% | +2.30% | 0.904 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 5d | 361 | +1.08% | +0.80% | +0.29% | 0.800 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 356 | +2.91% | +3.29% | -0.37% | 0.309 | 1.000 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.75% | -0.01% | 0.509 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1367 | +1.12% | +0.76% | +0.36% | 0.977 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1345 | +3.87% | +3.11% | +0.75% | 0.978 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1278 | +11.86% | +10.28% | +1.58% | 0.978 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 120 trading days of history, needs 452); SPCX (only 138 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +37.6% | +17.5% | -63.2% | +99.2% | 0.66 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.2% | -74.0% | +89.1% | -0.25 | 3 | 74% | -0.91 | [-1.78, -0.23] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.6% | -66.4% | +68.0% | 0.29 | 11 | 49% | -0.37 | [-1.42, +0.60] | 0.48 |
| MACD > signal | +26.9% | +12.8% | -70.4% | +69.5% | 0.52 | 23 | 52% | -0.14 | [-1.31, +0.93] | 0.78 |
| RSI 30/70 | +1.4% | +0.7% | -50.3% | +48.0% | 0.25 | 1 | 22% | -0.41 | [-1.79, +1.01] | 0.58 |
| Trailing stop 20% | -27.6% | -15.1% | -69.1% | +70.1% | 0.12 | 10 | 53% | -0.54 | [-1.66, +0.42] | 0.31 |
| Volume breakout | +91.8% | +39.0% | -55.7% | +61.1% | 0.84 | 4 | 39% | +0.18 | [-0.95, +1.23] | 0.78 |

### AMD (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +722.5% | +65.4% | -63.0% | +59.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +347.1% | +43.0% | -39.1% | +51.4% | 0.95 | 1 | 68% | -0.19 | [-0.70, +0.25] | 0.45 |
| Close > 50-day SMA | +136.2% | +22.8% | -53.5% | +44.1% | 0.68 | 39 | 54% | -0.46 | [-1.07, +0.03] | 0.09 |
| MACD > signal | +278.3% | +37.4% | -42.4% | +42.4% | 0.96 | 41 | 52% | -0.18 | [-0.77, +0.35] | 0.54 |
| RSI 30/70 | +62.2% | +12.2% | -54.7% | +35.0% | 0.50 | 3 | 35% | -0.64 | [-1.57, +0.22] | 0.17 |
| Trailing stop 20% | +213.4% | +31.4% | -58.9% | +51.2% | 0.79 | 11 | 73% | -0.35 | [-0.86, +0.11] | 0.13 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.34 | [-1.00, +0.34] | 0.33 |

### NVDA (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1084.1% | +80.5% | -50.1% | +52.0% | 1.39 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.25 | [-0.74, +0.18] | 0.27 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.28 | [-0.92, +0.42] | 0.39 |
| MACD > signal | +118.7% | +20.5% | -54.6% | +34.2% | 0.71 | 41 | 51% | -0.68 | [-1.42, +0.02] | 0.07 |
| RSI 30/70 | +3.7% | +0.9% | -36.3% | +23.7% | 0.15 | 1 | 6% | -1.24 | [-2.19, -0.30] | 0.01 |
| Trailing stop 20% | +885.6% | +72.7% | -36.6% | +44.3% | 1.45 | 7 | 89% | +0.06 | [-0.38, +0.54] | 0.80 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.23 | [-1.19, +0.59] | 0.61 |

### MRVL (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +327.1% | +41.4% | -61.3% | +68.5% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.40 | [-0.85, -0.00] | 0.06 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.36 | [-1.00, +0.22] | 0.22 |
| MACD > signal | +185.6% | +28.5% | -62.5% | +50.7% | 0.74 | 42 | 52% | -0.10 | [-0.82, +0.62] | 0.78 |
| RSI 30/70 | +66.2% | +12.9% | -32.1% | +33.4% | 0.53 | 2 | 22% | -0.31 | [-1.15, +0.56] | 0.47 |
| Trailing stop 20% | +143.2% | +23.7% | -53.3% | +57.3% | 0.65 | 14 | 76% | -0.19 | [-0.72, +0.28] | 0.45 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.32 | [-1.20, +0.48] | 0.46 |

### GOOG (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +182.3% | +28.1% | -35.0% | +31.9% | 0.94 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.04 | [-0.47, +0.53] | 0.86 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.19 | [-0.87, +0.46] | 0.60 |
| MACD > signal | +21.5% | +4.8% | -27.2% | +22.2% | 0.32 | 44 | 51% | -0.62 | [-1.30, +0.07] | 0.09 |
| RSI 30/70 | +49.2% | +10.0% | -19.5% | +17.7% | 0.63 | 4 | 25% | -0.31 | [-1.25, +0.64] | 0.51 |
| Trailing stop 20% | +62.8% | +12.4% | -40.4% | +29.2% | 0.55 | 6 | 89% | -0.39 | [-0.85, +0.00] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.05 | [-0.78, +0.85] | 0.93 |

### FSLR (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +26.4% | +5.8% | -60.0% | +55.3% | 0.37 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +18.9% | +4.2% | -51.1% | +41.1% | 0.30 | 4 | 56% | -0.07 | [-0.69, +0.54] | 0.79 |
| Close > 50-day SMA | +40.6% | +8.5% | -46.8% | +39.7% | 0.40 | 28 | 47% | +0.03 | [-0.59, +0.62] | 0.92 |
| MACD > signal | -60.5% | -19.9% | -74.1% | +41.0% | -0.34 | 48 | 51% | -0.71 | [-1.39, -0.11] | 0.03 |
| RSI 30/70 | +28.0% | +6.1% | -42.8% | +31.4% | 0.34 | 2 | 30% | -0.04 | [-0.99, +0.72] | 0.94 |
| Trailing stop 20% | +6.5% | +1.5% | -57.9% | +44.8% | 0.25 | 12 | 66% | -0.12 | [-0.68, +0.39] | 0.64 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.37 | [-1.23, +0.48] | 0.41 |

### ETN (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +155.7% | +25.1% | -34.5% | +34.7% | 0.82 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.36 | [-0.79, +0.01] | 0.07 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.33 | [-0.95, +0.30] | 0.32 |
| MACD > signal | +27.4% | +6.0% | -31.4% | +22.7% | 0.37 | 48 | 51% | -0.45 | [-1.15, +0.30] | 0.21 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.46 | [-1.43, +0.67] | 0.35 |
| Trailing stop 20% | +184.1% | +28.3% | -23.6% | +30.4% | 0.97 | 2 | 92% | +0.15 | [-0.10, +0.47] | 0.27 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.47 | [-1.33, +0.37] | 0.25 |

### TSLA (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +75.1% | +14.3% | -53.8% | +58.3% | 0.52 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -31.2% | -8.5% | -62.9% | +40.6% | -0.02 | 4 | 49% | -0.54 | [-1.39, +0.23] | 0.19 |
| Close > 50-day SMA | +36.4% | +7.7% | -41.1% | +38.9% | 0.39 | 43 | 53% | -0.13 | [-0.92, +0.67] | 0.75 |
| MACD > signal | +335.2% | +42.1% | -40.7% | +41.1% | 1.06 | 42 | 51% | +0.54 | [-0.14, +1.26] | 0.14 |
| RSI 30/70 | +51.7% | +10.5% | -52.7% | +41.2% | 0.45 | 4 | 45% | -0.07 | [-0.79, +0.62] | 0.83 |
| Trailing stop 20% | +36.5% | +7.7% | -47.9% | +46.2% | 0.39 | 11 | 73% | -0.13 | [-0.73, +0.50] | 0.68 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.08 | [-1.01, +0.86] | 0.86 |

### AMZN (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +140.7% | +23.3% | -32.2% | +33.7% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +40.9% | +8.5% | -41.4% | +28.4% | 0.43 | 2 | 77% | -0.36 | [-0.96, +0.24] | 0.24 |
| Close > 50-day SMA | +22.0% | +4.9% | -47.1% | +23.4% | 0.32 | 37 | 64% | -0.47 | [-1.18, +0.25] | 0.19 |
| MACD > signal | +1.7% | +0.4% | -27.4% | +23.0% | 0.13 | 51 | 51% | -0.66 | [-1.35, +0.11] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.05 | [-0.73, +0.74] | 0.90 |
| Trailing stop 20% | +93.8% | +17.1% | -29.6% | +30.1% | 0.68 | 3 | 88% | -0.11 | [-0.45, +0.22] | 0.48 |
| Volume breakout | +3.7% | +0.9% | -38.8% | +19.2% | 0.14 | 12 | 46% | -0.65 | [-1.54, +0.17] | 0.14 |

### IBM (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +171.4% | +26.9% | -37.5% | +32.0% | 0.91 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +75.3% | +14.3% | -28.7% | +22.8% | 0.70 | 2 | 72% | -0.21 | [-0.89, +0.43] | 0.55 |
| Close > 50-day SMA | +67.7% | +13.1% | -43.2% | +26.0% | 0.61 | 28 | 62% | -0.30 | [-0.77, +0.26] | 0.26 |
| MACD > signal | +154.5% | +25.0% | -43.1% | +24.6% | 1.03 | 29 | 52% | +0.12 | [-0.45, +0.87] | 0.72 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.43 | [-0.64, +1.35] | 0.39 |
| Trailing stop 20% | +106.1% | +18.9% | -45.9% | +30.8% | 0.72 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.09 |
| Volume breakout | +62.6% | +12.3% | -31.5% | +17.7% | 0.74 | 11 | 42% | -0.17 | [-1.13, +0.79] | 0.71 |

### GEV (2025-01-13 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +112.5% | +47.0% | -41.7% | +56.6% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +54.1% | -38.3% | +53.0% | 1.08 | 1 | 91% | +0.12 | [-0.22, +0.48] | 0.47 |
| Close > 50-day SMA | +76.2% | +33.6% | -34.6% | +42.5% | 0.90 | 16 | 60% | -0.07 | [-0.72, +0.58] | 0.84 |
| MACD > signal | +37.5% | +17.7% | -39.5% | +41.7% | 0.60 | 18 | 48% | -0.36 | [-1.25, +0.49] | 0.39 |
| RSI 30/70 | +26.0% | +12.5% | -41.7% | +37.4% | 0.50 | 1 | 36% | -0.46 | [-1.60, +0.62] | 0.41 |
| Trailing stop 20% | +41.9% | +19.6% | -47.5% | +48.5% | 0.61 | 5 | 83% | -0.35 | [-0.95, +0.18] | 0.23 |
| Volume breakout | +24.5% | +11.9% | -24.6% | +32.4% | 0.51 | 3 | 33% | -0.45 | [-1.75, +0.71] | 0.44 |

### CEG (2022-11-02 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +204.8% | +30.9% | -50.7% | +49.4% | 0.79 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.8% | -50.7% | +42.8% | 0.59 | 3 | 70% | -0.20 | [-0.67, +0.23] | 0.41 |
| Close > 50-day SMA | +132.3% | +22.6% | -43.6% | +36.8% | 0.73 | 49 | 56% | -0.06 | [-0.55, +0.50] | 0.85 |
| MACD > signal | +19.9% | +4.5% | -48.1% | +36.8% | 0.30 | 43 | 49% | -0.49 | [-1.10, +0.18] | 0.14 |
| RSI 30/70 | +106.5% | +19.2% | -31.6% | +33.1% | 0.69 | 3 | 39% | -0.10 | [-0.77, +0.68] | 0.78 |
| Trailing stop 20% | +98.1% | +18.0% | -58.4% | +44.1% | 0.59 | 9 | 84% | -0.20 | [-0.62, +0.21] | 0.34 |
| Volume breakout | +84.7% | +16.0% | -31.4% | +30.2% | 0.64 | 9 | 38% | -0.15 | [-0.80, +0.57] | 0.69 |

### VST (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +605.5% | +59.5% | -48.8% | +52.4% | 1.16 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +485.4% | +52.5% | -48.8% | +43.6% | 1.19 | 3 | 65% | +0.03 | [-0.33, +0.43] | 0.85 |
| Close > 50-day SMA | +52.1% | +10.5% | -67.7% | +37.9% | 0.46 | 44 | 63% | -0.70 | [-1.36, -0.09] | 0.04 |
| MACD > signal | +90.2% | +16.6% | -49.9% | +37.6% | 0.60 | 47 | 52% | -0.55 | [-1.15, +0.17] | 0.09 |
| RSI 30/70 | +179.8% | +27.9% | -27.3% | +25.1% | 1.10 | 2 | 13% | -0.06 | [-0.96, +0.75] | 0.89 |
| Trailing stop 20% | +248.8% | +34.8% | -56.3% | +44.2% | 0.90 | 9 | 85% | -0.26 | [-0.75, +0.19] | 0.28 |
| Volume breakout | +274.7% | +37.1% | -31.2% | +31.4% | 1.17 | 9 | 43% | +0.01 | [-0.73, +0.87] | 0.98 |

### DELL (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1025.0% | +78.3% | -59.6% | +60.3% | 1.25 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +441.7% | +49.7% | -52.7% | +53.7% | 1.01 | 4 | 71% | -0.24 | [-0.66, +0.20] | 0.27 |
| Close > 50-day SMA | +1324.4% | +88.6% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.27 | [-0.26, +0.78] | 0.29 |
| MACD > signal | +195.5% | +29.5% | -57.7% | +44.2% | 0.80 | 45 | 53% | -0.46 | [-1.15, +0.21] | 0.20 |
| RSI 30/70 | +154.6% | +25.0% | -25.6% | +29.5% | 0.90 | 4 | 19% | -0.35 | [-1.26, +0.57] | 0.45 |
| Trailing stop 20% | +1076.5% | +80.2% | -55.9% | +51.0% | 1.40 | 7 | 79% | +0.15 | [-0.29, +0.59] | 0.52 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.18 | [-0.81, +0.47] | 0.58 |

### TSM (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +462.2% | +51.0% | -36.8% | +40.4% | 1.22 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.51 | [-0.98, -0.12] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.26 | [-0.78, +0.29] | 0.34 |
| MACD > signal | +120.7% | +20.8% | -32.1% | +28.6% | 0.80 | 45 | 50% | -0.42 | [-1.08, +0.22] | 0.20 |
| RSI 30/70 | +50.3% | +10.2% | -23.0% | +19.4% | 0.60 | 3 | 13% | -0.63 | [-1.50, +0.28] | 0.16 |
| Trailing stop 20% | +361.0% | +44.1% | -30.6% | +36.6% | 1.18 | 5 | 90% | -0.04 | [-0.41, +0.33] | 0.82 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.57 | [-1.33, +0.16] | 0.11 |

### BE (2022-10-14 to 2026-12-29)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1141.3% | +82.5% | -66.5% | +91.7% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +526.5% | +55.0% | -67.6% | +76.3% | 0.95 | 5 | 61% | -0.15 | [-0.76, +0.40] | 0.63 |
| Close > 50-day SMA | +363.0% | +44.2% | -49.4% | +69.6% | 0.85 | 31 | 51% | -0.24 | [-0.79, +0.28] | 0.39 |
| MACD > signal | +117.1% | +20.3% | -60.0% | +66.3% | 0.59 | 43 | 52% | -0.51 | [-1.24, +0.10] | 0.15 |
| RSI 30/70 | +150.4% | +24.5% | -61.8% | +47.0% | 0.70 | 4 | 47% | -0.40 | [-1.29, +0.44] | 0.35 |
| Trailing stop 20% | +201.3% | +30.1% | -60.6% | +74.9% | 0.71 | 19 | 62% | -0.39 | [-0.91, +0.08] | 0.13 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.15, +0.31] | 0.34 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 120 trading days of history, needs 452); SPCX (only 138 trading days of history, needs 452).

### ALAB

Walk-forward test on 245 unseen days (2026-01-07 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.526 | 0.465 | 0.25 | 0.699 | 0.699 |
| Logistic regression | 0.494 | 0.518 | 0.797 | 0.497 | 0.257 | 0.238 | 0.699 |
| Gradient boosting | 0.498 | 0.518 | 0.759 | 0.487 | 0.275 | 0.601 | 0.699 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 668.9 | 0.0 |  |  |
| Ridge regression | 680.2 | -0.034 | 0.478 | 0.858 |
| Gradient boosting | 698.5 | -0.0905 | 0.465 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.5%
  P(up) | Gradient boosting        64.8%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.12%
  80% range low                    -6.75%
  80% range high                   +9.65%
  daily volatility                 +6.32%
```

Best out-of-sample AUC **0.497**; smallest p-value against a naive baseline 0.759, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.527 | 0.711 | 0.485 | 0.25 | 0.959 | 1.087 |
| Logistic regression | 0.485 | 0.527 | 0.978 | 0.478 | 0.259 | 0.506 | 1.087 |
| Gradient boosting | 0.482 | 0.527 | 0.985 | 0.506 | 0.265 | 0.304 | 1.087 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.5 | 0.0 |  |  |
| Ridge regression | 428.8 | -0.0201 | 0.476 | 0.82 |
| Gradient boosting | 432.6 | -0.0384 | 0.487 | 0.952 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.6%
  P(up) | Gradient boosting        54.7%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.86%
  80% range low                    -5.70%
  80% range high                   +7.88%
  daily volatility                 +5.25%
```

Best out-of-sample AUC **0.506**; smallest p-value against a naive baseline 0.820, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.505 | 0.252 | 0.273 | 0.273 |
| Logistic regression | 0.5 | 0.511 | 0.71 | 0.502 | 0.26 | 0.223 | 0.273 |
| Gradient boosting | 0.493 | 0.511 | 0.815 | 0.493 | 0.271 | -0.029 | 0.273 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.4 | 0.0 |  |  |
| Ridge regression | 321.4 | -0.0316 | 0.493 | 0.821 |
| Gradient boosting | 326.8 | -0.0663 | 0.525 | 0.919 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.4%
  P(up) | Gradient boosting        49.5%
  P(up) | historical base rate     53.7%
  expected return (ridge)          -0.24%
  80% range low                    -5.54%
  80% range high                   +5.36%
  daily volatility                 +4.26%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.710, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.468 | 0.249 | 0.796 | 0.796 |
| Logistic regression | 0.551 | 0.535 | 0.234 | 0.55 | 0.253 | 1.383 | 0.796 |
| Gradient boosting | 0.529 | 0.535 | 0.618 | 0.546 | 0.259 | 0.596 | 0.796 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.3 | 0.0 |  |  |
| Ridge regression | 501.3 | -0.016 | 0.551 | 0.806 |
| Gradient boosting | 511.8 | -0.0591 | 0.484 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.4%
  P(up) | Gradient boosting        63.7%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +1.45%
  80% range low                    -4.20%
  80% range high                   +7.44%
  daily volatility                 +4.47%
```

Best out-of-sample AUC **0.550**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.506 | 0.251 | 0.923 | 0.923 |
| Logistic regression | 0.535 | 0.509 | 0.125 | 0.539 | 0.254 | 0.047 | 0.923 |
| Gradient boosting | 0.516 | 0.509 | 0.383 | 0.538 | 0.261 | 0.302 | 0.923 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.5 | 0.0 |  |  |
| Ridge regression | 210.2 | -0.027 | 0.505 | 0.979 |
| Gradient boosting | 213.1 | -0.055 | 0.529 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.0%
  P(up) | Gradient boosting        41.2%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -0.09%
  80% range low                    -3.20%
  80% range high                   +3.13%
  daily volatility                 +2.47%
```

Best out-of-sample AUC **0.539**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.46 | 0.25 |  | 0.041 |
| Logistic regression | 0.533 | 0.515 | 0.209 | 0.551 | 0.249 | -0.135 | 0.041 |
| Gradient boosting | 0.498 | 0.515 | 0.791 | 0.514 | 0.264 | -0.369 | 0.041 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 360.9 | 0.0 |  |  |
| Ridge regression | 361.6 | -0.0036 | 0.511 | 0.606 |
| Gradient boosting | 370.3 | -0.0527 | 0.518 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.5%
  P(up) | Gradient boosting        43.3%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.20%
  80% range low                    -3.31%
  80% range high                   +3.00%
  daily volatility                 +2.46%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.455 | 0.251 | 0.183 | 0.183 |
| Logistic regression | 0.509 | 0.518 | 0.681 | 0.523 | 0.256 | 0.159 | 0.183 |
| Gradient boosting | 0.525 | 0.518 | 0.383 | 0.541 | 0.26 | 0.059 | 0.183 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.2 | 0.0 |  |  |
| Ridge regression | 257.9 | -0.0133 | 0.518 | 0.743 |
| Gradient boosting | 265.0 | -0.0699 | 0.5 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.2%
  P(up) | Gradient boosting        59.2%
  P(up) | historical base rate     54.3%
  expected return (ridge)          +0.17%
  80% range low                    -3.43%
  80% range high                   +3.91%
  daily volatility                 +2.86%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.457 | 0.251 | 0.72 | 0.72 |
| Logistic regression | 0.511 | 0.5 | 0.32 | 0.492 | 0.255 | 0.736 | 0.72 |
| Gradient boosting | 0.536 | 0.5 | 0.048 | 0.532 | 0.262 | 1.033 | 0.72 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.9 | 0.0 |  |  |
| Ridge regression | 378.9 | -0.0382 | 0.504 | 0.996 |
| Gradient boosting | 382.4 | -0.0572 | 0.504 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.7%
  P(up) | Gradient boosting        56.2%
  P(up) | historical base rate     50.9%
  expected return (ridge)          -0.07%
  80% range low                    -4.23%
  80% range high                   +4.28%
  daily volatility                 +3.32%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.048, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.468 | 0.25 | 0.674 | 0.675 |
| Logistic regression | 0.522 | 0.516 | 0.416 | 0.545 | 0.251 | 0.604 | 0.675 |
| Gradient boosting | 0.527 | 0.516 | 0.32 | 0.525 | 0.264 | 0.316 | 0.675 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.7 | -0.0258 | 0.529 | 0.941 |
| Gradient boosting | 227.3 | -0.1189 | 0.525 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        51.9%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.06%
  80% range low                    -1.81%
  80% range high                   +1.98%
  daily volatility                 +1.48%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.478 | 0.25 | 0.504 | 0.504 |
| Logistic regression | 0.551 | 0.536 | 0.261 | 0.5 | 0.253 | 0.902 | 0.504 |
| Gradient boosting | 0.535 | 0.536 | 0.551 | 0.529 | 0.26 | 0.921 | 0.504 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.7 | 0.0 |  |  |
| Ridge regression | 262.2 | -0.0197 | 0.545 | 0.924 |
| Gradient boosting | 263.3 | -0.0284 | 0.525 | 0.935 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.5%
  P(up) | Gradient boosting        48.0%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.32%
  80% range low                    -3.64%
  80% range high                   +3.12%
  daily volatility                 +2.65%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 240 unseen days (2026-01-14 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.526 | 0.461 | 0.249 | 0.712 | 0.713 |
| Logistic regression | 0.5 | 0.538 | 0.891 | 0.505 | 0.258 | 0.368 | 0.713 |
| Gradient boosting | 0.533 | 0.538 | 0.578 | 0.533 | 0.267 | 1.081 | 0.713 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 347.1 | 0.0 |  |  |
| Ridge regression | 356.9 | -0.0578 | 0.533 | 0.908 |
| Gradient boosting | 363.1 | -0.0948 | 0.521 | 0.959 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.0%
  P(up) | Gradient boosting        50.1%
  P(up) | historical base rate     54.5%
  expected return (ridge)          +0.50%
  80% range low                    -4.45%
  80% range high                   +5.70%
  daily volatility                 +3.94%
```

Best out-of-sample AUC **0.533**; smallest p-value against a naive baseline 0.578, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 537 unseen days (2024-11-05 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.49 | 0.251 | 0.437 | 0.437 |
| Logistic regression | 0.473 | 0.505 | 0.935 | 0.492 | 0.26 | -0.004 | 0.437 |
| Gradient boosting | 0.479 | 0.505 | 0.895 | 0.472 | 0.274 | -0.021 | 0.437 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.7 | 0.0 |  |  |
| Ridge regression | 358.6 | -0.0451 | 0.475 | 0.986 |
| Gradient boosting | 359.9 | -0.0531 | 0.508 | 0.978 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.6%
  P(up) | Gradient boosting        49.1%
  P(up) | historical base rate     52.1%
  expected return (ridge)          +0.13%
  80% range low                    -3.78%
  80% range high                   +4.20%
  daily volatility                 +3.11%
```

Best out-of-sample AUC **0.492**; smallest p-value against a naive baseline 0.895, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.479 | 0.251 | 0.426 | 0.426 |
| Logistic regression | 0.484 | 0.507 | 0.875 | 0.492 | 0.258 | 0.757 | 0.426 |
| Gradient boosting | 0.524 | 0.507 | 0.234 | 0.528 | 0.267 | 0.706 | 0.426 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 384.9 | 0.0 |  |  |
| Ridge regression | 387.9 | -0.0154 | 0.495 | 0.753 |
| Gradient boosting | 398.6 | -0.0726 | 0.505 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.4%
  P(up) | Gradient boosting        50.4%
  P(up) | historical base rate     53.1%
  expected return (ridge)          +0.04%
  80% range low                    -3.49%
  80% range high                   +3.70%
  daily volatility                 +2.80%
```

Best out-of-sample AUC **0.528**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.452 | 0.25 | 1.03 | 1.03 |
| Logistic regression | 0.489 | 0.513 | 0.875 | 0.501 | 0.257 | -0.167 | 1.03 |
| Gradient boosting | 0.518 | 0.513 | 0.416 | 0.502 | 0.27 | 0.267 | 1.03 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.3 | 0.0 |  |  |
| Ridge regression | 438.8 | -0.0351 | 0.485 | 0.992 |
| Gradient boosting | 449.4 | -0.0857 | 0.515 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.1%
  P(up) | Gradient boosting        37.2%
  P(up) | historical base rate     52.1%
  expected return (ridge)          +0.22%
  80% range low                    -5.82%
  80% range high                   +6.65%
  daily volatility                 +4.85%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.468 | 0.25 | 0.782 | 0.782 |
| Logistic regression | 0.533 | 0.52 | 0.29 | 0.526 | 0.252 | 0.838 | 0.782 |
| Gradient boosting | 0.516 | 0.52 | 0.585 | 0.525 | 0.261 | 1.138 | 0.782 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.7 | 0.0 |  |  |
| Ridge regression | 274.8 | -0.0012 | 0.516 | 0.518 |
| Gradient boosting | 282.1 | -0.0547 | 0.485 | 0.965 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.7%
  P(up) | Gradient boosting        49.6%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.66%
  80% range low                    -3.36%
  80% range high                   +4.84%
  daily volatility                 +3.18%
```

Best out-of-sample AUC **0.526**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-17 to 2026-12-28).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.469 | 0.516 | 0.988 | 0.456 | 0.251 | -0.281 | 1.783 |
| Logistic regression | 0.465 | 0.516 | 0.992 | 0.456 | 0.269 | 0.827 | 1.783 |
| Gradient boosting | 0.484 | 0.516 | 0.943 | 0.463 | 0.273 | 1.241 | 1.783 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.3 | 0.0 |  |  |
| Ridge regression | 693.8 | -0.0647 | 0.453 | 1.0 |
| Gradient boosting | 691.1 | -0.0567 | 0.464 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.7%
  P(up) | Gradient boosting        58.7%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +0.19%
  80% range low                    -8.16%
  80% range high                   +9.30%
  daily volatility                 +6.79%
```

Best out-of-sample AUC **0.463**; smallest p-value against a naive baseline 0.943, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.86 | True | 94.70 | +42.1% | +17.9% | +17.5% | -4.3% | 26.8 | 94.37 | 97.24 | 91.59 | -2.9% | 105 | 9908.0 | 291.0 |  |
| V | 2 | +0.81 | True | 446.89 | +22.0% | +30.7% | +22.7% | -0.1% | 26.1 | 433.01 | 448.3 | 419.12 | -3.2% | 23 | 9959.0 | 319.0 |  |
| XOM | 3 | +0.73 | True | 162.84 | +38.0% | +20.6% | +27.6% | -12.5% | 13.4 | 157.9 | 163.64 | 151.65 | -4.0% | 63 | 9948.0 | 394.0 |  |
| LLY | 4 | +0.72 | True | 1350.39 | +30.0% | +12.9% | +29.7% | -6.5% | 26.5 | 1320.51 | 1431.4 | 1260.75 | -4.5% | 7 | 9244.0 | 418.0 |  |
| AAPL | 5 | +0.71 | True | 343.40 | +31.6% | +18.9% | +21.3% | -4.2% | 32.5 | 342.15 | 354.76 | 329.51 | -3.7% | 29 | 9922.0 | 367.0 |  |
| PG | 6 | +0.69 | True | 175.31 | +22.9% | +21.2% | +20.0% | -1.0% | 23.6 | 174.37 | 177.43 | 169.59 | -2.7% | 57 | 9939.0 | 272.0 |  |
| COST | 7 | +0.55 | True | 1056.83 | +30.0% | +16.5% | +19.6% | -4.4% | 42.2 | 1040.21 | 1107.25 | 1007.84 | -3.1% | 9 | 9362.0 | 291.0 |  |
| JNJ | 8 | +0.54 | True | 259.80 | +35.5% | +3.3% | +25.8% | -8.6% | 23.1 | 254.95 | 268.83 | 245.26 | -3.8% | 39 | 9943.0 | 378.0 |  |
| AMT | 9 | +0.45 | True | 200.89 | +9.1% | +25.2% | +30.1% | -0.8% | 28.7 | 191.38 | 202.96 | 184.3 | -3.7% | 52 | 9952.0 | 368.0 |  |
| AMD | 10 | +0.44 | True | 476.95 | +97.5% | -17.9% | +96.4% | -26.6% | 27.0 | 459.27 | 513.87 | 397.63 | -13.4% | 16 | 7348.0 | 986.0 |  |
| LIN | 11 | +0.43 | True | 511.96 | +26.6% | -0.7% | +17.8% | -5.7% | 26.2 | 511.77 | 529.98 | 496.78 | -2.9% | 19 | 9724.0 | 285.0 |  |
| MSFT | 12 | +0.42 | True | 461.84 | +1.9% | +24.3% | +32.2% | -16.7% | 19.1 | 453.91 | 477.83 | 428.91 | -5.5% | 22 | 9986.0 | 550.0 |  |
| AMZN | 13 | +0.28 | True | 273.99 | +9.3% | +15.0% | +35.3% | -3.5% | 25.1 | 261.45 | 274.76 | 248.31 | -5.0% | 38 | 9935.0 | 499.0 |  |
| GE | 14 | +0.00 | True | 354.47 | +3.3% | -4.8% | +35.1% | -6.8% | 37.9 | 341.21 | 360.37 | 323.5 | -5.2% | 29 | 9895.0 | 514.0 |  |
| AVGO | 15 | -0.05 | True | 397.98 | -10.8% | +5.7% | +63.6% | -16.9% | 12.9 | 358.72 | 404.93 | 325.85 | -9.2% | 27 | 9686.0 | 888.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 120 trading days of history, needs 252); SPCX (only 138 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.2 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.2 | 5.6 | 6.3 | 4.5 | 0.2 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.2 | 6.7 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.9 | 3.7 | 2.1 | 4.3 | 4.5 | 4.3 |
| FSLR | 4.5 | 3.5 | 2.4 | 0.6 | 3.8 | 4.6 | 4.5 | 0.7 |
| ETN | 4.5 | 4.1 | 2.1 | 2.0 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.1 | 0.0 | 4.5 | 5.9 | 4.5 | 0.0 |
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
| UNH | 4.5 | 5.0 | 5.6 | 3.5 | 0.5 | 1.4 | 4.5 | 4.1 |
| COST | 4.5 | 8.3 | 16.3 | 17.9 | -0.7 | -1.1 | 4.5 | 21.0 |
| TLT | 4.5 | 12.9 | 20.0 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.2 | 4.8 | 1.8 | 4.2 | 4.5 | 5.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.80 | 12.4% | BE |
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

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-29):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +54.4% | +30.1% | 1.59 | -24.5% |
| Inverse volatility | +37.4% | +21.5% | 1.59 | -16.3% |
| Risk parity | +28.9% | +16.5% | 1.62 | -11.4% |
| Minimum variance | +12.1% | +10.2% | 1.17 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,171 stock-days (18 watchlist stocks, 2021-12-31 to 2026-12-29), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2960 | -1.7% | +0.06% | 52% |
| within 1% | 10960 | +0.0% | +0.02% | 51% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-28 to 2026-12-28 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +44.4% a year (worst drawdown -38.8%) against +47.4% (-40.9%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.04 (95% block-bootstrap CI [-0.24, +0.14]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +47.4% | 34.7% | 1.30 | -40.9% |
| Board on the pre-market price | +44.4% | 34.0% | 1.25 | -38.8% |
| Equal-weight watchlist | +42.2% | 35.8% | 1.16 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
