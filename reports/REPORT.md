# stocklab report
Generated 2026-12-10 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-09 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 257.55 | -0.7% | -3.5% | 3/18 | 2/15 | 256.39 | 268.28 | 238.69 | buy rank 3/18; +4% vs 200-day average; MACD bearish, distribution days |
| IBM | BUY | 283.59 | -0.9% | +16.0% | 4/18 | 0/15 | 248.91 | 286.76 | 229.78 | buy rank 4/18; +17% vs 200-day average; no sell warnings |
| SPCX | AVOID* | 137.98 | +2.1% | -2.9% | 5/18 | 3/10 |  |  |  | -4% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 125 days of history) |
| SKHY | AVOID* | 133.79 | +4.7% | -0.4% | 15/18 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 107 days of history) |
| AMD | REDUCE | 437.85 | +4.5% | -13.9% | 1/18 | 6/15 |  |  |  | -1% vs 200-day average; below 50-day, below 200-day, 20%+ off high, below chandelier stop |
| DELL | REDUCE | 354.01 | +3.5% | +2.2% | 2/18 | 6/15 |  |  |  | -2% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 341.43 | +1.1% | -12.1% | 6/18 | 8/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | REDUCE | 336.56 | +2.3% | -6.0% | 7/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 741.49 | +0.3% | -10.6% | 9/18 | 7/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 137.04 | +4.6% | +2.3% | 10/18 | 7/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 193.59 | +2.6% | -0.1% | 12/18 | 7/15 |  |  |  | -14% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 278.59 | -0.5% | -2.5% | 13/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 153.88 | +4.8% | -0.5% | 14/18 | 6/15 |  |  |  | -20% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 192.18 | +6.1% | -11.4% | 17/18 | 7/15 |  |  |  | -27% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSLA | SELL | 349.02 | -4.3% | -7.7% | 8/18 | 9/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| CEG | SELL | 242.32 | +0.9% | -12.1% | 11/18 | 10/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 132.82 | +2.3% | -25.5% | 16/18 | 11/15 |  |  |  | -34% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 146.32 | +0.9% | -23.6% | 18/18 | 9/15 |  |  |  | -29% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-08 to 2026-12-09): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +36.2% | 34.5% | 1.07 | -46.3% | 99% | 6.7 |
| Equal-weight watchlist | +43.3% | 35.1% | 1.20 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.3% | 17.3% | 0.81 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.13, 95% block-bootstrap CI [-0.65, +0.38].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 260 | 55 | +0.7% | 51% | 0.41 |
| HOLD | 130 | 44 | -1.9% | 39% | 0.09 |
| WATCH | 165 | 52 | -0.0% | 52% | 0.99 |
| AVOID | 39 | 21 | -1.0% | 62% | 0.58 |
| REDUCE | 160 | 49 | +0.4% | 49% | 0.85 |
| SELL | 87 | 37 | +0.1% | 41% | 0.95 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 192.18 on 2026-12-09)
  RSI 43 | -60.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                262.48  (price is below, -26.8%)
    50-day SMA                 256.57  (price is below, -25.1%)
    Chandelier stop            172.90  (price is above, +11.2%)
```

```
AMD  REDUCE  (score 6/15, close 437.85 on 2026-12-09)
  RSI 45 | -32.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 519.68  (price is below, -15.7%)
    Chandelier stop            480.32  (price is below, -8.8%)
    200-day SMA                443.74  (price is below, -1.3%)
```

```
NVDA  EXIT  (score 11/15, close 132.82 on 2026-12-09)
  RSI 34 | -44.4% from 52-week high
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
    200-day SMA                200.32  (price is below, -33.7%)
    50-day SMA                 188.68  (price is below, -29.6%)
    Chandelier stop            147.65  (price is below, -10.0%)
```

```
MRVL  REDUCE  (score 6/15, close 153.88 on 2026-12-09)
  RSI 47 | -51.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 196.05  (price is below, -21.5%)
    200-day SMA                192.56  (price is below, -20.1%)
    Chandelier stop            134.23  (price is above, +14.6%)
```

```
GOOG  REDUCE  (score 7/15, close 278.59 on 2026-12-09)
  RSI 43 | -30.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                332.59  (price is below, -16.2%)
    50-day SMA                 304.73  (price is below, -8.6%)
    Chandelier stop            271.60  (price is above, +2.6%)
```

```
FSLR  EXIT  (score 9/15, close 146.32 on 2026-12-09)
  RSI 38 | -54.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                206.21  (price is below, -29.0%)
    Chandelier stop            173.11  (price is below, -15.5%)
    50-day SMA                 168.92  (price is below, -13.4%)
```

```
SKHY  WATCH  (score 3/10, close 133.79 on 2026-12-09)
  RSI 51 | -32.6% from high since listing
  Only 107 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 143.07  (price is below, -6.5%)
    Chandelier stop            116.29  (price is above, +15.1%)
```

```
ETN  REDUCE  (score 7/15, close 336.56 on 2026-12-09)
  RSI 46 | -26.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                392.45  (price is below, -14.2%)
    50-day SMA                 370.99  (price is below, -9.3%)
    Chandelier stop            321.28  (price is above, +4.8%)
```

```
TSLA  EXIT  (score 9/15, close 349.02 on 2026-12-09)
  RSI 38 | -28.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 382.27  (price is below, -8.7%)
    200-day SMA                380.46  (price is below, -8.3%)
    Chandelier stop            370.79  (price is below, -5.9%)
```

```
SPCX  WATCH  (score 3/10, close 137.98 on 2026-12-09)
  RSI 51 | -34.7% from high since listing
  Only 125 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 143.94  (price is below, -4.1%)
    Chandelier stop            124.20  (price is above, +11.1%)
