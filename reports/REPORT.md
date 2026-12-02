# stocklab report
Generated 2026-12-02 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-01 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | WATCH | 262.48 | +1.4% | +9.2% | 3/18 | 3/15 | 259.47 | 271.41 | 238.77 | +6% vs 200-day average; MACD bearish, distribution days, volatility spike |
| TSLA | WATCH | 424.46 | +2.6% | +6.2% | 5/18 | 4/15 | 383.71 | 425.31 | 345.72 | +11% vs 200-day average; death cross, distribution days, volatility spike |
| IBM | WATCH | 246.54 | +0.5% | -3.7% | 9/18 | 3/15 | 241.05 | 253.08 | 227.22 | +2% vs 200-day average; death cross, 20%+ off high |
| BE | WATCH | 227.22 | +18.1% | +11.8% | 12/18 | 4/15 | 223.11 | 227.67 | 177.43 | +1% vs 200-day average; death cross, distribution days, 20%+ off high |
| SPCX | AVOID* | 137.50 | -0.3% | +2.1% | 6/18 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 119 days of history) |
| SKHY | AVOID* | 133.98 | +5.1% | -10.2% | 17/18 | 3/10 |  |  |  | -11% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 101 days of history) |
| AMD | REDUCE | 463.70 | +8.4% | -8.1% | 1/18 | 6/15 |  |  |  | +6% vs 200-day average; below 50-day, MACD bearish, 20%+ off high, volatility spike, below chandelier stop |
| DELL | REDUCE | 353.01 | +7.5% | -16.8% | 2/18 | 6/15 |  |  |  | -0% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 378.32 | +3.5% | -6.8% | 4/18 | 6/15 |  |  |  | -6% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| ETN | REDUCE | 351.36 | +6.3% | -4.7% | 7/18 | 8/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| GEV | REDUCE | 802.72 | +3.4% | -6.4% | 8/18 | 8/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| MRVL | REDUCE | 153.67 | +6.0% | -21.8% | 10/18 | 8/15 |  |  |  | -19% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| GOOG | REDUCE | 296.60 | +1.7% | +6.6% | 11/18 | 7/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| CEG | REDUCE | 253.43 | +5.7% | -3.3% | 13/18 | 8/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high |
| VST | REDUCE | 131.01 | +3.3% | -5.3% | 15/18 | 8/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 226.33 | +3.2% | -12.5% | 16/18 | 6/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| NVDA | SELL | 156.67 | +2.7% | -23.4% | 14/18 | 10/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 155.66 | +5.2% | -10.7% | 18/18 | 10/15 |  |  |  | -25% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-02-28 to 2026-12-01): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +43.5% | 34.0% | 1.23 | -37.9% | 100% | 6.6 |
| Equal-weight watchlist | +45.3% | 35.0% | 1.24 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.6% | 17.4% | 0.82 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.01, 95% block-bootstrap CI [-0.49, +0.42].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 246 | 53 | +1.2% | 58% | 0.20 |
| HOLD | 125 | 44 | -1.2% | 43% | 0.29 |
| WATCH | 170 | 48 | +1.1% | 42% | 0.54 |
| AVOID | 47 | 24 | -3.6% | 33% | 0.06 |
| REDUCE | 156 | 47 | -1.1% | 53% | 0.38 |
| SELL | 96 | 35 | +1.3% | 57% | 0.55 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 6/15, close 226.33 on 2026-12-01)
  RSI 49 | -53.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 276.01  (price is below, -18.0%)
    200-day SMA                260.41  (price is below, -13.1%)
    Chandelier stop            202.24  (price is above, +11.9%)
```

```
AMD  REDUCE  (score 6/15, close 463.70 on 2026-12-01)
  RSI 47 | -28.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 540.26  (price is below, -14.2%)
    Chandelier stop            465.96  (price is below, -0.5%)
    200-day SMA                436.41  (price is above, +6.3%)
```

```
NVDA  EXIT  (score 10/15, close 156.67 on 2026-12-01)
  RSI 42 | -34.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                202.13  (price is below, -22.5%)
    50-day SMA                 199.47  (price is below, -21.5%)
    Chandelier stop            173.71  (price is below, -9.8%)
```

```
MRVL  REDUCE  (score 8/15, close 153.67 on 2026-12-01)
  RSI 45 | -51.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 208.93  (price is below, -26.5%)
    200-day SMA                190.35  (price is below, -19.3%)
    Chandelier stop            161.80  (price is below, -5.0%)
```

```
GOOG  REDUCE  (score 7/15, close 296.60 on 2026-12-01)
  RSI 53 | -25.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                333.56  (price is below, -11.1%)
    50-day SMA                 311.72  (price is below, -4.9%)
    Chandelier stop            266.91  (price is above, +11.1%)
```

```
FSLR  EXIT  (score 10/15, close 155.66 on 2026-12-01)
  RSI 43 | -51.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                208.87  (price is below, -25.5%)
    Chandelier stop            186.67  (price is below, -16.6%)
    50-day SMA                 172.91  (price is below, -10.0%)
```

```
SKHY  WATCH  (score 3/10, close 133.98 on 2026-12-01)
  RSI 51 | -32.5% from high since listing
  Only 101 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 149.89  (price is below, -10.6%)
    Chandelier stop            123.32  (price is above, +8.6%)
```

```
ETN  REDUCE  (score 8/15, close 351.36 on 2026-12-01)
  RSI 50 | -23.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                393.40  (price is below, -10.7%)
    50-day SMA                 382.46  (price is below, -8.1%)
    Chandelier stop            341.21  (price is above, +3.0%)
```

```
TSLA  WATCH  (score 4/15, close 424.46 on 2026-12-01)
  RSI 63 | -13.4% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                381.02  (price is above, +11.4%)
    50-day SMA                 379.82  (price is above, +11.8%)
    Chandelier stop            368.68  (price is above, +15.1%)
