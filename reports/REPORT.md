# stocklab report
Generated 2026-12-09 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-08 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 259.43 | +1.6% | +0.1% | 3/18 | 2/15 | 258.83 | 271.41 | 240.80 | buy rank 3/18; +5% vs 200-day average; MACD bearish, distribution days |
| IBM | BUY | 286.19 | +6.8% | +17.6% | 4/18 | 2/15 | 246.96 | 286.76 | 227.88 | buy rank 4/18; +19% vs 200-day average; death cross |
| SPCX | AVOID* | 135.13 | +5.4% | +0.6% | 6/18 | 3/10 |  |  |  | -6% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 124 days of history) |
| SKHY | AVOID* | 127.75 | +2.5% | +0.3% | 15/18 | 3/10 |  |  |  | -11% vs 50-day average; below 50-day, distribution days, 20%+ off high (provisional: 106 days of history) |
| AMD | REDUCE | 418.96 | -2.3% | -6.7% | 1/18 | 8/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, MACD bearish, 20%+ off high, volatility spike, below chandelier stop |
| DELL | REDUCE | 341.99 | +2.3% | +4.1% | 2/18 | 6/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 337.64 | -0.9% | -10.1% | 5/18 | 8/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| ETN | REDUCE | 329.02 | +0.2% | -3.4% | 8/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 739.55 | +1.1% | -4.5% | 9/18 | 7/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 280.06 | -1.4% | -1.3% | 10/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 131.05 | +1.4% | +5.0% | 12/18 | 7/15 |  |  |  | -12% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 146.79 | +0.1% | +4.0% | 13/18 | 6/15 |  |  |  | -24% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| BE | REDUCE | 188.74 | -3.3% | +8.9% | 14/18 | 7/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 181.20 | -2.9% | -5.0% | 17/18 | 7/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSLA | SELL | 364.70 | -0.9% | +1.8% | 7/18 | 9/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| CEG | SELL | 240.12 | -1.3% | -3.8% | 11/18 | 10/15 |  |  |  | -13% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 129.86 | -0.8% | -30.3% | 16/18 | 11/15 |  |  |  | -35% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high, volatility spike, below chandelier stop |
| FSLR | SELL | 145.04 | -1.4% | -27.9% | 18/18 | 9/15 |  |  |  | -30% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-07 to 2026-12-08): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +42.0% | 34.0% | 1.20 | -37.9% | 100% | 6.6 |
| Equal-weight watchlist | +43.8% | 35.1% | 1.21 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +13.9% | 17.4% | 0.84 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.01, 95% block-bootstrap CI [-0.48, +0.43].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 256 | 54 | +0.5% | 50% | 0.56 |
| HOLD | 131 | 43 | -2.6% | 40% | 0.02 |
| WATCH | 155 | 49 | +1.2% | 45% | 0.43 |
| AVOID | 47 | 24 | +0.9% | 54% | 0.62 |
| REDUCE | 170 | 49 | +0.8% | 45% | 0.66 |
| SELL | 82 | 35 | -0.4% | 46% | 0.81 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 181.20 on 2026-12-08)
  RSI 40 | -62.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                262.16  (price is below, -30.9%)
    50-day SMA                 259.88  (price is below, -30.3%)
    Chandelier stop            170.63  (price is above, +6.2%)
```

```
AMD  REDUCE  (score 8/15, close 418.96 on 2026-12-08)
  RSI 42 | -35.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 523.08  (price is below, -19.9%)
    Chandelier stop            477.03  (price is below, -12.2%)
    200-day SMA                442.62  (price is below, -5.3%)
```

```
NVDA  EXIT  (score 11/15, close 129.86 on 2026-12-08)
  RSI 32 | -45.6% from 52-week high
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
    200-day SMA                200.62  (price is below, -35.3%)
    50-day SMA                 190.57  (price is below, -31.9%)
    Chandelier stop            161.44  (price is below, -19.6%)
```

```
MRVL  REDUCE  (score 6/15, close 146.79 on 2026-12-08)
  RSI 43 | -53.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 198.23  (price is below, -26.0%)
    200-day SMA                192.18  (price is below, -23.6%)
    Chandelier stop            132.98  (price is above, +10.4%)
```

```
GOOG  REDUCE  (score 7/15, close 280.06 on 2026-12-08)
  RSI 44 | -29.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                332.74  (price is below, -15.8%)
    50-day SMA                 305.90  (price is below, -8.4%)
    Chandelier stop            270.81  (price is above, +3.4%)
```

```
FSLR  EXIT  (score 9/15, close 145.04 on 2026-12-08)
  RSI 36 | -54.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                206.70  (price is below, -29.8%)
    Chandelier stop            182.92  (price is below, -20.7%)
    50-day SMA                 169.53  (price is below, -14.4%)
```

```
SKHY  WATCH  (score 3/10, close 127.75 on 2026-12-08)
  RSI 48 | -35.7% from high since listing
  Only 106 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 144.13  (price is below, -11.4%)
    Chandelier stop            115.46  (price is above, +10.6%)
```

```
ETN  REDUCE  (score 7/15, close 329.02 on 2026-12-08)
  RSI 43 | -28.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                392.62  (price is below, -16.2%)
    50-day SMA                 372.90  (price is below, -11.8%)
    Chandelier stop            320.56  (price is above, +2.6%)
```

```
TSLA  EXIT  (score 9/15, close 364.70 on 2026-12-08)
  RSI 42 | -25.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 382.34  (price is below, -4.6%)
    200-day SMA                380.76  (price is below, -4.2%)
    Chandelier stop            370.01  (price is below, -1.4%)
```

```
SPCX  WATCH  (score 3/10, close 135.13 on 2026-12-08)
  RSI 48 | -36.1% from high since listing
  Only 124 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 144.16  (price is below, -6.3%)
    Chandelier stop            124.37  (price is above, +8.6%)