```

```
AMZN  HOLD  (score 2/15, close 257.55 on 2026-12-09)
  RSI 50 | -9.3% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.39  (price is above, +0.5%)
    Chandelier stop            248.78  (price is above, +3.5%)
    200-day SMA                248.21  (price is above, +3.8%)
```

```
IBM  HOLD  (score 0/15, close 283.59 on 2026-12-09)
  RSI 71 | -12.6% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            261.64  (price is above, +8.4%)
    50-day SMA                 242.32  (price is above, +17.0%)
    200-day SMA                241.63  (price is above, +17.4%)
```

```
GEV  REDUCE  (score 7/15, close 741.49 on 2026-12-09)
  RSI 43 | -36.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                947.90  (price is below, -21.8%)
    50-day SMA                 852.36  (price is below, -13.0%)
    Chandelier stop            725.99  (price is above, +2.1%)
```

```
CEG  EXIT  (score 10/15, close 242.32 on 2026-12-09)
  RSI 44 | -35.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                275.14  (price is below, -11.9%)
    50-day SMA                 262.36  (price is below, -7.6%)
    Chandelier stop            248.89  (price is below, -2.6%)
```

```
VST  REDUCE  (score 7/15, close 137.04 on 2026-12-09)
  RSI 56 | -23.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                148.77  (price is below, -7.9%)
    50-day SMA                 137.90  (price is below, -0.6%)
    Chandelier stop            118.40  (price is above, +15.7%)
```

```
DELL  REDUCE  (score 6/15, close 354.01 on 2026-12-09)
  RSI 49 | -39.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 418.70  (price is below, -15.5%)
    200-day SMA                360.51  (price is below, -1.8%)
    Chandelier stop            293.85  (price is above, +20.5%)
```

```
TSM  REDUCE  (score 8/15, close 341.43 on 2026-12-09)
  RSI 41 | -29.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 402.30  (price is below, -15.1%)
    200-day SMA                401.86  (price is below, -15.0%)
    Chandelier stop            360.82  (price is below, -5.4%)