```

```
SPCX  WATCH  (score 3/10, close 137.50 on 2026-12-01)
  RSI 49 | -35.0% from high since listing
  Only 119 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 145.59  (price is below, -5.6%)
    Chandelier stop            122.09  (price is above, +12.6%)
```

```
AMZN  WATCH  (score 3/15, close 262.48 on 2026-12-01)
  RSI 54 | -7.6% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 255.36  (price is above, +2.8%)
    200-day SMA                246.65  (price is above, +6.4%)
    Chandelier stop            244.30  (price is above, +7.4%)
```

```
IBM  WATCH  (score 3/15, close 246.54 on 2026-12-01)
  RSI 56 | -24.1% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                240.72  (price is above, +2.4%)
    Chandelier stop            237.34  (price is above, +3.9%)
    50-day SMA                 236.56  (price is above, +4.2%)
```

```
GEV  REDUCE  (score 8/15, close 802.72 on 2026-12-01)
  RSI 50 | -31.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                949.63  (price is below, -15.5%)
    50-day SMA                 873.67  (price is below, -8.1%)
    Chandelier stop            777.34  (price is above, +3.3%)
```

```
CEG  REDUCE  (score 8/15, close 253.43 on 2026-12-01)
  RSI 48 | -32.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                276.54  (price is below, -8.4%)
    50-day SMA                 263.89  (price is below, -4.0%)
    Chandelier stop            246.25  (price is above, +2.9%)
```

```
VST  REDUCE  (score 8/15, close 131.01 on 2026-12-01)
  RSI 51 | -27.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                149.91  (price is below, -12.6%)
    50-day SMA                 138.69  (price is below, -5.5%)
    Chandelier stop            121.91  (price is above, +7.5%)
```

```
DELL  REDUCE  (score 6/15, close 353.01 on 2026-12-01)
  RSI 48 | -39.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 441.85  (price is below, -20.1%)
    200-day SMA                353.46  (price is below, -0.1%)
    Chandelier stop            336.56  (price is above, +4.9%)
```

```
TSM  REDUCE  (score 6/15, close 378.32 on 2026-12-01)
  RSI 49 | -22.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 414.00  (price is below, -8.6%)
    200-day SMA                402.22  (price is below, -5.9%)
    Chandelier stop            354.28  (price is above, +6.8%)