```

```
AMZN  HOLD  (score 2/15, close 259.43 on 2026-12-08)
  RSI 52 | -8.7% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.18  (price is above, +1.3%)
    Chandelier stop            248.29  (price is above, +4.5%)
    200-day SMA                247.97  (price is above, +4.6%)
```

```
IBM  HOLD  (score 2/15, close 286.19 on 2026-12-08)
  RSI 74 | -11.8% from 52-week high
  Triggered:
    - [trend] 50-day average below the 200-day average (+2)
  Levels to watch:
    Chandelier stop            258.30  (price is above, +10.8%)
    200-day SMA                241.33  (price is above, +18.6%)
    50-day SMA                 241.02  (price is above, +18.7%)
```

```
GEV  REDUCE  (score 7/15, close 739.55 on 2026-12-08)
  RSI 43 | -37.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                948.58  (price is below, -22.0%)
    50-day SMA                 856.77  (price is below, -13.7%)
    Chandelier stop            719.52  (price is above, +2.8%)
```

```
CEG  EXIT  (score 10/15, close 240.12 on 2026-12-08)
  RSI 43 | -36.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                275.48  (price is below, -12.8%)
    50-day SMA                 262.79  (price is below, -8.6%)
    Chandelier stop            247.79  (price is below, -3.1%)
```

```
VST  REDUCE  (score 7/15, close 131.05 on 2026-12-08)
  RSI 50 | -26.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                148.94  (price is below, -12.0%)
    50-day SMA                 137.98  (price is below, -5.0%)
    Chandelier stop            118.32  (price is above, +10.8%)
```

```
DELL  REDUCE  (score 6/15, close 341.99 on 2026-12-08)
  RSI 46 | -41.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 422.40  (price is below, -19.0%)
    200-day SMA                359.34  (price is below, -4.8%)
    Chandelier stop            291.10  (price is above, +17.5%)
```

```
TSM  REDUCE  (score 8/15, close 337.64 on 2026-12-08)
  RSI 39 | -30.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 404.61  (price is below, -16.6%)
    200-day SMA                402.07  (price is below, -16.0%)
    Chandelier stop            358.82  (price is below, -5.9%)