```

```
BE  REDUCE  (score 7/15, close 193.59 on 2026-12-09)
  RSI 49 | -44.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                226.34  (price is below, -14.5%)
    50-day SMA                 214.81  (price is below, -9.9%)
    Chandelier stop            173.09  (price is above, +11.8%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1083 | +0.53% | +0.71% | -0.18% | 0.175 | 0.765 | 39% | 36% | weak (not significant) |
| below_sma50 | 21d | 1071 | +2.46% | +3.07% | -0.61% | 0.056 | 0.561 | 39% | 36% | weak (not significant) |
| below_sma50 | 63d | 1013 | +8.50% | +9.94% | -1.44% | 0.034 | 0.561 | 39% | 36% | weak (not significant) |
| below_sma200 | 5d | 531 | +0.89% | +0.64% | +0.25% | 0.827 | 1.000 | 36% | 36% | no edge |
| below_sma200 | 21d | 520 | +1.87% | +2.82% | -0.95% | 0.041 | 0.561 | 36% | 36% | weak (not significant) |
| below_sma200 | 63d | 483 | +9.38% | +8.90% | +0.48% | 0.678 | 1.000 | 36% | 36% | no edge |
| death_cross | 5d | 158 | +1.41% | +0.71% | +0.70% | 0.915 | 1.000 | 34% | 36% | no edge |
| death_cross | 21d | 152 | +3.45% | +3.00% | +0.44% | 0.677 | 1.000 | 34% | 36% | no edge |
| death_cross | 63d | 139 | +14.82% | +9.49% | +5.33% | 0.989 | 1.000 | 34% | 36% | no edge |
| rsi_divergence | 5d | 505 | +0.43% | +0.79% | -0.36% | 0.090 | 0.597 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 501 | +3.13% | +3.46% | -0.34% | 0.282 | 0.884 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.38% | -0.56% | 0.321 | 0.884 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.78% | +1.05% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.68% | +3.37% | +0.31% | 0.723 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.28% | -0.93% | 0.183 | 0.765 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1633 | +1.03% | +0.74% | +0.29% | 0.976 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1600 | +3.49% | +3.21% | +0.28% | 0.793 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1533 | +10.96% | +10.52% | +0.44% | 0.752 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1063 | +0.85% | +0.73% | +0.11% | 0.723 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1054 | +2.59% | +3.20% | -0.61% | 0.068 | 0.561 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1008 | +10.03% | +10.63% | -0.60% | 0.251 | 0.884 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 776 | +1.23% | +0.71% | +0.52% | 0.986 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 746 | +3.44% | +3.05% | +0.39% | 0.787 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 690 | +12.48% | +9.89% | +2.60% | 0.992 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.94% | +0.84% | +1.10% | 1.000 | 1.000 | 50% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.01% | +3.75% | -0.73% | 0.185 | 0.765 | 50% | 36% | weak (not significant) |
| drawdown_20 | 63d | 378 | +13.52% | +12.66% | +0.86% | 0.714 | 1.000 | 50% | 36% | no edge |
| volatility_spike | 5d | 359 | +0.99% | +0.77% | +0.23% | 0.741 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 346 | +2.97% | +3.35% | -0.38% | 0.309 | 0.884 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.12% | -0.38% | 0.418 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1364 | +1.03% | +0.73% | +0.30% | 0.963 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1337 | +3.59% | +3.20% | +0.39% | 0.854 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1281 | +11.63% | +10.57% | +1.06% | 0.919 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 107 trading days of history, needs 452); SPCX (only 125 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +33.7% | +16.3% | -63.2% | +99.1% | 0.65 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -47.1% | -74.0% | +90.3% | -0.25 | 2 | 76% | -0.90 | [-1.81, -0.21] | 0.03 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.6% | 0.40 | 10 | 50% | -0.25 | [-1.29, +0.73] | 0.63 |
| MACD > signal | +23.3% | +11.5% | -70.4% | +68.4% | 0.50 | 23 | 51% | -0.15 | [-1.23, +1.00] | 0.80 |
| RSI 30/70 | -1.5% | -0.8% | -50.3% | +45.7% | 0.21 | 1 | 20% | -0.44 | [-1.98, +1.12] | 0.53 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.5% | 0.26 | 10 | 54% | -0.39 | [-1.43, +0.60] | 0.46 |
| Volume breakout | +91.8% | +40.3% | -55.7% | +62.0% | 0.85 | 4 | 40% | +0.20 | [-0.92, +1.32] | 0.72 |

### AMD (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +540.2% | +55.8% | -63.0% | +59.5% | 1.04 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +310.5% | +40.1% | -39.1% | +50.6% | 0.92 | 1 | 67% | -0.12 | [-0.66, +0.35] | 0.61 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.33 | [-0.92, +0.17] | 0.23 |
| MACD > signal | +232.6% | +33.2% | -42.4% | +42.7% | 0.88 | 40 | 51% | -0.16 | [-0.74, +0.38] | 0.58 |
| RSI 30/70 | +26.2% | +5.7% | -54.7% | +34.9% | 0.33 | 3 | 35% | -0.71 | [-1.66, +0.22] | 0.13 |
| Trailing stop 20% | +185.9% | +28.5% | -58.9% | +51.8% | 0.74 | 11 | 73% | -0.30 | [-0.78, +0.14] | 0.21 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.24 | [-0.94, +0.42] | 0.49 |

### NVDA (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +947.8% | +75.3% | -47.5% | +51.9% | 1.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.20 | [-0.66, +0.23] | 0.36 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.23 | [-0.91, +0.42] | 0.53 |
| MACD > signal | +114.6% | +20.0% | -53.5% | +34.8% | 0.70 | 40 | 52% | -0.64 | [-1.39, +0.04] | 0.08 |
| RSI 30/70 | -1.7% | -0.4% | -33.1% | +22.4% | 0.08 | 1 | 5% | -1.25 | [-2.23, -0.28] | 0.02 |
| Trailing stop 20% | +819.9% | +69.9% | -36.6% | +44.9% | 1.40 | 7 | 90% | +0.07 | [-0.35, +0.49] | 0.76 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.18 | [-1.08, +0.62] | 0.71 |

### MRVL (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +250.4% | +34.9% | -61.3% | +68.6% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +49.8% | +10.1% | -65.2% | +59.3% | 0.46 | 2 | 70% | -0.32 | [-0.76, +0.10] | 0.16 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.29 | [-0.91, +0.29] | 0.36 |
| MACD > signal | +122.4% | +21.0% | -62.5% | +50.5% | 0.62 | 43 | 51% | -0.15 | [-0.87, +0.54] | 0.69 |
| RSI 30/70 | +60.2% | +11.9% | -32.1% | +32.4% | 0.51 | 2 | 21% | -0.26 | [-1.10, +0.67] | 0.58 |
| Trailing stop 20% | +86.7% | +16.1% | -53.3% | +56.8% | 0.54 | 15 | 75% | -0.23 | [-0.73, +0.26] | 0.36 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.25 | [-1.07, +0.55] | 0.56 |

### GOOG (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +179.2% | +27.8% | -33.8% | +32.0% | 0.93 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.05 | [-0.43, +0.49] | 0.82 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.18 | [-0.88, +0.47] | 0.59 |
| MACD > signal | +30.9% | +6.7% | -25.4% | +22.2% | 0.40 | 43 | 51% | -0.53 | [-1.18, +0.12] | 0.14 |
| RSI 30/70 | +26.9% | +5.9% | -20.4% | +19.0% | 0.40 | 4 | 27% | -0.53 | [-1.28, +0.33] | 0.18 |
| Trailing stop 20% | +62.9% | +12.4% | -40.4% | +29.5% | 0.54 | 6 | 90% | -0.38 | [-0.83, -0.02] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.06 | [-0.74, +0.79] | 0.89 |

### FSLR (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +7.4% | +1.7% | -60.0% | +55.4% | 0.30 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +3.3% | +0.8% | -51.1% | +41.5% | 0.22 | 4 | 57% | -0.08 | [-0.70, +0.48] | 0.81 |
| Close > 50-day SMA | +22.0% | +4.9% | -46.8% | +40.1% | 0.31 | 29 | 48% | +0.01 | [-0.55, +0.61] | 0.96 |
| MACD > signal | -61.4% | -20.3% | -74.1% | +40.8% | -0.35 | 48 | 50% | -0.66 | [-1.33, -0.04] | 0.05 |
| RSI 30/70 | +25.2% | +5.5% | -42.8% | +31.1% | 0.32 | 2 | 29% | +0.02 | [-0.92, +0.78] | 0.96 |
| Trailing stop 20% | -7.5% | -1.8% | -57.9% | +45.2% | 0.18 | 12 | 67% | -0.12 | [-0.64, +0.37] | 0.64 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.30 | [-1.07, +0.47] | 0.47 |

### ETN (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +166.6% | +26.4% | -34.5% | +34.6% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.39 | [-0.81, -0.03] | 0.05 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.41 | [-1.02, +0.23] | 0.20 |
| MACD > signal | +31.0% | +6.7% | -26.5% | +22.6% | 0.40 | 48 | 51% | -0.45 | [-1.13, +0.24] | 0.22 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.49 | [-1.46, +0.63] | 0.33 |
| Trailing stop 20% | +193.3% | +29.3% | -23.6% | +30.7% | 0.99 | 2 | 93% | +0.14 | [-0.09, +0.42] | 0.29 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.50 | [-1.31, +0.34] | 0.24 |

### TSLA (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +21.2% | +4.7% | -62.5% | +58.8% | 0.37 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -37.5% | -10.6% | -62.7% | +40.5% | -0.08 | 4 | 47% | -0.45 | [-1.28, +0.39] | 0.29 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | +0.03 | [-0.73, +0.82] | 0.95 |
| MACD > signal | +344.6% | +42.8% | -39.4% | +41.1% | 1.07 | 41 | 51% | +0.70 | [+0.08, +1.41] | 0.04 |
| RSI 30/70 | +35.5% | +7.5% | -52.7% | +41.4% | 0.38 | 4 | 44% | +0.01 | [-0.72, +0.70] | 0.98 |
| Trailing stop 20% | +10.5% | +2.4% | -47.9% | +45.9% | 0.28 | 11 | 71% | -0.09 | [-0.73, +0.57] | 0.78 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.07 | [-0.91, +1.02] | 0.89 |

### AMZN (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +118.1% | +20.5% | -32.4% | +34.1% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +32.4% | +6.9% | -41.4% | +28.3% | 0.38 | 2 | 75% | -0.34 | [-0.97, +0.24] | 0.26 |
| Close > 50-day SMA | +20.3% | +4.5% | -45.5% | +23.3% | 0.31 | 36 | 63% | -0.41 | [-1.11, +0.27] | 0.25 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.67 | [-1.35, +0.02] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.12 | [-0.63, +0.85] | 0.75 |
| Trailing stop 20% | +81.2% | +15.3% | -27.6% | +30.4% | 0.62 | 3 | 88% | -0.10 | [-0.43, +0.23] | 0.55 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.59 | [-1.50, +0.23] | 0.19 |

### IBM (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +167.8% | +26.5% | -37.5% | +32.1% | 0.90 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +71.6% | +13.8% | -28.7% | +22.7% | 0.68 | 2 | 71% | -0.21 | [-0.89, +0.50] | 0.55 |
| Close > 50-day SMA | +67.2% | +13.1% | -43.2% | +25.9% | 0.61 | 28 | 61% | -0.29 | [-0.75, +0.30] | 0.26 |
| MACD > signal | +144.1% | +23.8% | -43.1% | +24.6% | 1.00 | 30 | 51% | +0.10 | [-0.50, +0.86] | 0.77 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.58 | [-0.43, +1.54] | 0.25 |
| Trailing stop 20% | +103.3% | +18.5% | -45.9% | +30.9% | 0.71 | 3 | 92% | -0.19 | [-0.43, +0.02] | 0.10 |
| Volume breakout | +62.1% | +12.2% | -30.9% | +17.5% | 0.74 | 11 | 41% | -0.15 | [-1.07, +0.75] | 0.74 |

### GEV (2025-01-13 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +94.7% | +41.9% | -40.4% | +56.6% | 0.90 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.9% | -38.3% | +53.7% | 1.10 | 1 | 94% | +0.19 | [-0.02, +0.50] | 0.13 |
| Close > 50-day SMA | +79.1% | +35.8% | -32.7% | +42.9% | 0.93 | 15 | 61% | +0.03 | [-0.61, +0.62] | 0.95 |
| MACD > signal | +48.3% | +23.0% | -34.8% | +41.8% | 0.71 | 17 | 47% | -0.20 | [-0.98, +0.65] | 0.64 |
| RSI 30/70 | +15.4% | +7.8% | -40.4% | +36.7% | 0.39 | 1 | 34% | -0.51 | [-1.62, +0.64] | 0.37 |
| Trailing stop 20% | +44.2% | +21.2% | -45.9% | +49.1% | 0.64 | 5 | 84% | -0.26 | [-0.87, +0.23] | 0.33 |
| Volume breakout | +24.5% | +12.2% | -24.6% | +32.8% | 0.52 | 3 | 34% | -0.38 | [-1.64, +0.78] | 0.56 |

### CEG (2022-11-02 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +164.9% | +26.9% | -50.7% | +49.4% | 0.73 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.0% | -50.7% | +43.1% | 0.60 | 3 | 71% | -0.13 | [-0.61, +0.28] | 0.55 |
| Close > 50-day SMA | +128.2% | +22.4% | -43.6% | +37.0% | 0.73 | 49 | 56% | +0.00 | [-0.52, +0.55] | 1.00 |
| MACD > signal | +15.4% | +3.6% | -48.1% | +37.0% | 0.28 | 42 | 49% | -0.45 | [-1.07, +0.22] | 0.16 |
| RSI 30/70 | +79.5% | +15.4% | -28.7% | +32.8% | 0.60 | 3 | 38% | -0.13 | [-0.89, +0.60] | 0.75 |
| Trailing stop 20% | +72.2% | +14.2% | -56.7% | +44.0% | 0.52 | 9 | 84% | -0.21 | [-0.65, +0.19] | 0.34 |
| Volume breakout | +86.0% | +16.4% | -30.0% | +30.4% | 0.65 | 9 | 38% | -0.08 | [-0.74, +0.64] | 0.83 |

### VST (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +549.5% | +56.3% | -48.8% | +52.4% | 1.12 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +478.3% | +52.1% | -48.8% | +43.8% | 1.18 | 3 | 66% | +0.06 | [-0.26, +0.50] | 0.78 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.65 | [-1.28, -0.03] | 0.04 |
| MACD > signal | +77.3% | +14.7% | -49.0% | +37.3% | 0.56 | 47 | 51% | -0.56 | [-1.20, +0.12] | 0.09 |
| RSI 30/70 | +208.5% | +30.9% | -27.3% | +27.6% | 1.11 | 3 | 22% | -0.01 | [-0.83, +0.78] | 0.98 |
| Trailing stop 20% | +249.1% | +34.8% | -56.3% | +44.4% | 0.90 | 9 | 86% | -0.22 | [-0.67, +0.23] | 0.34 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.06 | [-0.71, +0.97] | 0.89 |

### DELL (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +989.1% | +76.9% | -59.6% | +59.9% | 1.24 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +436.5% | +49.4% | -52.7% | +53.1% | 1.01 | 3 | 70% | -0.23 | [-0.72, +0.19] | 0.31 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.28 | [-0.21, +0.77] | 0.28 |
| MACD > signal | +169.5% | +26.7% | -57.7% | +43.6% | 0.75 | 45 | 53% | -0.49 | [-1.15, +0.17] | 0.16 |
| RSI 30/70 | +182.1% | +28.1% | -25.6% | +30.5% | 0.96 | 4 | 28% | -0.28 | [-1.16, +0.60] | 0.52 |
| Trailing stop 20% | +1051.1% | +79.3% | -55.9% | +51.4% | 1.38 | 7 | 80% | +0.14 | [-0.26, +0.57] | 0.53 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.17 | [-0.90, +0.44] | 0.61 |

### TSM (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +402.5% | +47.0% | -36.8% | +40.6% | 1.15 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +134.4% | +22.6% | -36.8% | +37.5% | 0.73 | 2 | 83% | -0.42 | [-0.93, +0.01] | 0.07 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.19 | [-0.81, +0.43] | 0.54 |
| MACD > signal | +100.8% | +18.1% | -32.1% | +28.8% | 0.72 | 45 | 50% | -0.43 | [-1.04, +0.15] | 0.16 |
| RSI 30/70 | +26.6% | +5.8% | -23.0% | +19.8% | 0.38 | 3 | 14% | -0.77 | [-1.61, +0.15] | 0.08 |
| Trailing stop 20% | +314.7% | +40.5% | -30.6% | +37.2% | 1.10 | 5 | 91% | -0.05 | [-0.41, +0.27] | 0.76 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.50 | [-1.38, +0.31] | 0.20 |

### BE (2022-09-27 to 2026-12-09)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +793.7% | +68.7% | -66.5% | +91.7% | 1.01 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +385.8% | +45.9% | -67.6% | +76.7% | 0.87 | 5 | 62% | -0.14 | [-0.76, +0.43] | 0.62 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.15 | [-0.66, +0.43] | 0.57 |
| MACD > signal | +140.4% | +23.3% | -60.0% | +66.2% | 0.63 | 42 | 51% | -0.38 | [-1.15, +0.19] | 0.27 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.32 | [-1.24, +0.52] | 0.47 |
| Trailing stop 20% | +110.3% | +19.4% | -66.5% | +74.1% | 0.59 | 19 | 60% | -0.42 | [-0.94, +0.07] | 0.10 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.27 | [-1.05, +0.42] | 0.49 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 107 trading days of history, needs 452); SPCX (only 125 trading days of history, needs 452).