```

```
BE  WATCH  (score 4/15, close 227.22 on 2026-12-01)
  RSI 59 | -34.3% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                224.78  (price is above, +1.1%)
    50-day SMA                 223.11  (price is above, +1.8%)
    Chandelier stop            163.73  (price is above, +38.8%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1084 | +0.11% | +0.68% | -0.57% | 0.001 | 0.022 | 40% | 36% | useful |
| below_sma50 | 21d | 1067 | +2.05% | +3.07% | -1.02% | 0.007 | 0.062 | 40% | 36% | useful |
| below_sma50 | 63d | 1008 | +8.42% | +10.03% | -1.62% | 0.014 | 0.092 | 40% | 36% | useful |
| below_sma200 | 5d | 528 | +0.12% | +0.62% | -0.50% | 0.024 | 0.118 | 38% | 36% | weak (not significant) |
| below_sma200 | 21d | 509 | +1.09% | +2.77% | -1.67% | 0.002 | 0.022 | 38% | 36% | useful |
| below_sma200 | 63d | 478 | +9.20% | +8.96% | +0.24% | 0.603 | 0.958 | 38% | 36% | no edge |
| death_cross | 5d | 155 | -0.86% | +0.63% | -1.49% | 0.001 | 0.022 | 41% | 36% | useful |
| death_cross | 21d | 152 | +1.08% | +2.90% | -1.81% | 0.044 | 0.181 | 41% | 36% | weak (not significant) |
| death_cross | 63d | 141 | +13.56% | +9.47% | +4.09% | 0.966 | 1.000 | 41% | 36% | no edge |
| rsi_divergence | 5d | 503 | +0.43% | +0.77% | -0.33% | 0.114 | 0.378 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 496 | +3.17% | +3.47% | -0.29% | 0.316 | 0.696 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 487 | +10.94% | +11.50% | -0.56% | 0.314 | 0.696 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.74% | +1.09% | 1.000 | 1.000 | 32% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.67% | +3.37% | +0.30% | 0.723 | 0.964 | 32% | 36% | no edge |
| rsi_rollover | 63d | 625 | +10.36% | +11.38% | -1.02% | 0.167 | 0.502 | 32% | 36% | weak (not significant) |
| macd_bearish | 5d | 1650 | +0.72% | +0.72% | +0.01% | 0.517 | 0.948 | 36% | 36% | no edge |
| macd_bearish | 21d | 1608 | +3.26% | +3.21% | +0.05% | 0.556 | 0.958 | 36% | 36% | no edge |
| macd_bearish | 63d | 1546 | +10.97% | +10.64% | +0.32% | 0.688 | 0.964 | 36% | 36% | no edge |
| distribution_cluster | 5d | 1073 | +0.96% | +0.71% | +0.25% | 0.909 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1063 | +2.65% | +3.23% | -0.58% | 0.088 | 0.324 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1015 | +10.14% | +10.72% | -0.58% | 0.228 | 0.628 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 781 | +1.18% | +0.68% | +0.50% | 0.985 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 743 | +3.56% | +3.06% | +0.50% | 0.852 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 692 | +12.76% | +10.00% | +2.76% | 0.997 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.03% | +0.81% | +0.22% | 0.731 | 0.964 | 51% | 36% | no edge |
| drawdown_20 | 21d | 402 | +2.15% | +3.71% | -1.56% | 0.025 | 0.118 | 51% | 36% | weak (not significant) |
| drawdown_20 | 63d | 377 | +13.42% | +12.68% | +0.74% | 0.686 | 0.964 | 51% | 36% | no edge |
| volatility_spike | 5d | 358 | +1.02% | +0.75% | +0.27% | 0.782 | 0.992 | 47% | 36% | no edge |
| volatility_spike | 21d | 332 | +3.16% | +3.32% | -0.17% | 0.407 | 0.790 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.18% | -0.44% | 0.388 | 0.790 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1378 | +0.62% | +0.71% | -0.09% | 0.307 | 0.696 | 37% | 36% | weak (not significant) |
| chandelier_stop | 21d | 1346 | +3.33% | +3.23% | +0.11% | 0.610 | 0.958 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1288 | +11.65% | +10.69% | +0.96% | 0.901 | 1.000 | 37% | 36% | no edge |

**5 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 101 trading days of history, needs 452); SPCX (only 119 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +57.5% | +27.0% | -63.2% | +99.1% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -65.4% | -42.8% | -74.0% | +90.1% | -0.17 | 2 | 76% | -0.90 | [-1.74, -0.23] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +69.0% | 0.40 | 10 | 50% | -0.33 | [-1.39, +0.60] | 0.50 |
| MACD > signal | +45.2% | +21.7% | -70.4% | +67.9% | 0.62 | 23 | 50% | -0.11 | [-1.22, +1.11] | 0.87 |
| RSI 30/70 | +16.0% | +8.1% | -50.3% | +44.6% | 0.39 | 1 | 19% | -0.34 | [-2.01, +1.35] | 0.68 |
| Trailing stop 20% | -11.8% | -6.4% | -69.1% | +70.9% | 0.26 | 10 | 54% | -0.47 | [-1.51, +0.43] | 0.37 |
| Volume breakout | +91.8% | +40.9% | -55.7% | +62.3% | 0.86 | 4 | 40% | +0.12 | [-1.05, +1.14] | 0.83 |

### AMD (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +515.9% | +54.4% | -63.0% | +59.3% | 1.03 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +334.7% | +42.1% | -39.1% | +50.2% | 0.95 | 1 | 66% | -0.08 | [-0.61, +0.43] | 0.75 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.32 | [-0.89, +0.21] | 0.29 |
| MACD > signal | +242.9% | +34.2% | -42.4% | +42.6% | 0.90 | 40 | 51% | -0.12 | [-0.68, +0.39] | 0.64 |
| RSI 30/70 | +34.5% | +7.3% | -54.7% | +34.4% | 0.38 | 3 | 34% | -0.65 | [-1.66, +0.23] | 0.17 |
| Trailing stop 20% | +107.3% | +19.0% | -58.9% | +50.9% | 0.60 | 12 | 71% | -0.43 | [-0.94, +0.03] | 0.08 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.22 | [-0.91, +0.47] | 0.52 |

### NVDA (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1092.7% | +80.8% | -47.5% | +51.7% | 1.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.26 | [-0.70, +0.14] | 0.21 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.29 | [-0.91, +0.32] | 0.39 |
| MACD > signal | +152.9% | +24.8% | -46.7% | +34.4% | 0.81 | 40 | 51% | -0.58 | [-1.35, +0.16] | 0.14 |
| RSI 30/70 | +51.8% | +10.5% | -33.1% | +24.9% | 0.52 | 2 | 7% | -0.88 | [-1.76, +0.01] | 0.05 |
| Trailing stop 20% | +789.2% | +68.5% | -36.6% | +45.0% | 1.38 | 7 | 90% | -0.02 | [-0.41, +0.34] | 0.94 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.24 | [-1.10, +0.56] | 0.59 |

### MRVL (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +244.2% | +34.3% | -61.3% | +68.5% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +49.6% | +10.1% | -65.2% | +59.1% | 0.46 | 2 | 69% | -0.31 | [-0.78, +0.10] | 0.16 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.28 | [-0.92, +0.33] | 0.36 |
| MACD > signal | +122.1% | +21.0% | -62.5% | +50.3% | 0.62 | 43 | 51% | -0.15 | [-0.94, +0.55] | 0.70 |
| RSI 30/70 | +60.0% | +11.9% | -32.1% | +32.1% | 0.51 | 2 | 20% | -0.26 | [-1.16, +0.64] | 0.59 |
| Trailing stop 20% | +83.6% | +15.6% | -53.3% | +56.9% | 0.53 | 15 | 76% | -0.23 | [-0.74, +0.25] | 0.36 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.24 | [-1.21, +0.55] | 0.60 |

### GOOG (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +193.9% | +29.4% | -33.8% | +31.9% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.01 | [-0.44, +0.50] | 0.95 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.22 | [-0.85, +0.43] | 0.53 |
| MACD > signal | +39.3% | +8.2% | -25.4% | +22.2% | 0.47 | 43 | 51% | -0.50 | [-1.12, +0.15] | 0.13 |
| RSI 30/70 | +35.3% | +7.5% | -20.4% | +19.0% | 0.48 | 4 | 26% | -0.49 | [-1.24, +0.36] | 0.24 |
| Trailing stop 20% | +61.1% | +12.1% | -40.4% | +29.5% | 0.53 | 6 | 91% | -0.43 | [-0.90, -0.06] | 0.04 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.02 | [-0.73, +0.77] | 0.96 |

### FSLR (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +16.7% | +3.8% | -60.0% | +55.5% | 0.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +5.5% | +1.3% | -51.1% | +41.6% | 0.23 | 4 | 58% | -0.11 | [-0.71, +0.44] | 0.71 |
| Close > 50-day SMA | +24.6% | +5.4% | -46.8% | +40.2% | 0.33 | 29 | 49% | -0.01 | [-0.58, +0.55] | 0.97 |
| MACD > signal | -60.5% | -19.9% | -74.1% | +40.8% | -0.34 | 48 | 49% | -0.68 | [-1.34, -0.07] | 0.04 |
| RSI 30/70 | +33.2% | +7.1% | -42.8% | +31.0% | 0.37 | 2 | 28% | +0.03 | [-0.88, +0.78] | 0.96 |
| Trailing stop 20% | -5.5% | -1.3% | -57.9% | +45.3% | 0.19 | 12 | 68% | -0.15 | [-0.64, +0.35] | 0.55 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.33 | [-1.14, +0.41] | 0.43 |

### ETN (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +167.8% | +26.5% | -34.5% | +34.5% | 0.86 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.40 | [-0.83, -0.00] | 0.05 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.42 | [-1.08, +0.22] | 0.22 |
| MACD > signal | +36.8% | +7.8% | -25.8% | +22.4% | 0.45 | 48 | 50% | -0.41 | [-1.14, +0.28] | 0.26 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.50 | [-1.42, +0.57] | 0.34 |
| Trailing stop 20% | +182.2% | +28.1% | -23.6% | +30.7% | 0.96 | 2 | 93% | +0.11 | [-0.14, +0.39] | 0.43 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.51 | [-1.36, +0.39] | 0.25 |

### TSLA (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +37.4% | +7.9% | -65.0% | +58.7% | 0.42 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -26.4% | -7.1% | -56.8% | +40.1% | 0.01 | 4 | 47% | -0.41 | [-1.23, +0.47] | 0.34 |
| Close > 50-day SMA | +44.6% | +9.2% | -41.1% | +38.7% | 0.42 | 43 | 52% | +0.00 | [-0.74, +0.82] | 1.00 |
| MACD > signal | +381.7% | +45.6% | -39.7% | +40.8% | 1.12 | 42 | 50% | +0.70 | [-0.02, +1.40] | 0.05 |
| RSI 30/70 | +64.8% | +12.7% | -52.7% | +41.0% | 0.49 | 4 | 44% | +0.07 | [-0.70, +0.80] | 0.86 |
| Trailing stop 20% | +40.1% | +8.4% | -47.9% | +45.5% | 0.40 | 11 | 71% | -0.02 | [-0.64, +0.64] | 0.96 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.02 | [-0.95, +0.99] | 0.96 |

### AMZN (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +114.7% | +20.0% | -33.1% | +34.1% | 0.70 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +35.0% | +7.4% | -41.4% | +28.3% | 0.39 | 2 | 75% | -0.31 | [-0.94, +0.32] | 0.28 |
| Close > 50-day SMA | +23.9% | +5.2% | -43.9% | +23.3% | 0.34 | 35 | 63% | -0.37 | [-1.04, +0.31] | 0.28 |
| MACD > signal | -4.7% | -1.2% | -28.7% | +23.1% | 0.07 | 51 | 50% | -0.64 | [-1.32, +0.03] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.13 | [-0.57, +0.85] | 0.72 |
| Trailing stop 20% | +78.4% | +14.8% | -28.3% | +30.5% | 0.60 | 3 | 88% | -0.10 | [-0.43, +0.21] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.58 | [-1.48, +0.26] | 0.18 |

### IBM (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +126.3% | +21.5% | -37.5% | +31.7% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +66.6% | +13.0% | -28.7% | +22.7% | 0.65 | 3 | 71% | -0.13 | [-0.80, +0.58] | 0.71 |
| Close > 50-day SMA | +45.3% | +9.3% | -43.2% | +25.3% | 0.48 | 28 | 60% | -0.29 | [-0.79, +0.28] | 0.26 |
| MACD > signal | +112.3% | +19.7% | -43.1% | +23.9% | 0.88 | 30 | 50% | +0.10 | [-0.46, +0.87] | 0.79 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.70 | [-0.28, +1.60] | 0.14 |
| Trailing stop 20% | +71.8% | +13.8% | -45.9% | +30.5% | 0.58 | 3 | 92% | -0.20 | [-0.46, +0.01] | 0.09 |
| Volume breakout | +54.7% | +11.0% | -30.2% | +17.2% | 0.69 | 11 | 40% | -0.09 | [-0.97, +0.84] | 0.84 |

### GEV (2025-01-13 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +110.7% | +48.6% | -40.4% | +56.5% | 0.99 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.8% | -38.3% | +54.1% | 1.10 | 1 | 95% | +0.12 | [-0.14, +0.46] | 0.38 |
| Close > 50-day SMA | +79.1% | +36.3% | -32.7% | +43.2% | 0.94 | 15 | 62% | -0.05 | [-0.68, +0.57] | 0.86 |
| MACD > signal | +60.6% | +28.6% | -31.0% | +41.4% | 0.82 | 17 | 47% | -0.17 | [-0.96, +0.70] | 0.68 |
| RSI 30/70 | +25.0% | +12.6% | -40.4% | +36.2% | 0.51 | 1 | 33% | -0.48 | [-1.57, +0.64] | 0.41 |
| Trailing stop 20% | +44.2% | +21.5% | -45.9% | +49.4% | 0.64 | 5 | 85% | -0.34 | [-0.92, +0.15] | 0.19 |
| Volume breakout | +24.5% | +12.4% | -24.6% | +33.0% | 0.52 | 3 | 35% | -0.46 | [-1.65, +0.83] | 0.47 |

### CEG (2022-11-02 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +177.1% | +28.5% | -50.7% | +49.4% | 0.75 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.1% | -50.7% | +43.2% | 0.60 | 3 | 71% | -0.15 | [-0.62, +0.23] | 0.48 |
| Close > 50-day SMA | +128.2% | +22.5% | -43.6% | +37.1% | 0.73 | 49 | 57% | -0.02 | [-0.53, +0.53] | 0.92 |
| MACD > signal | +18.2% | +4.2% | -48.1% | +37.1% | 0.29 | 42 | 49% | -0.46 | [-1.08, +0.19] | 0.15 |
| RSI 30/70 | +87.7% | +16.8% | -28.7% | +32.7% | 0.63 | 3 | 38% | -0.12 | [-0.88, +0.65] | 0.76 |
| Trailing stop 20% | +80.1% | +15.6% | -56.7% | +44.0% | 0.55 | 9 | 84% | -0.21 | [-0.61, +0.24] | 0.35 |
| Volume breakout | +86.0% | +16.5% | -30.0% | +30.4% | 0.65 | 9 | 39% | -0.10 | [-0.80, +0.64] | 0.76 |

### VST (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +455.9% | +50.6% | -48.8% | +52.4% | 1.05 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +417.7% | +48.1% | -48.8% | +43.9% | 1.12 | 3 | 67% | +0.07 | [-0.27, +0.52] | 0.71 |
| Close > 50-day SMA | +48.7% | +9.9% | -67.2% | +37.9% | 0.45 | 45 | 62% | -0.60 | [-1.22, +0.03] | 0.05 |
| MACD > signal | +63.6% | +12.5% | -49.0% | +37.2% | 0.51 | 48 | 51% | -0.54 | [-1.16, +0.17] | 0.11 |
| RSI 30/70 | +195.0% | +29.5% | -27.3% | +27.4% | 1.08 | 3 | 22% | +0.03 | [-0.80, +0.78] | 0.95 |
| Trailing stop 20% | +212.5% | +31.3% | -56.3% | +44.5% | 0.84 | 9 | 87% | -0.21 | [-0.68, +0.22] | 0.39 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.13 | [-0.66, +1.08] | 0.76 |

### DELL (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +937.3% | +74.8% | -59.6% | +59.7% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +435.0% | +49.3% | -52.7% | +52.8% | 1.01 | 3 | 70% | -0.21 | [-0.68, +0.21] | 0.34 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.30 | [-0.21, +0.82] | 0.27 |
| MACD > signal | +168.7% | +26.6% | -57.7% | +43.3% | 0.75 | 45 | 52% | -0.47 | [-1.17, +0.21] | 0.18 |
| RSI 30/70 | +186.1% | +28.5% | -25.6% | +30.1% | 0.98 | 4 | 28% | -0.25 | [-1.17, +0.58] | 0.59 |
| Trailing stop 20% | +999.4% | +77.3% | -55.9% | +51.4% | 1.36 | 7 | 81% | +0.13 | [-0.29, +0.56] | 0.53 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.16 | [-0.88, +0.51] | 0.65 |

### TSM (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +413.9% | +47.8% | -36.8% | +40.5% | 1.17 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +159.7% | +25.6% | -36.8% | +37.3% | 0.80 | 2 | 82% | -0.37 | [-0.88, +0.07] | 0.13 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.20 | [-0.78, +0.37] | 0.50 |
| MACD > signal | +118.0% | +20.5% | -32.1% | +28.6% | 0.79 | 45 | 49% | -0.37 | [-0.99, +0.20] | 0.23 |
| RSI 30/70 | +38.5% | +8.1% | -23.0% | +19.5% | 0.50 | 3 | 14% | -0.67 | [-1.52, +0.19] | 0.12 |
| Trailing stop 20% | +216.7% | +31.7% | -30.6% | +36.8% | 0.93 | 6 | 90% | -0.24 | [-0.65, +0.12] | 0.21 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.52 | [-1.32, +0.24] | 0.18 |

### BE (2022-09-19 to 2026-12-01)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +850.2% | +71.2% | -66.5% | +91.7% | 1.03 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +340.3% | +42.5% | -68.8% | +76.8% | 0.84 | 4 | 63% | -0.19 | [-0.76, +0.39] | 0.51 |
| Close > 50-day SMA | +388.8% | +46.1% | -49.4% | +69.5% | 0.87 | 31 | 51% | -0.16 | [-0.71, +0.36] | 0.58 |
| MACD > signal | +182.3% | +28.1% | -60.0% | +65.9% | 0.68 | 42 | 51% | -0.34 | [-1.05, +0.24] | 0.29 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.34 | [-1.24, +0.52] | 0.45 |
| Trailing stop 20% | +154.1% | +24.9% | -65.1% | +73.7% | 0.65 | 19 | 60% | -0.38 | [-0.89, +0.10] | 0.15 |
| Volume breakout | +275.5% | +37.2% | -58.1% | +61.0% | 0.80 | 11 | 30% | -0.23 | [-1.00, +0.51] | 0.54 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 101 trading days of history, needs 452); SPCX (only 119 trading days of history, needs 452).