```

```
BE  REDUCE  (score 7/15, close 188.74 on 2026-12-08)
  RSI 47 | -45.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                226.20  (price is below, -16.6%)
    50-day SMA                 216.76  (price is below, -12.9%)
    Chandelier stop            170.87  (price is above, +10.5%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1083 | +0.40% | +0.71% | -0.31% | 0.050 | 0.399 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1071 | +2.49% | +3.08% | -0.59% | 0.060 | 0.399 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1011 | +8.55% | +9.96% | -1.41% | 0.036 | 0.399 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 530 | +0.64% | +0.65% | -0.00% | 0.499 | 1.000 | 36% | 36% | weak (not significant) |
| below_sma200 | 21d | 520 | +1.92% | +2.82% | -0.90% | 0.056 | 0.399 | 36% | 36% | weak (not significant) |
| below_sma200 | 63d | 482 | +9.53% | +8.82% | +0.70% | 0.743 | 1.000 | 36% | 36% | no edge |
| death_cross | 5d | 158 | +0.76% | +0.69% | +0.07% | 0.550 | 1.000 | 34% | 36% | no edge |
| death_cross | 21d | 150 | +3.83% | +2.97% | +0.87% | 0.784 | 1.000 | 34% | 36% | no edge |
| death_cross | 63d | 139 | +15.06% | +9.49% | +5.57% | 0.991 | 1.000 | 34% | 36% | no edge |
| rsi_divergence | 5d | 505 | +0.43% | +0.80% | -0.36% | 0.089 | 0.489 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 501 | +3.13% | +3.44% | -0.32% | 0.299 | 0.969 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 489 | +10.83% | +11.39% | -0.56% | 0.332 | 0.969 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 648 | +1.83% | +0.78% | +1.06% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 643 | +3.68% | +3.38% | +0.30% | 0.728 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 624 | +10.35% | +11.29% | -0.94% | 0.193 | 0.891 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1642 | +0.93% | +0.74% | +0.20% | 0.899 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1609 | +3.53% | +3.23% | +0.31% | 0.835 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1541 | +11.10% | +10.53% | +0.57% | 0.809 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1065 | +0.81% | +0.74% | +0.07% | 0.642 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1055 | +2.48% | +3.24% | -0.76% | 0.031 | 0.399 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1007 | +10.03% | +10.60% | -0.57% | 0.243 | 0.891 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 778 | +1.24% | +0.71% | +0.52% | 0.993 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 21d | 748 | +3.46% | +3.06% | +0.40% | 0.793 | 1.000 | 34% | 36% | no edge |
| high_volume_breakdown | 63d | 692 | +12.49% | +9.90% | +2.59% | 0.996 | 1.000 | 34% | 36% | no edge |
| drawdown_20 | 5d | 408 | +1.67% | +0.85% | +0.82% | 0.989 | 1.000 | 50% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.10% | +3.73% | -0.64% | 0.219 | 0.891 | 50% | 36% | weak (not significant) |
| drawdown_20 | 63d | 377 | +13.74% | +12.56% | +1.18% | 0.784 | 1.000 | 50% | 36% | no edge |
| volatility_spike | 5d | 359 | +0.99% | +0.78% | +0.21% | 0.747 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 344 | +3.05% | +3.37% | -0.31% | 0.352 | 0.969 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 327 | +10.75% | +11.19% | -0.44% | 0.402 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1364 | +0.93% | +0.73% | +0.20% | 0.871 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1337 | +3.60% | +3.21% | +0.39% | 0.859 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1278 | +11.72% | +10.55% | +1.17% | 0.933 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 106 trading days of history, needs 452); SPCX (only 124 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +26.1% | +12.8% | -63.2% | +99.1% | 0.62 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -72.3% | -48.8% | -74.0% | +90.3% | -0.29 | 2 | 76% | -0.90 | [-1.79, -0.21] | 0.02 |
| Close > 50-day SMA | +7.6% | +3.9% | -66.4% | +68.7% | 0.40 | 10 | 50% | -0.22 | [-1.22, +0.78] | 0.68 |
| MACD > signal | +16.3% | +8.2% | -70.4% | +68.4% | 0.45 | 23 | 51% | -0.17 | [-1.26, +0.94] | 0.76 |
| RSI 30/70 | -7.1% | -3.8% | -50.3% | +45.6% | 0.14 | 1 | 19% | -0.48 | [-2.02, +1.05] | 0.51 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.6% | 0.26 | 10 | 54% | -0.35 | [-1.44, +0.63] | 0.50 |
| Volume breakout | +91.8% | +40.4% | -55.7% | +62.0% | 0.85 | 4 | 40% | +0.24 | [-0.96, +1.37] | 0.68 |

### AMD (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +523.4% | +54.8% | -63.0% | +59.5% | 1.03 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +292.8% | +38.6% | -39.1% | +50.6% | 0.90 | 1 | 67% | -0.13 | [-0.63, +0.34] | 0.57 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.32 | [-0.89, +0.21] | 0.26 |
| MACD > signal | +218.2% | +31.9% | -42.4% | +42.7% | 0.86 | 40 | 51% | -0.17 | [-0.77, +0.36] | 0.57 |
| RSI 30/70 | +22.9% | +5.1% | -54.7% | +34.9% | 0.31 | 3 | 35% | -0.72 | [-1.68, +0.21] | 0.14 |
| Trailing stop 20% | +191.0% | +29.1% | -58.9% | +51.8% | 0.75 | 11 | 73% | -0.28 | [-0.76, +0.15] | 0.22 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.23 | [-0.90, +0.45] | 0.51 |

### NVDA (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +951.1% | +75.4% | -47.5% | +51.9% | 1.34 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.20 | [-0.65, +0.21] | 0.37 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.23 | [-0.91, +0.44] | 0.52 |
| MACD > signal | +109.8% | +19.4% | -53.5% | +34.8% | 0.68 | 40 | 51% | -0.66 | [-1.41, -0.02] | 0.07 |
| RSI 30/70 | +26.0% | +5.7% | -33.1% | +25.4% | 0.34 | 2 | 8% | -1.00 | [-1.93, +0.00] | 0.04 |
| Trailing stop 20% | +843.9% | +71.0% | -36.6% | +44.9% | 1.42 | 7 | 90% | +0.08 | [-0.35, +0.52] | 0.72 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.18 | [-1.09, +0.61] | 0.70 |

### MRVL (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +243.1% | +34.2% | -61.3% | +68.6% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +42.9% | +8.9% | -65.2% | +59.3% | 0.44 | 2 | 70% | -0.33 | [-0.78, +0.08] | 0.14 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.28 | [-0.89, +0.29] | 0.36 |
| MACD > signal | +112.1% | +19.7% | -62.5% | +50.5% | 0.60 | 43 | 51% | -0.17 | [-0.93, +0.53] | 0.65 |
| RSI 30/70 | +52.8% | +10.7% | -32.1% | +32.3% | 0.48 | 2 | 21% | -0.29 | [-1.15, +0.66] | 0.56 |
| Trailing stop 20% | +91.6% | +16.8% | -53.3% | +56.8% | 0.55 | 15 | 75% | -0.22 | [-0.72, +0.27] | 0.39 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.24 | [-1.07, +0.62] | 0.61 |

### GOOG (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +188.3% | +28.8% | -33.8% | +32.0% | 0.95 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.03 | [-0.45, +0.49] | 0.91 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.21 | [-0.91, +0.50] | 0.54 |
| MACD > signal | +31.6% | +6.8% | -25.4% | +22.2% | 0.41 | 43 | 51% | -0.55 | [-1.22, +0.13] | 0.11 |
| RSI 30/70 | +31.1% | +6.7% | -20.4% | +19.1% | 0.43 | 4 | 27% | -0.52 | [-1.28, +0.30] | 0.21 |
| Trailing stop 20% | +67.3% | +13.1% | -40.4% | +29.5% | 0.56 | 6 | 91% | -0.39 | [-0.82, -0.02] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.03 | [-0.73, +0.84] | 0.94 |

### FSLR (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +9.6% | +2.2% | -60.0% | +55.5% | 0.31 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +6.3% | +1.5% | -51.1% | +41.5% | 0.24 | 4 | 57% | -0.07 | [-0.70, +0.48] | 0.81 |
| Close > 50-day SMA | +25.6% | +5.6% | -46.8% | +40.1% | 0.33 | 29 | 48% | +0.02 | [-0.55, +0.61] | 0.94 |
| MACD > signal | -61.7% | -20.5% | -74.1% | +40.8% | -0.36 | 48 | 49% | -0.67 | [-1.38, -0.04] | 0.05 |
| RSI 30/70 | +24.1% | +5.3% | -42.8% | +31.1% | 0.31 | 2 | 28% | +0.00 | [-0.91, +0.74] | 1.00 |
| Trailing stop 20% | -4.8% | -1.2% | -57.9% | +45.2% | 0.20 | 12 | 67% | -0.12 | [-0.65, +0.37] | 0.64 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.31 | [-1.10, +0.50] | 0.48 |

### ETN (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +165.8% | +26.3% | -34.5% | +34.6% | 0.85 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.39 | [-0.81, -0.00] | 0.06 |
| Close > 50-day SMA | +38.2% | +8.0% | -37.5% | +24.4% | 0.44 | 43 | 65% | -0.41 | [-1.05, +0.23] | 0.21 |
| MACD > signal | +28.1% | +6.1% | -26.5% | +22.5% | 0.38 | 48 | 51% | -0.47 | [-1.24, +0.25] | 0.20 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.49 | [-1.44, +0.59] | 0.32 |
| Trailing stop 20% | +199.1% | +29.9% | -23.6% | +30.7% | 1.01 | 2 | 93% | +0.16 | [-0.09, +0.45] | 0.27 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.50 | [-1.31, +0.40] | 0.26 |

### TSLA (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +28.8% | +6.2% | -62.4% | +58.8% | 0.40 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -34.7% | -9.7% | -61.1% | +40.4% | -0.05 | 4 | 47% | -0.45 | [-1.34, +0.36] | 0.29 |
| Close > 50-day SMA | +39.1% | +8.2% | -41.1% | +38.9% | 0.40 | 42 | 52% | +0.00 | [-0.73, +0.77] | 1.00 |
| MACD > signal | +364.6% | +44.3% | -36.7% | +41.0% | 1.10 | 41 | 51% | +0.70 | [+0.04, +1.39] | 0.05 |
| RSI 30/70 | +41.6% | +8.7% | -52.7% | +41.3% | 0.41 | 4 | 44% | +0.01 | [-0.70, +0.68] | 0.97 |
| Trailing stop 20% | +17.4% | +3.9% | -47.9% | +45.8% | 0.31 | 11 | 71% | -0.08 | [-0.71, +0.55] | 0.79 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | +0.05 | [-0.89, +0.99] | 0.93 |

### AMZN (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +126.6% | +21.6% | -32.4% | +34.1% | 0.74 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +33.4% | +7.1% | -41.4% | +28.3% | 0.38 | 2 | 75% | -0.36 | [-0.97, +0.22] | 0.22 |
| Close > 50-day SMA | +20.3% | +4.5% | -45.5% | +23.3% | 0.31 | 36 | 63% | -0.44 | [-1.17, +0.24] | 0.22 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.69 | [-1.39, -0.02] | 0.05 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.10 | [-0.64, +0.84] | 0.80 |
| Trailing stop 20% | +88.3% | +16.3% | -27.6% | +30.5% | 0.65 | 3 | 88% | -0.09 | [-0.42, +0.24] | 0.56 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.62 | [-1.52, +0.21] | 0.17 |

### IBM (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +172.6% | +27.1% | -37.5% | +32.1% | 0.91 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +72.9% | +14.0% | -28.7% | +22.7% | 0.69 | 3 | 71% | -0.22 | [-0.94, +0.54] | 0.54 |
| Close > 50-day SMA | +68.7% | +13.3% | -43.2% | +25.9% | 0.62 | 28 | 61% | -0.29 | [-0.76, +0.30] | 0.25 |
| MACD > signal | +146.3% | +24.0% | -43.1% | +24.6% | 1.01 | 30 | 51% | +0.09 | [-0.51, +0.88] | 0.78 |
| RSI 30/70 | +175.4% | +27.4% | -16.5% | +17.4% | 1.48 | 8 | 35% | +0.57 | [-0.48, +1.51] | 0.28 |
| Trailing stop 20% | +106.9% | +19.0% | -45.9% | +30.9% | 0.72 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.10 |
| Volume breakout | +63.6% | +12.5% | -30.9% | +17.5% | 0.76 | 11 | 41% | -0.15 | [-1.02, +0.74] | 0.73 |

### GEV (2025-01-13 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +94.2% | +41.8% | -40.4% | +56.7% | 0.90 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +56.0% | -38.3% | +53.8% | 1.10 | 1 | 94% | +0.20 | [-0.02, +0.54] | 0.13 |
| Close > 50-day SMA | +79.1% | +35.9% | -32.7% | +43.0% | 0.93 | 15 | 61% | +0.03 | [-0.58, +0.61] | 0.94 |
| MACD > signal | +47.9% | +22.9% | -34.8% | +41.9% | 0.70 | 17 | 47% | -0.20 | [-0.97, +0.67] | 0.63 |
| RSI 30/70 | +15.1% | +7.7% | -40.4% | +36.8% | 0.39 | 1 | 34% | -0.52 | [-1.63, +0.60] | 0.36 |
| Trailing stop 20% | +44.2% | +21.2% | -45.9% | +49.1% | 0.64 | 5 | 84% | -0.26 | [-0.87, +0.26] | 0.33 |
| Volume breakout | +24.5% | +12.2% | -24.6% | +32.9% | 0.52 | 3 | 34% | -0.38 | [-1.67, +0.84] | 0.54 |

### CEG (2022-11-02 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +162.5% | +26.7% | -50.7% | +49.5% | 0.72 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +18.1% | -50.7% | +43.1% | 0.60 | 3 | 71% | -0.13 | [-0.59, +0.27] | 0.57 |
| Close > 50-day SMA | +128.2% | +22.4% | -43.6% | +37.0% | 0.73 | 49 | 56% | +0.00 | [-0.54, +0.55] | 0.98 |
| MACD > signal | +14.3% | +3.3% | -48.1% | +37.0% | 0.27 | 42 | 49% | -0.45 | [-1.06, +0.18] | 0.15 |
| RSI 30/70 | +77.9% | +15.2% | -28.7% | +32.8% | 0.59 | 3 | 38% | -0.13 | [-0.89, +0.61] | 0.74 |
| Trailing stop 20% | +70.6% | +14.0% | -56.7% | +44.0% | 0.51 | 9 | 84% | -0.21 | [-0.63, +0.19] | 0.34 |
| Volume breakout | +86.0% | +16.4% | -30.0% | +30.4% | 0.65 | 9 | 38% | -0.07 | [-0.79, +0.62] | 0.83 |

### VST (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +529.0% | +55.2% | -48.8% | +52.3% | 1.11 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +485.7% | +52.5% | -48.8% | +43.8% | 1.19 | 3 | 67% | +0.08 | [-0.25, +0.53] | 0.66 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.64 | [-1.25, +0.03] | 0.05 |
| MACD > signal | +69.6% | +13.4% | -49.0% | +37.2% | 0.53 | 47 | 51% | -0.57 | [-1.22, +0.13] | 0.09 |
| RSI 30/70 | +195.1% | +29.5% | -27.3% | +27.5% | 1.07 | 3 | 22% | -0.03 | [-0.85, +0.81] | 0.94 |
| Trailing stop 20% | +253.5% | +35.2% | -56.3% | +44.4% | 0.91 | 9 | 86% | -0.20 | [-0.64, +0.25] | 0.40 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.07 | [-0.71, +0.98] | 0.85 |

### DELL (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +969.4% | +76.1% | -59.6% | +59.9% | 1.24 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +418.3% | +48.1% | -52.7% | +53.1% | 1.00 | 3 | 70% | -0.24 | [-0.71, +0.19] | 0.29 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.29 | [-0.22, +0.80] | 0.27 |
| MACD > signal | +160.3% | +25.7% | -57.7% | +43.6% | 0.73 | 45 | 53% | -0.50 | [-1.19, +0.18] | 0.14 |
| RSI 30/70 | +177.0% | +27.6% | -25.6% | +30.5% | 0.95 | 4 | 28% | -0.29 | [-1.20, +0.58] | 0.52 |
| Trailing stop 20% | +1070.0% | +80.0% | -55.9% | +51.4% | 1.39 | 7 | 80% | +0.15 | [-0.25, +0.63] | 0.50 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.17 | [-0.91, +0.45] | 0.62 |

### TSM (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +390.8% | +46.2% | -36.8% | +40.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +131.8% | +22.2% | -36.8% | +37.5% | 0.72 | 2 | 83% | -0.42 | [-0.92, +0.02] | 0.08 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.17 | [-0.79, +0.42] | 0.56 |
| MACD > signal | +98.6% | +17.8% | -32.1% | +28.8% | 0.71 | 45 | 49% | -0.43 | [-1.04, +0.17] | 0.16 |
| RSI 30/70 | +23.6% | +5.2% | -23.0% | +19.8% | 0.35 | 3 | 14% | -0.79 | [-1.70, +0.08] | 0.08 |
| Trailing stop 20% | +309.6% | +40.0% | -30.6% | +37.2% | 1.09 | 5 | 91% | -0.05 | [-0.40, +0.30] | 0.79 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.49 | [-1.37, +0.32] | 0.22 |

### BE (2022-09-26 to 2026-12-08)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +789.8% | +68.6% | -66.5% | +91.7% | 1.01 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +396.1% | +46.6% | -67.6% | +76.7% | 0.88 | 5 | 62% | -0.13 | [-0.76, +0.45] | 0.66 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.15 | [-0.67, +0.44] | 0.59 |
| MACD > signal | +134.3% | +22.6% | -60.0% | +66.1% | 0.62 | 42 | 51% | -0.39 | [-1.18, +0.18] | 0.26 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.32 | [-1.18, +0.53] | 0.46 |
| Trailing stop 20% | +109.4% | +19.3% | -66.5% | +74.1% | 0.59 | 19 | 60% | -0.42 | [-0.93, +0.08] | 0.11 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.27 | [-1.01, +0.47] | 0.48 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 106 trading days of history, needs 452); SPCX (only 124 trading days of history, needs 452).