### ALAB

Walk-forward test on 232 unseen days (2026-01-07 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.517 | 0.517 | 0.526 | 0.463 | 0.25 | 0.681 | 0.682 |
| Logistic regression | 0.496 | 0.517 | 0.765 | 0.499 | 0.257 | 0.296 | 0.682 |
| Gradient boosting | 0.487 | 0.517 | 0.838 | 0.475 | 0.278 | 0.583 | 0.682 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.6 | 0.0 |  |  |
| Ridge regression | 685.1 | -0.0408 | 0.474 | 0.894 |
| Gradient boosting | 702.1 | -0.0932 | 0.457 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.2%
  P(up) | Gradient boosting        43.8%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.85%
  80% range low                    -8.66%
  80% range high                   +13.57%
  daily volatility                 +8.50%
```

Best out-of-sample AUC **0.499**; smallest p-value against a naive baseline 0.765, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.527 | 0.618 | 0.476 | 0.25 | 1.066 | 1.001 |
| Logistic regression | 0.489 | 0.527 | 0.967 | 0.483 | 0.257 | 0.61 | 1.001 |
| Gradient boosting | 0.5 | 0.527 | 0.907 | 0.514 | 0.262 | 0.675 | 1.001 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 419.5 | 0.0 |  |  |
| Ridge regression | 423.5 | -0.0189 | 0.485 | 0.829 |
| Gradient boosting | 430.2 | -0.0513 | 0.496 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      62.1%
  P(up) | Gradient boosting        67.7%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +1.02%
  80% range low                    -7.17%
  80% range high                   +9.94%
  daily volatility                 +6.60%
```

Best out-of-sample AUC **0.514**; smallest p-value against a naive baseline 0.829, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.523 | 0.251 | 0.331 | 0.331 |
| Logistic regression | 0.493 | 0.513 | 0.837 | 0.508 | 0.257 | 0.272 | 0.331 |
| Gradient boosting | 0.487 | 0.513 | 0.892 | 0.482 | 0.27 | 0.164 | 0.331 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.2 | 0.0 |  |  |
| Ridge regression | 313.6 | -0.009 | 0.502 | 0.601 |
| Gradient boosting | 319.8 | -0.0496 | 0.515 | 0.815 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.6%
  P(up) | Gradient boosting        41.3%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.27%
  80% range low                    -9.26%
  80% range high                   +10.80%
  daily volatility                 +7.79%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.601, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.466 | 0.249 | 0.835 | 0.836 |
| Logistic regression | 0.522 | 0.538 | 0.792 | 0.54 | 0.254 | 0.539 | 0.836 |
| Gradient boosting | 0.54 | 0.538 | 0.483 | 0.527 | 0.265 | 0.577 | 0.836 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 493.5 | 0.0 |  |  |
| Ridge regression | 499.0 | -0.0224 | 0.529 | 0.895 |
| Gradient boosting | 502.5 | -0.0368 | 0.504 | 0.945 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.9%
  P(up) | Gradient boosting        54.0%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +1.33%
  80% range low                    -7.10%
  80% range high                   +10.53%
  daily volatility                 +6.78%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.511 | 0.511 | 0.517 | 0.5 | 0.251 | 0.89 | 0.89 |
| Logistic regression | 0.549 | 0.511 | 0.04 | 0.538 | 0.253 | 0.45 | 0.89 |
| Gradient boosting | 0.498 | 0.511 | 0.739 | 0.53 | 0.263 | 0.119 | 0.89 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.6 | 0.0 |  |  |
| Ridge regression | 208.0 | -0.0238 | 0.513 | 0.96 |
| Gradient boosting | 210.3 | -0.0463 | 0.516 | 0.975 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.8%
  P(up) | Gradient boosting        52.4%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.18%
  80% range low                    -3.21%
  80% range high                   +3.68%
  daily volatility                 +2.68%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.040, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.463 | 0.25 |  | -0.136 |
| Logistic regression | 0.527 | 0.518 | 0.351 | 0.536 | 0.25 | -0.249 | -0.136 |
| Gradient boosting | 0.516 | 0.518 | 0.551 | 0.524 | 0.259 | 0.119 | -0.136 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.8 | 0.0 |  |  |
| Ridge regression | 363.6 | -0.0043 | 0.507 | 0.63 |
| Gradient boosting | 372.7 | -0.0555 | 0.495 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.1%
  P(up) | Gradient boosting        51.4%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.82%
  80% range low                    -5.34%
  80% range high                   +3.91%
  daily volatility                 +3.64%
```

Best out-of-sample AUC **0.536**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.465 | 0.251 | 0.25 | 0.25 |
| Logistic regression | 0.522 | 0.522 | 0.517 | 0.526 | 0.255 | 0.484 | 0.25 |
| Gradient boosting | 0.533 | 0.522 | 0.32 | 0.528 | 0.26 | 0.353 | 0.25 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 253.8 | 0.0 |  |  |
| Ridge regression | 255.8 | -0.0156 | 0.522 | 0.778 |
| Gradient boosting | 260.7 | -0.0547 | 0.487 | 0.974 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.2%
  P(up) | Gradient boosting        55.8%
  P(up) | historical base rate     54.3%
  expected return (ridge)          +0.63%
  80% range low                    -3.75%
  80% range high                   +5.21%
  daily volatility                 +3.48%
```

Best out-of-sample AUC **0.528**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.496 | 0.504 | 0.649 | 0.451 | 0.251 | 0.516 | 0.516 |
| Logistic regression | 0.511 | 0.504 | 0.383 | 0.5 | 0.255 | 0.576 | 0.516 |
| Gradient boosting | 0.535 | 0.504 | 0.08 | 0.53 | 0.263 | 0.875 | 0.516 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 374.1 | 0.0 |  |  |
| Ridge regression | 379.6 | -0.0295 | 0.5 | 0.971 |
| Gradient boosting | 382.0 | -0.0424 | 0.511 | 0.941 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.9%
  P(up) | Gradient boosting        52.2%
  P(up) | historical base rate     50.7%
  expected return (ridge)          +0.90%
  80% range low                    -4.74%
  80% range high                   +6.88%
  daily volatility                 +4.49%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.466 | 0.25 | 0.601 | 0.601 |
| Logistic regression | 0.547 | 0.515 | 0.068 | 0.556 | 0.249 | 1.089 | 0.601 |
| Gradient boosting | 0.5 | 0.515 | 0.766 | 0.518 | 0.264 | -0.205 | 0.601 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.5 | 0.0 |  |  |
| Ridge regression | 216.7 | -0.0199 | 0.564 | 0.895 |
| Gradient boosting | 225.4 | -0.1042 | 0.52 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.6%
  P(up) | Gradient boosting        53.9%
  P(up) | historical base rate     51.4%
  expected return (ridge)          -0.04%
  80% range low                    -3.07%
  80% range high                   +3.08%
  daily volatility                 +2.40%
```

Best out-of-sample AUC **0.556**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.542 | 0.542 | 0.518 | 0.484 | 0.249 | 0.56 | 0.56 |
| Logistic regression | 0.544 | 0.542 | 0.483 | 0.487 | 0.254 | 0.543 | 0.56 |
| Gradient boosting | 0.507 | 0.542 | 0.952 | 0.509 | 0.264 | 0.788 | 0.56 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.3 | 0.0 |  |  |
| Ridge regression | 262.6 | -0.0258 | 0.535 | 0.959 |
| Gradient boosting | 264.3 | -0.0394 | 0.52 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      42.2%
  P(up) | Gradient boosting        31.2%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.03%
  80% range low                    -3.80%
  80% range high                   +3.90%
  daily volatility                 +3.01%
```

Best out-of-sample AUC **0.509**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 227 unseen days (2026-01-14 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.533 | 0.533 | 0.527 | 0.468 | 0.249 | 0.561 | 0.562 |
| Logistic regression | 0.502 | 0.533 | 0.841 | 0.511 | 0.257 | 0.211 | 0.562 |
| Gradient boosting | 0.533 | 0.533 | 0.527 | 0.53 | 0.269 | 0.998 | 0.562 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 346.6 | 0.0 |  |  |
| Ridge regression | 353.6 | -0.0407 | 0.542 | 0.823 |
| Gradient boosting | 361.1 | -0.0854 | 0.524 | 0.933 |

Forecast for the next session:

```
  P(up) | Logistic regression      62.5%
  P(up) | Gradient boosting        62.8%
  P(up) | historical base rate     54.3%
  expected return (ridge)          +1.43%
  80% range low                    -3.94%
  80% range high                   +7.09%
  daily volatility                 +4.24%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 524 unseen days (2024-11-05 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.517 | 0.495 | 0.251 | 0.32 | 0.321 |
| Logistic regression | 0.471 | 0.502 | 0.925 | 0.496 | 0.26 | -0.075 | 0.321 |
| Gradient boosting | 0.479 | 0.502 | 0.863 | 0.472 | 0.274 | -0.104 | 0.321 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.8 | 0.0 |  |  |
| Ridge regression | 359.6 | -0.045 | 0.471 | 0.984 |
| Gradient boosting | 361.4 | -0.0553 | 0.51 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.9%
  P(up) | Gradient boosting        59.9%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.34%
  80% range low                    -3.92%
  80% range high                   +4.80%
  daily volatility                 +3.39%
```

Best out-of-sample AUC **0.496**; smallest p-value against a naive baseline 0.863, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.483 | 0.251 | 0.428 | 0.428 |
| Logistic regression | 0.491 | 0.507 | 0.791 | 0.495 | 0.259 | 0.933 | 0.428 |
| Gradient boosting | 0.535 | 0.507 | 0.108 | 0.538 | 0.264 | 0.898 | 0.428 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.5 | 0.0 |  |  |
| Ridge regression | 392.7 | -0.027 | 0.493 | 0.865 |
| Gradient boosting | 396.4 | -0.0464 | 0.505 | 0.974 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.7%
  P(up) | Gradient boosting        52.5%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.39%
  80% range low                    -3.59%
  80% range high                   +4.54%
  daily volatility                 +3.16%
```

Best out-of-sample AUC **0.538**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.475 | 0.25 | 1.085 | 1.085 |
| Logistic regression | 0.496 | 0.52 | 0.875 | 0.509 | 0.255 | 0.093 | 1.085 |
| Gradient boosting | 0.507 | 0.52 | 0.739 | 0.51 | 0.266 | 0.401 | 1.085 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 426.4 | 0.0 |  |  |
| Ridge regression | 433.3 | -0.0323 | 0.495 | 0.982 |
| Gradient boosting | 440.2 | -0.0656 | 0.522 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.7%
  P(up) | Gradient boosting        46.1%
  P(up) | historical base rate     52.1%
  expected return (ridge)          +0.05%
  80% range low                    -9.10%
  80% range high                   +10.11%
  daily volatility                 +7.48%
```

Best out-of-sample AUC **0.510**; smallest p-value against a naive baseline 0.739, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.529 | 0.529 | 0.517 | 0.46 | 0.25 | 0.954 | 0.955 |
| Logistic regression | 0.529 | 0.529 | 0.517 | 0.532 | 0.251 | 0.896 | 0.955 |
| Gradient boosting | 0.52 | 0.529 | 0.681 | 0.514 | 0.262 | 1.257 | 0.955 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.5 | 0.0 |  |  |
| Ridge regression | 273.3 | 0.009 | 0.518 | 0.353 |
| Gradient boosting | 281.4 | -0.0509 | 0.511 | 0.968 |

Forecast for the next session:

```
  P(up) | Logistic regression      63.0%
  P(up) | Gradient boosting        60.7%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.89%
  80% range low                    -5.18%
  80% range high                   +7.36%
  daily volatility                 +4.85%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.353, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-30 to 2026-12-08).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.489 | 0.511 | 0.857 | 0.471 | 0.251 |  | 1.737 |
| Logistic regression | 0.473 | 0.511 | 0.967 | 0.461 | 0.267 | 0.861 | 1.737 |
| Gradient boosting | 0.485 | 0.511 | 0.892 | 0.479 | 0.27 | 0.84 | 1.737 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.5 | 0.0 |  |  |
| Ridge regression | 688.8 | -0.0554 | 0.456 | 0.997 |
| Gradient boosting | 685.8 | -0.0462 | 0.476 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.9%
  P(up) | Gradient boosting        42.3%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +0.87%
  80% range low                    -10.14%
  80% range high                   +13.23%
  daily volatility                 +9.02%
```

Best out-of-sample AUC **0.479**; smallest p-value against a naive baseline 0.892, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.91 | True | 1407.69 | +42.2% | +24.2% | +29.5% | -2.5% | 27.6 | 1402.34 | 1446.39 | 1324.29 | -5.6% | 7 | 9816.0 | 546.0 |  |
| V | 2 | +0.86 | True | 439.72 | +29.9% | +36.7% | +22.1% | +0.0% | 25.7 | 423.66 | 440.6 | 407.29 | -3.9% | 23 | 9744.0 | 377.0 |  |
| KO | 3 | +0.77 | True | 96.08 | +39.4% | +17.0% | +17.8% | -2.9% | 27.2 | 93.3 | 99.13 | 89.95 | -3.6% | 107 | 9983.0 | 359.0 |  |
| XOM | 4 | +0.71 | True | 163.31 | +44.9% | +9.8% | +25.8% | -12.2% | 13.2 | 162.47 | 169.86 | 155.75 | -4.1% | 61 | 9911.0 | 410.0 |  |
| AAPL | 5 | +0.66 | True | 352.27 | +26.5% | +21.0% | +20.3% | -1.7% | 33.3 | 351.87 | 359.26 | 337.28 | -4.1% | 28 | 9852.0 | 409.0 |  |
| JNJ | 6 | +0.62 | True | 266.58 | +42.2% | +12.9% | +24.7% | -6.2% | 23.6 | 266.49 | 284.9 | 254.32 | -4.6% | 37 | 9860.0 | 450.0 |  |
| PG | 7 | +0.59 | True | 176.53 | +25.2% | +20.1% | +20.1% | -0.3% | 23.7 | 172.33 | 177.43 | 166.95 | -3.1% | 58 | 9995.0 | 312.0 |  |
| MSFT | 8 | +0.49 | True | 457.89 | +11.7% | +15.7% | +30.9% | -17.5% | 18.9 | 441.79 | 523.92 | 409.6 | -7.3% | 22 | 9719.0 | 708.0 |  |
| LIN | 9 | +0.44 | True | 519.96 | +34.9% | +2.8% | +16.5% | -4.3% | 26.6 | 507.29 | 532.04 | 488.9 | -3.6% | 19 | 9639.0 | 349.0 |  |
| COST | 10 | +0.34 | True | 1081.25 | +20.8% | +13.4% | +18.9% | -2.2% | 43.0 | 1080.87 | 1107.25 | 1044.96 | -3.3% | 9 | 9728.0 | 323.0 |  |
| AMZN | 11 | +0.22 | True | 257.55 | +17.6% | +8.2% | +35.2% | -9.3% | 23.6 | 256.39 | 268.28 | 238.69 | -6.9% | 39 | 9999.0 | 691.0 |  |
| AMT | 12 | +0.14 | True | 190.65 | +7.4% | +1.1% | +31.1% | -2.2% | 27.3 | 185.64 | 192.02 | 176.48 | -4.9% | 53 | 9839.0 | 486.0 |  |
| GE | 13 | +0.10 | True | 346.12 | +17.5% | +8.9% | +32.6% | -9.1% | 37.1 | 329.52 | 346.81 | 310.33 | -5.8% | 30 | 9886.0 | 576.0 |  |
| IBM | 14 | -0.25 | True | 283.59 | -18.8% | +5.6% | +36.5% | -12.6% | 21.4 | 248.91 | 286.76 | 229.78 | -7.7% | 40 | 9956.0 | 765.0 |  |
| DELL | 15 | +0.75 | False | 354.01 | +149.2% | -4.0% | +98.3% | -39.8% | 10.1 | 334.03 | 376.93 | 271.61 | -18.7% | 16 | 5345.0 | 999.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 107 trading days of history, needs 252); SPCX (only 125 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.4 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.1 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 1.1 | 5.4 | 6.3 | 4.7 | 1.2 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.8 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.4 | 4.4 | 2.0 | 4.2 | 4.8 | 4.9 |
| FSLR | 4.5 | 3.4 | 2.7 | 0.4 | 3.9 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.5 | 5.3 | 7.1 | 4.7 | 2.9 |
| TSLA | 4.5 | 3.8 | 2.4 | 0.0 | 4.6 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.0 | 2.1 | 4.2 | 4.8 | 5.7 |
| IBM | 4.5 | 3.7 | 5.2 | 2.4 | 1.0 | 1.5 | 4.8 | 2.8 |
| GEV | 4.5 | 3.3 | 2.2 | 1.0 | 5.9 | 6.3 | 4.7 | 1.2 |
| CEG | 4.5 | 3.7 | 2.6 | 1.0 | 4.3 | 5.4 | 4.7 | 1.1 |
| VST | 4.5 | 3.5 | 2.4 | 0.5 | 5.1 | 5.9 | 4.7 | 0.6 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.7 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.8 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.5 | 6.7 | 8.1 | 1.2 | 3.6 | 4.9 | 9.1 |
| XOM | 4.5 | 6.5 | 0.0 | 18.2 | -0.7 | -1.3 | -0.0 | 20.6 |
| UNH | 4.5 | 5.0 | 7.2 | 3.5 | 0.3 | 1.2 | 4.8 | 3.9 |
| COST | 4.5 | 8.3 | 22.5 | 17.9 | -0.8 | -1.4 | 5.2 | 20.2 |
| TLT | 4.5 | 12.9 | 19.3 | 30.0 | 0.1 | 1.3 | 5.4 | 20.9 |
| GLD | 4.5 | 6.0 | 5.1 | 3.9 | 1.8 | 4.1 | 4.8 | 4.4 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.3% | 1.73 | 12.63 | 12.8% | BE |
| Inverse volatility | 19.8% | 2.08 | 16.49 | 7.7% | TSM |
| Risk parity | 14.4% | 2.43 | 20.96 | 5.4% | TLT |
| Minimum variance | 9.0% | 2.91 | 6.82 | 20.9% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.71: they tend to fall together
- ETN and GEV have correlation 0.75: they tend to fall together
- ETN and TSM have correlation 0.70: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-09):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +53.9% | +29.9% | 1.59 | -24.5% |
| Inverse volatility | +37.6% | +21.4% | 1.60 | -16.3% |
| Risk parity | +29.6% | +16.4% | 1.66 | -11.4% |
| Minimum variance | +12.9% | +10.1% | 1.25 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,106 stock-days (18 watchlist stocks, 2021-12-13 to 2026-12-09), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2944 | -1.7% | +0.07% | 52% |
| within 1% | 10962 | +0.0% | +0.02% | 51% |
| up 1-3% | 3398 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-09 to 2026-12-08 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +40.5% a year (worst drawdown -37.7%) against +32.9% (-44.6%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.04, +0.37]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +32.9% | 35.7% | 0.98 | -44.6% |
| Board on the pre-market price | +40.5% | 35.1% | 1.14 | -37.7% |
| Equal-weight watchlist | +42.8% | 35.7% | 1.18 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