### ALAB

Walk-forward test on 226 unseen days (2026-01-07 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.527 | 0.46 | 0.25 | 0.856 | 0.857 |
| Logistic regression | 0.5 | 0.522 | 0.768 | 0.509 | 0.256 | 0.493 | 0.857 |
| Gradient boosting | 0.487 | 0.522 | 0.871 | 0.472 | 0.279 | 0.648 | 0.857 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.0 | 0.0 |  |  |
| Ridge regression | 683.9 | -0.0359 | 0.482 | 0.861 |
| Gradient boosting | 701.5 | -0.0899 | 0.46 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.2%
  P(up) | Gradient boosting        28.6%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.49%
  80% range low                    -11.68%
  80% range high                   +14.34%
  daily volatility                 +10.07%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.768, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.531 | 0.618 | 0.493 | 0.25 | 1.108 | 1.078 |
| Logistic regression | 0.48 | 0.531 | 0.993 | 0.488 | 0.257 | 0.358 | 1.078 |
| Gradient boosting | 0.485 | 0.531 | 0.985 | 0.495 | 0.266 | 0.685 | 1.078 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 416.3 | 0.0 |  |  |
| Ridge regression | 419.4 | -0.015 | 0.491 | 0.789 |
| Gradient boosting | 426.0 | -0.0472 | 0.516 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      62.2%
  P(up) | Gradient boosting        51.7%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.81%
  80% range low                    -9.46%
  80% range high                   +12.26%
  daily volatility                 +8.39%
```

Best out-of-sample AUC **0.495**; smallest p-value against a naive baseline 0.789, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.51 | 0.25 | 0.521 | 0.521 |
| Logistic regression | 0.504 | 0.52 | 0.791 | 0.507 | 0.256 | 0.381 | 0.521 |
| Gradient boosting | 0.493 | 0.52 | 0.907 | 0.462 | 0.272 | 0.297 | 0.521 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 309.5 | 0.0 |  |  |
| Ridge regression | 310.2 | -0.0049 | 0.511 | 0.56 |
| Gradient boosting | 315.8 | -0.0412 | 0.52 | 0.79 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.3%
  P(up) | Gradient boosting        59.9%
  P(up) | historical base rate     53.5%
  expected return (ridge)          -0.31%
  80% range low                    -9.90%
  80% range high                   +10.29%
  daily volatility                 +7.89%
```

Best out-of-sample AUC **0.507**; smallest p-value against a naive baseline 0.560, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.476 | 0.249 | 0.821 | 0.821 |
| Logistic regression | 0.529 | 0.535 | 0.618 | 0.549 | 0.252 | 0.955 | 0.821 |
| Gradient boosting | 0.54 | 0.535 | 0.416 | 0.563 | 0.256 | 0.826 | 0.821 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 492.3 | 0.0 |  |  |
| Ridge regression | 494.8 | -0.01 | 0.538 | 0.732 |
| Gradient boosting | 498.2 | -0.0239 | 0.515 | 0.896 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.6%
  P(up) | Gradient boosting        36.5%
  P(up) | historical base rate     52.6%
  expected return (ridge)          -0.74%
  80% range low                    -11.07%
  80% range high                   +10.79%
  daily volatility                 +8.58%
```

Best out-of-sample AUC **0.563**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.502 | 0.25 | 1.0 | 1.001 |
| Logistic regression | 0.54 | 0.516 | 0.143 | 0.532 | 0.253 | 0.1 | 1.001 |
| Gradient boosting | 0.513 | 0.516 | 0.585 | 0.525 | 0.264 | 0.185 | 1.001 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.0 | 0.0 |  |  |
| Ridge regression | 207.2 | -0.0211 | 0.515 | 0.954 |
| Gradient boosting | 212.2 | -0.0714 | 0.484 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      36.4%
  P(up) | Gradient boosting        37.8%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -0.25%
  80% range low                    -3.60%
  80% range high                   +3.22%
  daily volatility                 +2.66%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.459 | 0.25 |  | -0.056 |
| Logistic regression | 0.538 | 0.516 | 0.163 | 0.536 | 0.25 | 0.295 | -0.056 |
| Gradient boosting | 0.507 | 0.516 | 0.681 | 0.524 | 0.262 | -0.048 | -0.056 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.7 | 0.0 |  |  |
| Ridge regression | 364.5 | -0.0039 | 0.5 | 0.619 |
| Gradient boosting | 372.6 | -0.0492 | 0.504 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.6%
  P(up) | Gradient boosting        53.6%
  P(up) | historical base rate     48.9%
  expected return (ridge)          +0.05%
  80% range low                    -5.17%
  80% range high                   +5.56%
  daily volatility                 +4.18%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.476 | 0.251 | 0.301 | 0.302 |
| Logistic regression | 0.52 | 0.52 | 0.517 | 0.528 | 0.253 | 0.285 | 0.302 |
| Gradient boosting | 0.531 | 0.52 | 0.32 | 0.537 | 0.257 | 0.392 | 0.302 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 252.6 | 0.0 |  |  |
| Ridge regression | 254.1 | -0.0119 | 0.533 | 0.73 |
| Gradient boosting | 260.1 | -0.0606 | 0.525 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.3%
  P(up) | Gradient boosting        62.2%
  P(up) | historical base rate     53.9%
  expected return (ridge)          -0.01%
  80% range low                    -5.98%
  80% range high                   +6.33%
  daily volatility                 +4.80%
```

Best out-of-sample AUC **0.537**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.493 | 0.502 | 0.68 | 0.45 | 0.25 | 0.53 | 0.739 |
| Logistic regression | 0.504 | 0.502 | 0.483 | 0.499 | 0.254 | 0.981 | 0.739 |
| Gradient boosting | 0.511 | 0.502 | 0.351 | 0.523 | 0.264 | 0.51 | 0.739 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.3 | 0.0 |  |  |
| Ridge regression | 376.6 | -0.0286 | 0.496 | 0.971 |
| Gradient boosting | 381.1 | -0.0533 | 0.496 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.0%
  P(up) | Gradient boosting        50.4%
  P(up) | historical base rate     50.7%
  expected return (ridge)          +0.65%
  80% range low                    -5.25%
  80% range high                   +6.91%
  daily volatility                 +4.71%
```

Best out-of-sample AUC **0.523**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.467 | 0.25 | 0.589 | 0.589 |
| Logistic regression | 0.545 | 0.515 | 0.08 | 0.552 | 0.25 | 0.817 | 0.589 |
| Gradient boosting | 0.511 | 0.515 | 0.585 | 0.515 | 0.265 | 0.316 | 0.589 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.4 | 0.0 |  |  |
| Ridge regression | 216.6 | -0.0201 | 0.544 | 0.905 |
| Gradient boosting | 225.4 | -0.1045 | 0.513 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.4%
  P(up) | Gradient boosting        56.1%
  P(up) | historical base rate     51.3%
  expected return (ridge)          -0.08%
  80% range low                    -3.65%
  80% range high                   +3.63%
  daily volatility                 +2.84%
```

Best out-of-sample AUC **0.552**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.545 | 0.545 | 0.518 | 0.471 | 0.248 | 0.418 | 0.419 |
| Logistic regression | 0.533 | 0.545 | 0.74 | 0.479 | 0.254 | 0.701 | 0.419 |
| Gradient boosting | 0.509 | 0.545 | 0.96 | 0.499 | 0.266 | 0.414 | 0.419 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 255.1 | 0.0 |  |  |
| Ridge regression | 257.4 | -0.0179 | 0.535 | 0.909 |
| Gradient boosting | 259.6 | -0.0359 | 0.511 | 0.965 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.3%
  P(up) | Gradient boosting        64.1%
  P(up) | historical base rate     55.1%
  expected return (ridge)          +0.05%
  80% range low                    -2.56%
  80% range high                   +2.74%
  daily volatility                 +2.07%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.740, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 221 unseen days (2026-01-14 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.529 | 0.529 | 0.527 | 0.471 | 0.25 | 0.734 | 0.735 |
| Logistic regression | 0.498 | 0.529 | 0.844 | 0.503 | 0.259 | 0.387 | 0.735 |
| Gradient boosting | 0.525 | 0.529 | 0.581 | 0.521 | 0.272 | 0.931 | 0.735 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 344.1 | 0.0 |  |  |
| Ridge regression | 350.5 | -0.0379 | 0.543 | 0.798 |
| Gradient boosting | 361.0 | -0.1011 | 0.52 | 0.96 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.1%
  P(up) | Gradient boosting        82.8%
  P(up) | historical base rate     54.1%
  expected return (ridge)          -0.71%
  80% range low                    -6.85%
  80% range high                   +5.83%
  daily volatility                 +4.98%
```

Best out-of-sample AUC **0.521**; smallest p-value against a naive baseline 0.581, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 518 unseen days (2024-11-05 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.518 | 0.495 | 0.251 | 0.36 | 0.36 |
| Logistic regression | 0.471 | 0.502 | 0.926 | 0.5 | 0.26 | -0.06 | 0.36 |
| Gradient boosting | 0.477 | 0.502 | 0.882 | 0.474 | 0.274 | -0.125 | 0.36 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.4 | 0.0 |  |  |
| Ridge regression | 360.1 | -0.0442 | 0.473 | 0.982 |
| Gradient boosting | 361.8 | -0.054 | 0.508 | 0.978 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.4%
  P(up) | Gradient boosting        47.3%
  P(up) | historical base rate     52.0%
  expected return (ridge)          -0.06%
  80% range low                    -5.39%
  80% range high                   +5.56%
  daily volatility                 +4.27%
```

Best out-of-sample AUC **0.500**; smallest p-value against a naive baseline 0.882, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.482 | 0.251 | 0.465 | 0.466 |
| Logistic regression | 0.498 | 0.509 | 0.71 | 0.491 | 0.258 | 1.004 | 0.466 |
| Gradient boosting | 0.525 | 0.509 | 0.234 | 0.54 | 0.261 | 0.907 | 0.466 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 388.3 | 0.0 |  |  |
| Ridge regression | 389.6 | -0.007 | 0.495 | 0.638 |
| Gradient boosting | 399.0 | -0.0559 | 0.489 | 0.972 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.5%
  P(up) | Gradient boosting        59.2%
  P(up) | historical base rate     52.6%
  expected return (ridge)          -0.43%
  80% range low                    -7.13%
  80% range high                   +6.75%
  daily volatility                 +5.43%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.471 | 0.25 | 1.09 | 1.09 |
| Logistic regression | 0.487 | 0.518 | 0.932 | 0.498 | 0.256 | -0.353 | 1.09 |
| Gradient boosting | 0.507 | 0.518 | 0.711 | 0.505 | 0.267 | 0.353 | 1.09 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 425.2 | 0.0 |  |  |
| Ridge regression | 431.1 | -0.0278 | 0.493 | 0.971 |
| Gradient boosting | 438.9 | -0.0655 | 0.518 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.6%
  P(up) | Gradient boosting        40.2%
  P(up) | historical base rate     51.8%
  expected return (ridge)          +0.30%
  80% range low                    -10.06%
  80% range high                   +11.85%
  daily volatility                 +8.51%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.711, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.533 | 0.792 | 0.46 | 0.25 | 0.914 | 1.061 |
| Logistic regression | 0.536 | 0.533 | 0.449 | 0.529 | 0.25 | 1.159 | 1.061 |
| Gradient boosting | 0.491 | 0.533 | 0.978 | 0.49 | 0.267 | 0.958 | 1.061 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.4 | 0.0 |  |  |
| Ridge regression | 272.9 | 0.0105 | 0.516 | 0.327 |
| Gradient boosting | 281.8 | -0.0546 | 0.52 | 0.97 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.5%
  P(up) | Gradient boosting        67.4%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.05%
  80% range low                    -6.78%
  80% range high                   +7.38%
  daily volatility                 +5.52%
```

Best out-of-sample AUC **0.529**; smallest p-value against a naive baseline 0.327, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-20 to 2026-11-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.479 | 0.251 |  | 1.792 |
| Logistic regression | 0.485 | 0.511 | 0.892 | 0.466 | 0.267 | 1.161 | 1.792 |
| Gradient boosting | 0.507 | 0.511 | 0.585 | 0.479 | 0.269 | 1.454 | 1.792 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 669.0 | 0.0 |  |  |
| Ridge regression | 686.0 | -0.0513 | 0.478 | 0.998 |
| Gradient boosting | 686.2 | -0.0519 | 0.465 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.8%
  P(up) | Gradient boosting        54.4%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +0.74%
  80% range low                    -11.56%
  80% range high                   +14.76%
  daily volatility                 +10.16%
```

Best out-of-sample AUC **0.479**; smallest p-value against a naive baseline 0.585, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 1 | +0.75 | True | 424.97 | +24.4% | +34.4% | +22.4% | -2.5% | 25.2 | 420.58 | 436.63 | 403.12 | -4.2% | 23 | 9673.0 | 402.0 |  |
| XOM | 2 | +0.75 | True | 162.11 | +64.8% | +9.8% | +26.4% | -12.9% | 13.2 | 158.22 | 176.7 | 150.45 | -4.9% | 63 | 9968.0 | 490.0 |  |
| LLY | 3 | +0.74 | True | 1376.94 | +32.4% | +29.7% | +29.1% | -4.6% | 27.6 | 1294.66 | 1446.39 | 1212.27 | -6.4% | 7 | 9063.0 | 577.0 |  |
| AMD | 4 | +0.70 | True | 463.70 | +132.1% | -11.1% | +91.8% | -28.6% | 26.1 | 421.02 | 586.47 | 335.66 | -20.3% | 11 | 4631.0 | 939.0 |  |
| KO | 5 | +0.64 | True | 93.98 | +32.1% | +22.0% | +17.8% | -5.0% | 27.0 | 92.29 | 99.13 | 88.7 | -3.9% | 108 | 9967.0 | 387.0 |  |
| JNJ | 6 | +0.52 | True | 265.81 | +34.2% | +20.4% | +25.2% | -6.5% | 23.2 | 259.27 | 284.9 | 246.19 | -5.0% | 38 | 9852.0 | 497.0 |  |
| AAPL | 7 | +0.51 | True | 351.19 | +23.9% | +11.6% | +21.9% | -2.0% | 33.2 | 350.17 | 359.26 | 334.22 | -4.6% | 28 | 9805.0 | 447.0 |  |
| MSFT | 8 | +0.44 | True | 475.46 | +6.8% | +8.1% | +28.2% | -14.3% | 19.6 | 459.48 | 555.84 | 427.54 | -7.0% | 21 | 9649.0 | 671.0 |  |
| PG | 9 | +0.43 | True | 172.02 | +12.2% | +23.9% | +20.8% | -0.7% | 23.4 | 169.49 | 173.58 | 163.68 | -3.4% | 59 | 10000.0 | 343.0 |  |
| JPM | 10 | +0.32 | True | 324.11 | +9.7% | +8.7% | +22.6% | -10.8% | 12.7 | 316.59 | 352.81 | 301.56 | -4.7% | 31 | 9814.0 | 466.0 |  |
| LIN | 11 | +0.31 | True | 523.75 | +27.0% | +6.3% | +16.9% | -3.9% | 26.6 | 519.94 | 533.68 | 500.69 | -3.7% | 19 | 9879.0 | 366.0 |  |
| COST | 12 | +0.20 | True | 1077.06 | +11.5% | +16.4% | +19.1% | -1.9% | 43.4 | 1060.38 | 1100.01 | 1024.82 | -3.4% | 9 | 9543.0 | 320.0 |  |
| AMT | 13 | +0.09 | True | 182.17 | +7.8% | +0.2% | +31.0% | -6.5% | 26.2 | 180.3 | 195.25 | 170.53 | -5.4% | 55 | 9917.0 | 537.0 |  |
| AMZN | 14 | +0.04 | True | 262.48 | +3.1% | +2.3% | +35.1% | -7.6% | 24.0 | 259.47 | 271.41 | 238.77 | -8.0% | 38 | 9860.0 | 786.0 |  |
| BE | 15 | -0.08 | True | 227.22 | +86.0% | -25.0% | +118.9% | -34.3% | 42.0 | 223.11 | 227.67 | 177.43 | -20.5% | 21 | 4685.0 | 959.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 101 trading days of history, needs 252); SPCX (only 119 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.6 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.0 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.6 | 2.4 | 1.4 | 5.3 | 6.2 | 4.7 | 1.5 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.2 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.3 | 3.9 | 2.1 | 4.3 | 4.8 | 4.4 |
| FSLR | 4.5 | 3.4 | 2.7 | 0.4 | 4.0 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.6 | 5.3 | 7.1 | 4.7 | 2.9 |
| TSLA | 4.5 | 3.9 | 2.5 | 0.0 | 4.6 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.1 | 2.2 | 4.3 | 4.8 | 5.7 |
| IBM | 4.5 | 3.8 | 5.4 | 2.6 | 0.9 | 1.5 | 4.8 | 2.9 |
| GEV | 4.5 | 3.3 | 2.3 | 1.1 | 5.9 | 6.3 | 4.7 | 1.3 |
| CEG | 4.5 | 3.7 | 2.7 | 1.2 | 4.3 | 5.4 | 4.7 | 1.4 |
| VST | 4.5 | 3.5 | 2.4 | 0.3 | 5.2 | 6.0 | 4.7 | 0.3 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.1 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.6 | 1.0 | 0.0 | 13.0 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.4 | 6.7 | 8.1 | 1.2 | 3.7 | 4.9 | 9.1 |
| XOM | 4.5 | 6.4 | 0.0 | 18.1 | -0.7 | -1.3 | -0.0 | 20.3 |
| UNH | 4.5 | 5.0 | 7.1 | 3.1 | 0.3 | 1.2 | 4.8 | 3.5 |
| COST | 4.5 | 8.2 | 22.5 | 17.9 | -0.9 | -1.4 | 5.1 | 20.1 |
| TLT | 4.5 | 12.7 | 18.7 | 30.0 | 0.2 | 1.4 | 5.4 | 21.5 |
| GLD | 4.5 | 6.0 | 5.1 | 4.1 | 1.8 | 4.2 | 4.8 | 4.6 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 29.9% | 1.75 | 12.62 | 13.0% | BE |
| Inverse volatility | 19.6% | 2.09 | 16.55 | 7.6% | TSM |
| Risk parity | 14.5% | 2.43 | 20.97 | 5.4% | TLT |
| Minimum variance | 9.1% | 2.89 | 6.79 | 21.5% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.71: they tend to fall together
- NVDA and TSM have correlation 0.70: they tend to fall together
- ETN and GEV have correlation 0.74: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-01):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +58.2% | +29.9% | 1.69 | -24.5% |
| Inverse volatility | +40.0% | +21.4% | 1.68 | -16.3% |
| Risk parity | +30.6% | +16.4% | 1.71 | -11.4% |
| Minimum variance | +12.8% | +10.2% | 1.24 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,076 stock-days (18 watchlist stocks, 2021-12-03 to 2026-12-01), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 811 | -5.2% | +0.31% | 50% |
| down 1-3% | 2924 | -1.7% | +0.06% | 52% |
| within 1% | 10973 | +0.0% | +0.01% | 50% |
| up 1-3% | 3399 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 969 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-01 to 2026-11-30 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.0% a year (worst drawdown -41.1%) against +38.8% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.04 (95% block-bootstrap CI [-0.19, +0.09]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +38.8% | 35.2% | 1.11 | -42.1% |
| Board on the pre-market price | +36.0% | 34.5% | 1.06 | -41.1% |
| Equal-weight watchlist | +43.6% | 35.7% | 1.19 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