### ALAB

Walk-forward test on 231 unseen days (2026-01-07 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.526 | 0.464 | 0.25 | 0.622 | 0.622 |
| Logistic regression | 0.494 | 0.515 | 0.766 | 0.501 | 0.257 | 0.223 | 0.622 |
| Gradient boosting | 0.485 | 0.515 | 0.838 | 0.472 | 0.279 | 0.512 | 0.622 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 671.9 | 0.0 |  |  |
| Ridge regression | 685.9 | -0.0421 | 0.472 | 0.901 |
| Gradient boosting | 703.0 | -0.0948 | 0.455 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.5%
  P(up) | Gradient boosting        67.8%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +1.03%
  80% range low                    -9.85%
  80% range high                   +13.22%
  daily volatility                 +8.89%
```

Best out-of-sample AUC **0.501**; smallest p-value against a naive baseline 0.766, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.524 | 0.525 | 0.551 | 0.484 | 0.25 | 1.067 | 0.97 |
| Logistic regression | 0.485 | 0.525 | 0.973 | 0.486 | 0.256 | 0.438 | 0.97 |
| Gradient boosting | 0.489 | 0.525 | 0.96 | 0.508 | 0.264 | 0.252 | 0.97 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 419.1 | 0.0 |  |  |
| Ridge regression | 422.4 | -0.0157 | 0.489 | 0.784 |
| Gradient boosting | 429.0 | -0.0478 | 0.495 | 0.988 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.6%
  P(up) | Gradient boosting        47.9%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.11%
  80% range low                    -8.62%
  80% range high                   +9.69%
  daily volatility                 +7.13%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.784, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.522 | 0.251 | 0.31 | 0.311 |
| Logistic regression | 0.489 | 0.513 | 0.875 | 0.505 | 0.258 | 0.178 | 0.311 |
| Gradient boosting | 0.485 | 0.513 | 0.907 | 0.48 | 0.271 | 0.107 | 0.311 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 312.0 | 0.0 |  |  |
| Ridge regression | 313.8 | -0.0116 | 0.502 | 0.628 |
| Gradient boosting | 320.4 | -0.0544 | 0.524 | 0.854 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.8%
  P(up) | Gradient boosting        35.9%
  P(up) | historical base rate     53.4%
  expected return (ridge)          +0.24%
  80% range low                    -9.26%
  80% range high                   +10.74%
  daily volatility                 +7.77%
```

Best out-of-sample AUC **0.505**; smallest p-value against a naive baseline 0.628, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.468 | 0.249 | 0.817 | 0.817 |
| Logistic regression | 0.531 | 0.538 | 0.65 | 0.551 | 0.253 | 0.897 | 0.817 |
| Gradient boosting | 0.529 | 0.538 | 0.681 | 0.544 | 0.261 | 0.681 | 0.817 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 493.1 | 0.0 |  |  |
| Ridge regression | 497.4 | -0.0176 | 0.542 | 0.838 |
| Gradient boosting | 502.0 | -0.0363 | 0.529 | 0.94 |

Forecast for the next session:

```
  P(up) | Logistic regression      43.6%
  P(up) | Gradient boosting        36.9%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.52%
  80% range low                    -8.10%
  80% range high                   +9.94%
  daily volatility                 +7.00%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.650, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.495 | 0.251 | 0.913 | 0.914 |
| Logistic regression | 0.551 | 0.513 | 0.04 | 0.535 | 0.253 | 0.341 | 0.914 |
| Gradient boosting | 0.513 | 0.513 | 0.517 | 0.527 | 0.263 | 0.425 | 0.914 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 205.6 | 0.0 |  |  |
| Ridge regression | 208.1 | -0.0242 | 0.516 | 0.964 |
| Gradient boosting | 211.0 | -0.0531 | 0.52 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.5%
  P(up) | Gradient boosting        37.8%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -0.05%
  80% range low                    -3.43%
  80% range high                   +3.44%
  daily volatility                 +2.68%
```

Best out-of-sample AUC **0.535**; smallest p-value against a naive baseline 0.040, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.462 | 0.25 |  | -0.163 |
| Logistic regression | 0.536 | 0.52 | 0.234 | 0.541 | 0.25 | 0.103 | -0.163 |
| Gradient boosting | 0.5 | 0.52 | 0.837 | 0.527 | 0.259 | -0.241 | -0.163 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 362.9 | 0.0 |  |  |
| Ridge regression | 363.2 | -0.0013 | 0.502 | 0.538 |
| Gradient boosting | 372.5 | -0.0532 | 0.524 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.3%
  P(up) | Gradient boosting        70.4%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.97%
  80% range low                    -5.53%
  80% range high                   +3.82%
  daily volatility                 +3.68%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.522 | 0.517 | 0.47 | 0.251 | 0.234 | 0.235 |
| Logistic regression | 0.524 | 0.522 | 0.483 | 0.527 | 0.255 | 0.502 | 0.235 |
| Gradient boosting | 0.54 | 0.522 | 0.209 | 0.533 | 0.259 | 0.499 | 0.235 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 253.7 | 0.0 |  |  |
| Ridge regression | 255.5 | -0.0147 | 0.533 | 0.773 |
| Gradient boosting | 259.2 | -0.044 | 0.518 | 0.95 |

Forecast for the next session:

```
  P(up) | Logistic regression      61.5%
  P(up) | Gradient boosting        47.2%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +0.44%
  80% range low                    -4.12%
  80% range high                   +5.22%
  daily volatility                 +3.63%
```

Best out-of-sample AUC **0.533**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.498 | 0.502 | 0.584 | 0.458 | 0.25 | 0.553 | 0.553 |
| Logistic regression | 0.504 | 0.502 | 0.483 | 0.502 | 0.254 | 0.63 | 0.553 |
| Gradient boosting | 0.525 | 0.502 | 0.143 | 0.541 | 0.259 | 0.605 | 0.553 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.7 | 0.0 |  |  |
| Ridge regression | 378.8 | -0.0274 | 0.5 | 0.962 |
| Gradient boosting | 381.2 | -0.0406 | 0.511 | 0.94 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.8%
  P(up) | Gradient boosting        40.4%
  P(up) | historical base rate     50.8%
  expected return (ridge)          +0.80%
  80% range low                    -4.92%
  80% range high                   +6.87%
  daily volatility                 +4.56%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.472 | 0.25 | 0.599 | 0.599 |
| Logistic regression | 0.544 | 0.515 | 0.093 | 0.554 | 0.249 | 0.863 | 0.599 |
| Gradient boosting | 0.509 | 0.515 | 0.618 | 0.516 | 0.265 | 0.195 | 0.599 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.5 | 0.0 |  |  |
| Ridge regression | 216.7 | -0.0207 | 0.558 | 0.902 |
| Gradient boosting | 225.3 | -0.1028 | 0.516 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.5%
  P(up) | Gradient boosting        67.6%
  P(up) | historical base rate     51.4%
  expected return (ridge)          +0.18%
  80% range low                    -2.96%
  80% range high                   +3.42%
  daily volatility                 +2.49%
```

Best out-of-sample AUC **0.554**; smallest p-value against a naive baseline 0.093, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.544 | 0.544 | 0.518 | 0.489 | 0.248 | 0.571 | 0.572 |
| Logistic regression | 0.549 | 0.544 | 0.416 | 0.488 | 0.253 | 0.957 | 0.572 |
| Gradient boosting | 0.518 | 0.544 | 0.893 | 0.508 | 0.263 | 0.791 | 0.572 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.2 | 0.0 |  |  |
| Ridge regression | 262.9 | -0.0286 | 0.536 | 0.971 |
| Gradient boosting | 263.9 | -0.0364 | 0.52 | 0.985 |

Forecast for the next session:

```
  P(up) | Logistic regression      43.6%
  P(up) | Gradient boosting        21.4%
  P(up) | historical base rate     55.3%
  expected return (ridge)          +0.09%
  80% range low                    -3.66%
  80% range high                   +3.99%
  daily volatility                 +2.98%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 226 unseen days (2026-01-14 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.531 | 0.531 | 0.527 | 0.47 | 0.25 | 0.557 | 0.558 |
| Logistic regression | 0.5 | 0.531 | 0.841 | 0.507 | 0.258 | 0.206 | 0.558 |
| Gradient boosting | 0.54 | 0.531 | 0.421 | 0.531 | 0.269 | 1.053 | 0.558 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 347.4 | 0.0 |  |  |
| Ridge regression | 354.2 | -0.0395 | 0.54 | 0.817 |
| Gradient boosting | 361.7 | -0.0842 | 0.527 | 0.931 |

Forecast for the next session:

```
  P(up) | Logistic regression      63.8%
  P(up) | Gradient boosting        49.1%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +1.67%
  80% range low                    -4.08%
  80% range high                   +7.75%
  daily volatility                 +4.54%
```

Best out-of-sample AUC **0.531**; smallest p-value against a naive baseline 0.421, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 523 unseen days (2024-11-05 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.501 | 0.501 | 0.517 | 0.497 | 0.251 | 0.313 | 0.313 |
| Logistic regression | 0.47 | 0.501 | 0.926 | 0.495 | 0.26 | -0.084 | 0.313 |
| Gradient boosting | 0.478 | 0.501 | 0.863 | 0.471 | 0.274 | -0.113 | 0.313 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.1 | 0.0 |  |  |
| Ridge regression | 359.9 | -0.0451 | 0.47 | 0.985 |
| Gradient boosting | 361.7 | -0.0553 | 0.511 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.8%
  P(up) | Gradient boosting        59.7%
  P(up) | historical base rate     51.9%
  expected return (ridge)          +0.37%
  80% range low                    -4.76%
  80% range high                   +5.78%
  daily volatility                 +4.09%
```

Best out-of-sample AUC **0.495**; smallest p-value against a naive baseline 0.863, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.487 | 0.251 | 0.399 | 0.399 |
| Logistic regression | 0.493 | 0.507 | 0.766 | 0.496 | 0.259 | 0.768 | 0.399 |
| Gradient boosting | 0.522 | 0.507 | 0.261 | 0.544 | 0.262 | 0.924 | 0.399 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 387.0 | 0.0 |  |  |
| Ridge regression | 391.2 | -0.0217 | 0.489 | 0.829 |
| Gradient boosting | 396.6 | -0.0501 | 0.489 | 0.98 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.2%
  P(up) | Gradient boosting        56.5%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.24%
  80% range low                    -4.01%
  80% range high                   +4.67%
  daily volatility                 +3.38%
```

Best out-of-sample AUC **0.544**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.471 | 0.25 | 1.052 | 1.053 |
| Logistic regression | 0.5 | 0.518 | 0.815 | 0.512 | 0.255 | -0.057 | 1.053 |
| Gradient boosting | 0.518 | 0.518 | 0.517 | 0.519 | 0.265 | 0.352 | 1.053 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 426.2 | 0.0 |  |  |
| Ridge regression | 433.3 | -0.0333 | 0.502 | 0.981 |
| Gradient boosting | 442.5 | -0.0777 | 0.524 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.7%
  P(up) | Gradient boosting        47.6%
  P(up) | historical base rate     52.0%
  expected return (ridge)          -0.29%
  80% range low                    -9.46%
  80% range high                   +9.81%
  daily volatility                 +7.53%
```

Best out-of-sample AUC **0.519**; smallest p-value against a naive baseline 0.517, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.527 | 0.527 | 0.517 | 0.46 | 0.25 | 0.916 | 0.917 |
| Logistic regression | 0.529 | 0.527 | 0.483 | 0.532 | 0.251 | 0.801 | 0.917 |
| Gradient boosting | 0.52 | 0.527 | 0.65 | 0.513 | 0.263 | 1.072 | 0.917 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.7 | 0.0 |  |  |
| Ridge regression | 273.5 | 0.0083 | 0.52 | 0.363 |
| Gradient boosting | 282.4 | -0.0573 | 0.489 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.9%
  P(up) | Gradient boosting        54.9%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.91%
  80% range low                    -5.25%
  80% range high                   +7.47%
  daily volatility                 +4.91%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.363, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-09-27 to 2026-12-07).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.491 | 0.509 | 0.815 | 0.467 | 0.251 |  | 1.721 |
| Logistic regression | 0.484 | 0.509 | 0.892 | 0.464 | 0.267 | 0.968 | 1.721 |
| Gradient boosting | 0.485 | 0.509 | 0.875 | 0.48 | 0.27 | 0.854 | 1.721 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 670.4 | 0.0 |  |  |
| Ridge regression | 688.7 | -0.0553 | 0.456 | 0.998 |
| Gradient boosting | 682.8 | -0.0373 | 0.504 | 0.976 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.8%
  P(up) | Gradient boosting        48.2%
  P(up) | historical base rate     49.3%
  expected return (ridge)          +1.08%
  80% range low                    -10.32%
  80% range high                   +13.93%
  daily volatility                 +9.34%
```

Best out-of-sample AUC **0.480**; smallest p-value against a naive baseline 0.875, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LLY | 1 | +0.95 | True | 1424.10 | +34.7% | +24.7% | +29.4% | -1.3% | 28.0 | 1403.48 | 1446.39 | 1323.01 | -5.7% | 7 | 9824.0 | 563.0 |  |
| V | 2 | +0.93 | True | 437.47 | +28.4% | +35.1% | +22.1% | +0.0% | 25.5 | 422.82 | 438.34 | 406.22 | -3.9% | 23 | 9725.0 | 382.0 |  |
| KO | 3 | +0.92 | True | 97.05 | +39.3% | +21.5% | +17.7% | -1.9% | 27.5 | 96.5 | 99.13 | 93.18 | -3.4% | 103 | 9940.0 | 342.0 |  |
| XOM | 4 | +0.85 | True | 162.74 | +45.2% | +10.7% | +25.8% | -12.5% | 13.0 | 162.48 | 169.86 | 155.65 | -4.2% | 61 | 9911.0 | 417.0 |  |
| JNJ | 5 | +0.72 | True | 267.84 | +39.0% | +14.1% | +24.7% | -5.8% | 23.2 | 266.49 | 284.9 | 254.14 | -4.6% | 37 | 9860.0 | 457.0 |  |
| AAPL | 6 | +0.70 | True | 354.05 | +23.1% | +22.1% | +21.3% | -1.3% | 33.5 | 351.67 | 359.26 | 336.86 | -4.2% | 28 | 9847.0 | 415.0 |  |
| PG | 7 | +0.60 | True | 177.08 | +18.6% | +20.8% | +20.1% | +0.0% | 23.8 | 171.94 | 177.43 | 166.43 | -3.2% | 58 | 9972.0 | 319.0 |  |
| MSFT | 8 | +0.58 | True | 476.88 | +10.5% | +18.7% | +29.8% | -14.0% | 19.7 | 461.34 | 533.2 | 430.26 | -6.7% | 21 | 9688.0 | 653.0 |  |
| LIN | 9 | +0.48 | True | 517.40 | +30.2% | +1.0% | +16.7% | -4.7% | 26.4 | 506.33 | 532.04 | 487.74 | -3.7% | 19 | 9620.0 | 353.0 |  |
| COST | 10 | +0.40 | True | 1085.86 | +18.5% | +15.6% | +18.8% | -1.7% | 43.3 | 1078.66 | 1107.25 | 1041.71 | -3.4% | 9 | 9708.0 | 332.0 |  |
| AMZN | 11 | +0.22 | True | 259.43 | +13.0% | +6.2% | +35.1% | -8.7% | 23.7 | 258.83 | 271.41 | 240.8 | -7.0% | 38 | 9836.0 | 685.0 |  |
| AMT | 12 | +0.20 | True | 186.76 | +9.8% | -0.1% | +31.0% | -4.2% | 26.8 | 185.63 | 192.02 | 176.58 | -4.9% | 53 | 9838.0 | 479.0 |  |
| GE | 13 | +0.07 | True | 334.71 | +14.5% | +1.6% | +32.0% | -12.1% | 36.0 | 329.11 | 343.44 | 310.31 | -5.7% | 30 | 9873.0 | 564.0 |  |
| IBM | 14 | -0.27 | True | 286.19 | -18.8% | +4.6% | +36.9% | -11.8% | 21.6 | 246.96 | 286.76 | 227.88 | -7.7% | 40 | 9878.0 | 763.0 |  |
| DELL | 15 | +0.61 | False | 341.99 | +139.0% | -10.1% | +98.4% | -41.8% | 9.9 | 333.05 | 376.93 | 268.79 | -19.3% | 15 | 4996.0 | 964.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 106 trading days of history, needs 252); SPCX (only 124 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.3 | 6.7 | 4.6 | 0.0 |
| AMD | 4.5 | 2.5 | 1.4 | 0.0 | 9.1 | 7.1 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.5 | 2.3 | 1.1 | 5.4 | 6.3 | 4.7 | 1.3 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.1 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.4 | 4.4 | 4.2 | 2.0 | 4.2 | 4.8 | 4.8 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.4 | 3.9 | 4.7 | 4.7 | 0.5 |
| ETN | 4.5 | 4.1 | 2.5 | 2.8 | 5.3 | 7.1 | 4.7 | 3.2 |
| TSLA | 4.5 | 3.8 | 2.4 | 0.0 | 4.7 | 6.1 | 4.7 | 0.0 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.0 | 2.1 | 4.3 | 4.8 | 5.6 |
| IBM | 4.5 | 3.7 | 5.2 | 2.4 | 1.0 | 1.5 | 4.8 | 2.8 |
| GEV | 4.5 | 3.3 | 2.2 | 0.9 | 5.9 | 6.4 | 4.7 | 1.0 |
| CEG | 4.5 | 3.7 | 2.6 | 0.9 | 4.3 | 5.4 | 4.7 | 1.0 |
| VST | 4.5 | 3.5 | 2.4 | 0.6 | 5.1 | 5.9 | 4.7 | 0.7 |
| DELL | 4.5 | 2.2 | 1.6 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 4.0 | 2.1 | 0.0 | 5.8 | 7.6 | 4.7 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.8 | 6.7 | 4.6 | 0.0 |
| JPM | 4.5 | 7.5 | 6.7 | 8.2 | 1.2 | 3.6 | 4.9 | 9.2 |
| XOM | 4.5 | 6.5 | 0.0 | 18.2 | -0.7 | -1.3 | -0.0 | 20.6 |
| UNH | 4.5 | 5.0 | 7.1 | 3.4 | 0.3 | 1.2 | 4.8 | 3.8 |
| COST | 4.5 | 8.3 | 22.4 | 17.9 | -0.8 | -1.4 | 5.2 | 20.2 |
| TLT | 4.5 | 12.8 | 19.4 | 30.0 | 0.1 | 1.3 | 5.4 | 20.9 |
| GLD | 4.5 | 6.0 | 5.1 | 4.0 | 1.8 | 4.1 | 4.8 | 4.5 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.3% | 1.73 | 12.64 | 12.8% | BE |
| Inverse volatility | 19.8% | 2.08 | 16.50 | 7.6% | TSM |
| Risk parity | 14.4% | 2.43 | 20.96 | 5.4% | TLT |
| Minimum variance | 9.0% | 2.90 | 6.82 | 20.9% | TLT |

Concentration warnings:

- AMD and TSM have correlation 0.72: they tend to fall together
- NVDA and TSM have correlation 0.71: they tend to fall together
- ETN and GEV have correlation 0.75: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-08):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +52.8% | +30.0% | 1.57 | -24.5% |
| Inverse volatility | +36.9% | +21.4% | 1.58 | -16.3% |
| Risk parity | +29.3% | +16.4% | 1.65 | -11.4% |
| Minimum variance | +12.6% | +10.1% | 1.22 | -6.8% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,101 stock-days (18 watchlist stocks, 2021-12-10 to 2026-12-08), each 1% of opening gap went with a -0.03% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.02%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 836 | -5.3% | +0.31% | 50% |
| down 1-3% | 2939 | -1.7% | +0.06% | 52% |
| within 1% | 10958 | +0.0% | +0.02% | 51% |
| up 1-3% | 3402 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 966 | +5.6% | -0.17% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-08 to 2026-12-07 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +32.7% a year (worst drawdown -41.1%) against +39.9% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.14 (95% block-bootstrap CI [-0.34, +0.01]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +39.9% | 35.1% | 1.13 | -42.1% |
| Board on the pre-market price | +32.7% | 34.7% | 0.99 | -41.1% |
| Equal-weight watchlist | +44.1% | 35.8% | 1.20 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
