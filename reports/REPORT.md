# stocklab report
Generated 2026-12-31 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-30 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 271.84 | -0.8% | +5.1% | 1/18 | 1/15 | 261.92 | 274.76 | 248.93 | buy rank 1/18; +8% vs 200-day average; distribution days |
| IBM | BUY | 285.59 | +0.4% | +16.5% | 3/18 | 1/15 | 275.99 | 286.76 | 260.36 | buy rank 3/18; +17% vs 200-day average; distribution days |
| TSLA | BUY | 387.54 | +0.9% | -6.3% | 6/18 | 0/15 | 384.42 | 425.61 | 354.50 | buy rank 6/18; +2% vs 200-day average; no sell warnings |
| AMD | WATCH | 473.05 | -0.8% | +10.6% | 2/18 | 3/15 | 459.74 | 513.87 | 399.79 | +2% vs 200-day average; below 50-day, distribution days, 20%+ off high |
| SPCX | WATCH* | 151.00 | -2.3% | +9.5% | 5/18 | 2/10 | 145.89 | 155.46 | 132.32 | +6% vs 50-day average; distribution days, 20%+ off high (provisional: 139 days of history) |
| BE | AVOID | 210.36 | +0.9% | +9.3% | 9/18 | 5/15 |  |  |  | -8% vs 200-day average; below 200-day, death cross, 20%+ off high |
| DELL | REDUCE | 359.36 | +0.6% | +9.4% | 4/18 | 7/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| CEG | REDUCE | 270.99 | -2.8% | +13.1% | 7/18 | 6/15 |  |  |  | -0% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| TSM | REDUCE | 341.38 | -0.4% | -6.3% | 8/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 142.48 | -2.9% | +12.5% | 10/18 | 6/15 |  |  |  | -3% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 331.14 | -0.6% | +0.2% | 11/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 278.39 | -1.2% | -4.5% | 12/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 807.05 | -0.3% | +4.0% | 13/18 | 6/15 |  |  |  | -14% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 157.96 | -1.0% | +9.0% | 14/18 | 7/15 |  |  |  | -20% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | REDUCE | 136.67 | -2.5% | -10.3% | 15/18 | 7/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike |
| FSLR | REDUCE | 146.54 | -2.0% | -1.0% | 17/18 | 7/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 195.03 | -1.4% | -11.0% | 18/18 | 7/15 |  |  |  | -27% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| SKHY | SELL* | 116.08 | -1.1% | -8.9% | 16/18 | 6/10 |  |  |  | -11% vs 50-day average; below 50-day, MACD bearish, distribution days, 20%+ off high, below chandelier stop (provisional: 121 days of history) |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-28 to 2026-12-30): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +43.0% | 34.8% | 1.20 | -37.9% | 100% | 6.6 |
| Equal-weight watchlist | +41.4% | 35.2% | 1.16 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +11.6% | 17.4% | 0.72 | -21.6% |  |  |

Sharpe difference vs equal weight: +0.04, 95% block-bootstrap CI [-0.40, +0.48].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 238 | 53 | +1.3% | 58% | 0.19 |
| HOLD | 115 | 40 | -2.0% | 42% | 0.14 |
| WATCH | 195 | 49 | +0.8% | 51% | 0.72 |
| AVOID | 43 | 23 | -3.7% | 30% | 0.02 |
| REDUCE | 173 | 48 | +0.1% | 40% | 0.98 |
| SELL | 81 | 35 | +0.2% | 51% | 0.92 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 195.03 on 2026-12-30)
  RSI 44 | -59.6% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                268.44  (price is below, -27.3%)
    50-day SMA                 219.92  (price is below, -11.3%)
    Chandelier stop            190.33  (price is above, +2.5%)
```

```
AMD  WATCH  (score 3/15, close 473.05 on 2026-12-30)
  RSI 50 | -27.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 481.55  (price is below, -1.8%)
    200-day SMA                462.31  (price is above, +2.3%)
    Chandelier stop            425.73  (price is above, +11.1%)
```

```
NVDA  REDUCE  (score 7/15, close 136.67 on 2026-12-30)
  RSI 44 | -42.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                196.93  (price is below, -30.6%)
    50-day SMA                 162.44  (price is below, -15.9%)
    Chandelier stop            136.38  (price is above, +0.2%)
```

```
MRVL  REDUCE  (score 7/15, close 157.96 on 2026-12-30)
  RSI 48 | -50.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                197.84  (price is below, -20.2%)
    50-day SMA                 167.24  (price is below, -5.6%)
    Chandelier stop            146.06  (price is above, +8.1%)
```

```
GOOG  REDUCE  (score 7/15, close 278.39 on 2026-12-30)
  RSI 47 | -30.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                330.58  (price is below, -15.8%)
    50-day SMA                 285.90  (price is below, -2.6%)
    Chandelier stop            273.43  (price is above, +1.8%)
```

```
FSLR  REDUCE  (score 7/15, close 146.54 on 2026-12-30)
  RSI 43 | -54.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                202.65  (price is below, -27.7%)
    50-day SMA                 160.40  (price is below, -8.6%)
    Chandelier stop            137.34  (price is above, +6.7%)
```

```
SKHY  EXIT  (score 6/10, close 116.08 on 2026-12-30)
  RSI 42 | -41.6% from high since listing
  Only 121 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 130.98  (price is below, -11.4%)
    Chandelier stop            118.56  (price is below, -2.1%)
```

```
ETN  REDUCE  (score 7/15, close 331.14 on 2026-12-30)
  RSI 47 | -27.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                390.39  (price is below, -15.2%)
    50-day SMA                 344.74  (price is below, -3.9%)
    Chandelier stop            329.18  (price is above, +0.6%)
```

```
TSLA  HOLD  (score 0/15, close 387.54 on 2026-12-30)
  RSI 52 | -14.7% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            385.62  (price is above, +0.5%)
    50-day SMA                 384.42  (price is above, +0.8%)
    200-day SMA                378.80  (price is above, +2.3%)
```

```
SPCX  WATCH  (score 2/10, close 151.00 on 2026-12-30)
  RSI 56 | -28.6% from high since listing
  Only 139 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 141.93  (price is above, +6.4%)
    Chandelier stop            139.54  (price is above, +8.2%)
```

```
AMZN  HOLD  (score 1/15, close 271.84 on 2026-12-30)
  RSI 60 | -4.3% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 258.75  (price is above, +5.1%)
    Chandelier stop            256.12  (price is above, +6.1%)
    200-day SMA                251.84  (price is above, +7.9%)
```

```
IBM  HOLD  (score 1/15, close 285.59 on 2026-12-30)
  RSI 66 | -12.0% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    Chandelier stop            266.90  (price is above, +7.0%)
    50-day SMA                 256.96  (price is above, +11.1%)
    200-day SMA                244.09  (price is above, +17.0%)
```

```
GEV  REDUCE  (score 6/15, close 807.05 on 2026-12-30)
  RSI 54 | -31.3% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.41  (price is below, -14.5%)
    50-day SMA                 796.78  (price is above, +1.3%)
    Chandelier stop            765.97  (price is above, +5.4%)
```

```
CEG  REDUCE  (score 6/15, close 270.99 on 2026-12-30)
  RSI 55 | -25.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                271.37  (price is below, -0.1%)
    50-day SMA                 258.05  (price is above, +5.0%)
    Chandelier stop            252.73  (price is above, +7.2%)
```

```
VST  REDUCE  (score 6/15, close 142.48 on 2026-12-30)
  RSI 56 | -20.5% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                146.80  (price is below, -2.9%)
    Chandelier stop            135.06  (price is above, +5.5%)
    50-day SMA                 134.02  (price is above, +6.3%)
```

```
DELL  REDUCE  (score 7/15, close 359.36 on 2026-12-30)
  RSI 53 | -38.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                374.25  (price is below, -4.0%)
    50-day SMA                 363.27  (price is below, -1.1%)
    Chandelier stop            319.40  (price is above, +12.5%)
```

```
TSM  REDUCE  (score 7/15, close 341.38 on 2026-12-30)
  RSI 45 | -29.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                399.88  (price is below, -14.6%)
    50-day SMA                 370.68  (price is below, -7.9%)
    Chandelier stop            339.18  (price is above, +0.6%)
```

```
BE  WATCH  (score 5/15, close 210.36 on 2026-12-30)
  RSI 54 | -39.2% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                229.34  (price is below, -8.3%)
    50-day SMA                 196.59  (price is above, +7.0%)
    Chandelier stop            188.71  (price is above, +11.5%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1096 | +0.50% | +0.73% | -0.23% | 0.112 | 0.881 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1077 | +2.88% | +2.97% | -0.09% | 0.414 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1024 | +8.64% | +9.69% | -1.05% | 0.098 | 0.881 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 539 | +0.92% | +0.67% | +0.25% | 0.838 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 21d | 529 | +2.97% | +2.71% | +0.27% | 0.687 | 1.000 | 34% | 36% | no edge |
| below_sma200 | 63d | 488 | +10.18% | +8.66% | +1.52% | 0.906 | 1.000 | 34% | 36% | no edge |
| death_cross | 5d | 164 | +1.86% | +0.70% | +1.16% | 0.984 | 1.000 | 29% | 36% | no edge |
| death_cross | 21d | 158 | +6.43% | +2.89% | +3.54% | 1.000 | 1.000 | 29% | 36% | no edge |
| death_cross | 63d | 143 | +16.79% | +9.12% | +7.67% | 0.999 | 1.000 | 29% | 36% | no edge |
| rsi_divergence | 5d | 504 | +0.45% | +0.80% | -0.36% | 0.101 | 0.881 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.11% | +3.29% | -0.18% | 0.383 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 490 | +10.71% | +10.99% | -0.28% | 0.412 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.78% | +1.04% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 648 | +3.63% | +3.23% | +0.40% | 0.783 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 627 | +10.15% | +10.88% | -0.73% | 0.248 | 1.000 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1631 | +1.02% | +0.76% | +0.27% | 0.961 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1607 | +3.68% | +3.11% | +0.58% | 0.959 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1528 | +10.89% | +10.23% | +0.66% | 0.846 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1050 | +0.83% | +0.76% | +0.07% | 0.646 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1042 | +2.22% | +3.12% | -0.90% | 0.014 | 0.462 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 999 | +9.40% | +10.33% | -0.93% | 0.133 | 0.881 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 763 | +1.34% | +0.73% | +0.61% | 0.996 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 757 | +3.57% | +2.98% | +0.59% | 0.890 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 680 | +12.20% | +9.62% | +2.58% | 0.989 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 411 | +2.14% | +0.88% | +1.26% | 1.000 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 21d | 405 | +4.31% | +3.68% | +0.63% | 0.805 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 63d | 382 | +14.27% | +12.30% | +1.97% | 0.883 | 1.000 | 48% | 36% | no edge |
| volatility_spike | 5d | 361 | +1.08% | +0.80% | +0.28% | 0.797 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 356 | +2.91% | +3.27% | -0.36% | 0.316 | 1.000 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +10.79% | -0.04% | 0.502 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1363 | +1.05% | +0.75% | +0.29% | 0.953 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1341 | +3.81% | +3.10% | +0.70% | 0.972 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1275 | +11.72% | +10.22% | +1.50% | 0.969 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 121 trading days of history, needs 452); SPCX (only 139 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +35.7% | +16.7% | -63.2% | +99.1% | 0.65 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.2% | -74.0% | +89.0% | -0.25 | 3 | 74% | -0.90 | [-1.78, -0.21] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.6% | -66.4% | +68.0% | 0.29 | 11 | 49% | -0.36 | [-1.49, +0.64] | 0.48 |
| MACD > signal | +25.1% | +12.0% | -70.4% | +69.4% | 0.51 | 23 | 52% | -0.15 | [-1.26, +0.97] | 0.79 |
| RSI 30/70 | -0.0% | -0.0% | -50.3% | +47.9% | 0.23 | 1 | 22% | -0.42 | [-1.86, +0.99] | 0.58 |
| Trailing stop 20% | -28.6% | -15.6% | -69.1% | +70.0% | 0.11 | 10 | 54% | -0.54 | [-1.66, +0.42] | 0.31 |
| Volume breakout | +91.8% | +39.0% | -55.7% | +61.1% | 0.84 | 4 | 38% | +0.19 | [-0.94, +1.24] | 0.75 |

### AMD (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +716.3% | +65.1% | -63.0% | +59.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +343.5% | +42.7% | -39.1% | +51.4% | 0.95 | 1 | 68% | -0.19 | [-0.68, +0.26] | 0.45 |
| Close > 50-day SMA | +134.2% | +22.5% | -53.5% | +44.1% | 0.68 | 39 | 54% | -0.46 | [-1.05, +0.04] | 0.10 |
| MACD > signal | +275.2% | +37.1% | -42.4% | +42.4% | 0.95 | 41 | 52% | -0.18 | [-0.78, +0.35] | 0.54 |
| RSI 30/70 | +5.7% | +1.3% | -54.7% | +31.3% | 0.20 | 2 | 28% | -0.94 | [-1.87, -0.00] | 0.05 |
| Trailing stop 20% | +211.1% | +31.1% | -58.9% | +51.2% | 0.78 | 11 | 73% | -0.35 | [-0.83, +0.10] | 0.13 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.33 | [-1.03, +0.30] | 0.33 |

### NVDA (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1047.4% | +79.1% | -50.1% | +52.0% | 1.38 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.24 | [-0.68, +0.17] | 0.29 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.27 | [-0.92, +0.39] | 0.41 |
| MACD > signal | +111.9% | +19.6% | -54.6% | +34.3% | 0.69 | 41 | 51% | -0.68 | [-1.43, +0.06] | 0.07 |
| RSI 30/70 | +1.1% | +0.3% | -36.3% | +23.8% | 0.12 | 1 | 6% | -1.25 | [-2.23, -0.35] | 0.01 |
| Trailing stop 20% | +879.1% | +72.5% | -36.6% | +44.3% | 1.45 | 7 | 88% | +0.07 | [-0.37, +0.53] | 0.77 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.22 | [-1.16, +0.56] | 0.64 |

### MRVL (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +324.1% | +41.2% | -61.3% | +68.5% | 0.84 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.40 | [-0.87, -0.01] | 0.06 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.35 | [-1.01, +0.24] | 0.23 |
| MACD > signal | +182.6% | +28.2% | -62.5% | +50.7% | 0.74 | 42 | 52% | -0.11 | [-0.84, +0.62] | 0.75 |
| RSI 30/70 | +64.5% | +12.6% | -32.1% | +33.4% | 0.52 | 2 | 22% | -0.32 | [-1.15, +0.60] | 0.47 |
| Trailing stop 20% | +144.1% | +23.8% | -53.3% | +57.3% | 0.65 | 14 | 76% | -0.19 | [-0.72, +0.26] | 0.45 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.31 | [-1.23, +0.44] | 0.47 |

### GOOG (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +177.3% | +27.6% | -35.0% | +31.9% | 0.92 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.06 | [-0.46, +0.56] | 0.83 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.18 | [-0.84, +0.46] | 0.63 |
| MACD > signal | +19.4% | +4.3% | -28.1% | +22.2% | 0.30 | 44 | 51% | -0.62 | [-1.30, +0.04] | 0.07 |
| RSI 30/70 | +47.4% | +9.7% | -19.5% | +17.7% | 0.61 | 4 | 25% | -0.31 | [-1.28, +0.67] | 0.51 |
| Trailing stop 20% | +61.8% | +12.2% | -40.4% | +29.2% | 0.54 | 6 | 89% | -0.38 | [-0.84, -0.01] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.06 | [-0.77, +0.87] | 0.88 |

### FSLR (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +20.7% | +4.6% | -60.0% | +55.3% | 0.35 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +15.9% | +3.6% | -51.1% | +41.1% | 0.29 | 4 | 56% | -0.07 | [-0.70, +0.47] | 0.81 |
| Close > 50-day SMA | +40.6% | +8.5% | -46.8% | +39.7% | 0.40 | 28 | 47% | +0.05 | [-0.56, +0.59] | 0.87 |
| MACD > signal | -61.3% | -20.3% | -74.1% | +41.0% | -0.35 | 48 | 51% | -0.70 | [-1.35, -0.06] | 0.04 |
| RSI 30/70 | +25.4% | +5.6% | -42.8% | +31.4% | 0.32 | 2 | 30% | -0.03 | [-0.95, +0.73] | 0.94 |
| Trailing stop 20% | +3.9% | +0.9% | -57.9% | +44.8% | 0.24 | 12 | 66% | -0.11 | [-0.64, +0.38] | 0.65 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.35 | [-1.21, +0.50] | 0.42 |

### ETN (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +149.8% | +24.4% | -34.5% | +34.6% | 0.81 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.35 | [-0.75, +0.04] | 0.08 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.31 | [-0.94, +0.31] | 0.34 |
| MACD > signal | +26.7% | +5.8% | -31.4% | +22.7% | 0.36 | 48 | 51% | -0.44 | [-1.18, +0.33] | 0.22 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.45 | [-1.43, +0.69] | 0.36 |
| Trailing stop 20% | +179.2% | +27.8% | -23.6% | +30.4% | 0.96 | 2 | 91% | +0.15 | [-0.09, +0.45] | 0.27 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.46 | [-1.33, +0.35] | 0.29 |

### TSLA (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +75.9% | +14.4% | -53.8% | +58.3% | 0.52 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -30.6% | -8.3% | -62.9% | +40.7% | -0.01 | 4 | 49% | -0.54 | [-1.39, +0.26] | 0.20 |
| Close > 50-day SMA | +37.5% | +7.9% | -41.1% | +38.9% | 0.39 | 43 | 53% | -0.13 | [-0.91, +0.63] | 0.74 |
| MACD > signal | +338.9% | +42.4% | -40.7% | +41.1% | 1.06 | 42 | 51% | +0.54 | [-0.13, +1.25] | 0.13 |
| RSI 30/70 | +88.9% | +16.4% | -48.5% | +40.6% | 0.58 | 4 | 44% | +0.05 | [-0.65, +0.78] | 0.89 |
| Trailing stop 20% | +37.1% | +7.8% | -47.9% | +46.2% | 0.39 | 11 | 73% | -0.13 | [-0.74, +0.52] | 0.66 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.08 | [-1.02, +0.87] | 0.86 |

### AMZN (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +133.5% | +22.5% | -32.2% | +33.7% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +39.8% | +8.3% | -41.4% | +28.4% | 0.42 | 2 | 77% | -0.35 | [-0.96, +0.26] | 0.25 |
| Close > 50-day SMA | +21.1% | +4.7% | -47.1% | +23.4% | 0.31 | 37 | 64% | -0.46 | [-1.18, +0.28] | 0.20 |
| MACD > signal | +0.9% | +0.2% | -27.4% | +23.0% | 0.12 | 51 | 51% | -0.64 | [-1.32, +0.08] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.07 | [-0.67, +0.80] | 0.87 |
| Trailing stop 20% | +88.1% | +16.3% | -29.6% | +30.1% | 0.65 | 3 | 88% | -0.12 | [-0.46, +0.21] | 0.48 |
| Volume breakout | +2.9% | +0.7% | -38.8% | +19.2% | 0.13 | 12 | 47% | -0.64 | [-1.52, +0.18] | 0.15 |

### IBM (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +169.3% | +26.7% | -37.5% | +32.0% | 0.90 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +75.9% | +14.4% | -28.7% | +22.8% | 0.71 | 2 | 72% | -0.20 | [-0.92, +0.46] | 0.55 |
| Close > 50-day SMA | +68.4% | +13.3% | -43.2% | +26.0% | 0.61 | 28 | 62% | -0.29 | [-0.74, +0.27] | 0.29 |
| MACD > signal | +152.5% | +24.8% | -43.1% | +24.6% | 1.03 | 29 | 52% | +0.12 | [-0.47, +0.85] | 0.73 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.44 | [-0.61, +1.37] | 0.38 |
| Trailing stop 20% | +104.5% | +18.6% | -45.9% | +30.8% | 0.71 | 3 | 92% | -0.19 | [-0.42, +0.02] | 0.09 |
| Volume breakout | +63.2% | +12.4% | -31.5% | +17.7% | 0.75 | 11 | 42% | -0.16 | [-1.11, +0.78] | 0.72 |

### GEV (2025-01-13 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +111.9% | +46.7% | -41.7% | +56.6% | 0.96 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +53.9% | -38.3% | +53.0% | 1.08 | 1 | 91% | +0.12 | [-0.20, +0.50] | 0.45 |
| Close > 50-day SMA | +75.7% | +33.3% | -34.6% | +42.4% | 0.89 | 16 | 60% | -0.07 | [-0.68, +0.59] | 0.83 |
| MACD > signal | +37.1% | +17.5% | -39.5% | +41.6% | 0.60 | 18 | 48% | -0.36 | [-1.23, +0.47] | 0.41 |
| RSI 30/70 | +25.7% | +12.4% | -41.7% | +37.4% | 0.50 | 1 | 36% | -0.46 | [-1.59, +0.65] | 0.41 |
| Trailing stop 20% | +41.5% | +19.4% | -47.5% | +48.5% | 0.61 | 5 | 83% | -0.35 | [-0.94, +0.20] | 0.22 |
| Volume breakout | +24.5% | +11.8% | -24.6% | +32.4% | 0.51 | 3 | 33% | -0.45 | [-1.73, +0.67] | 0.44 |

### CEG (2022-11-02 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +196.2% | +30.0% | -50.7% | +49.4% | 0.78 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.8% | -50.7% | +42.8% | 0.59 | 3 | 70% | -0.18 | [-0.65, +0.24] | 0.45 |
| Close > 50-day SMA | +125.8% | +21.8% | -44.2% | +36.9% | 0.72 | 49 | 56% | -0.06 | [-0.56, +0.49] | 0.82 |
| MACD > signal | +16.5% | +3.8% | -48.1% | +36.8% | 0.28 | 43 | 49% | -0.49 | [-1.12, +0.15] | 0.14 |
| RSI 30/70 | +100.7% | +18.3% | -31.6% | +33.1% | 0.67 | 3 | 39% | -0.10 | [-0.81, +0.65] | 0.77 |
| Trailing stop 20% | +92.5% | +17.1% | -58.4% | +44.1% | 0.58 | 9 | 84% | -0.20 | [-0.62, +0.21] | 0.35 |
| Volume breakout | +79.5% | +15.2% | -32.4% | +30.2% | 0.62 | 9 | 38% | -0.16 | [-0.83, +0.55] | 0.66 |

### VST (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +568.5% | +57.4% | -48.8% | +52.4% | 1.13 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +471.7% | +51.7% | -48.8% | +43.6% | 1.18 | 3 | 65% | +0.05 | [-0.31, +0.46] | 0.81 |
| Close > 50-day SMA | +47.6% | +9.7% | -68.6% | +37.9% | 0.44 | 44 | 63% | -0.69 | [-1.35, -0.08] | 0.04 |
| MACD > signal | +84.6% | +15.8% | -49.9% | +37.6% | 0.58 | 47 | 52% | -0.55 | [-1.17, +0.17] | 0.10 |
| RSI 30/70 | +171.5% | +26.9% | -27.3% | +25.2% | 1.07 | 2 | 13% | -0.06 | [-0.95, +0.75] | 0.90 |
| Trailing stop 20% | +230.5% | +33.0% | -56.6% | +44.2% | 0.87 | 9 | 85% | -0.26 | [-0.76, +0.18] | 0.26 |
| Volume breakout | +263.6% | +36.1% | -31.2% | +31.5% | 1.14 | 9 | 44% | +0.01 | [-0.74, +0.88] | 0.99 |

### DELL (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1018.1% | +78.0% | -59.6% | +60.3% | 1.25 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +441.7% | +49.7% | -52.7% | +53.7% | 1.01 | 4 | 71% | -0.24 | [-0.65, +0.17] | 0.27 |
| Close > 50-day SMA | +1323.7% | +88.6% | -27.5% | +49.3% | 1.52 | 22 | 67% | +0.27 | [-0.22, +0.79] | 0.30 |
| MACD > signal | +193.6% | +29.3% | -57.7% | +44.2% | 0.79 | 45 | 53% | -0.46 | [-1.15, +0.23] | 0.20 |
| RSI 30/70 | +156.1% | +25.2% | -25.6% | +29.5% | 0.90 | 4 | 19% | -0.35 | [-1.28, +0.58] | 0.45 |
| Trailing stop 20% | +1069.2% | +79.9% | -55.9% | +51.0% | 1.40 | 7 | 79% | +0.15 | [-0.29, +0.59] | 0.53 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.18 | [-0.84, +0.45] | 0.59 |

### TSM (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +470.6% | +51.6% | -36.8% | +40.4% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.52 | [-0.99, -0.14] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.27 | [-0.79, +0.24] | 0.33 |
| MACD > signal | +120.0% | +20.7% | -32.1% | +28.6% | 0.80 | 45 | 50% | -0.43 | [-1.07, +0.20] | 0.19 |
| RSI 30/70 | +49.8% | +10.1% | -23.0% | +19.4% | 0.59 | 3 | 14% | -0.64 | [-1.52, +0.27] | 0.15 |
| Trailing stop 20% | +369.5% | +44.7% | -30.6% | +36.6% | 1.19 | 5 | 90% | -0.04 | [-0.40, +0.34] | 0.83 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.58 | [-1.40, +0.12] | 0.11 |

### BE (2022-10-17 to 2026-12-30)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1125.2% | +81.9% | -66.5% | +91.7% | 1.09 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +512.9% | +54.2% | -67.6% | +76.3% | 0.94 | 5 | 61% | -0.15 | [-0.80, +0.38] | 0.61 |
| Close > 50-day SMA | +367.1% | +44.5% | -49.4% | +69.6% | 0.86 | 31 | 51% | -0.24 | [-0.78, +0.27] | 0.39 |
| MACD > signal | +119.1% | +20.6% | -60.0% | +66.3% | 0.59 | 43 | 52% | -0.50 | [-1.25, +0.11] | 0.15 |
| RSI 30/70 | +133.3% | +22.4% | -51.5% | +42.6% | 0.68 | 4 | 38% | -0.41 | [-1.34, +0.48] | 0.40 |
| Trailing stop 20% | +197.4% | +29.7% | -60.6% | +74.9% | 0.70 | 19 | 62% | -0.39 | [-0.91, +0.08] | 0.13 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.17, +0.30] | 0.35 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 121 trading days of history, needs 452); SPCX (only 139 trading days of history, needs 452).

### ALAB

Walk-forward test on 246 unseen days (2026-01-07 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.526 | 0.466 | 0.25 | 0.684 | 0.685 |
| Logistic regression | 0.492 | 0.516 | 0.797 | 0.497 | 0.258 | 0.222 | 0.685 |
| Gradient boosting | 0.496 | 0.516 | 0.759 | 0.485 | 0.276 | 0.583 | 0.685 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 667.6 | 0.0 |  |  |
| Ridge regression | 679.0 | -0.0345 | 0.476 | 0.861 |
| Gradient boosting | 697.0 | -0.09 | 0.459 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      59.4%
  P(up) | Gradient boosting        68.7%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +1.82%
  80% range low                    -5.93%
  80% range high                   +10.20%
  daily volatility                 +6.17%
```

Best out-of-sample AUC **0.497**; smallest p-value against a naive baseline 0.759, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.522 | 0.527 | 0.618 | 0.488 | 0.25 | 1.19 | 1.083 |
| Logistic regression | 0.498 | 0.527 | 0.921 | 0.478 | 0.259 | 0.683 | 1.083 |
| Gradient boosting | 0.475 | 0.527 | 0.994 | 0.493 | 0.268 | 0.479 | 1.083 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.6 | 0.0 |  |  |
| Ridge regression | 429.0 | -0.0211 | 0.48 | 0.84 |
| Gradient boosting | 433.9 | -0.0445 | 0.478 | 0.977 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.1%
  P(up) | Gradient boosting        62.7%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.55%
  80% range low                    -6.00%
  80% range high                   +7.56%
  daily volatility                 +5.26%
```

Best out-of-sample AUC **0.493**; smallest p-value against a naive baseline 0.840, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.506 | 0.252 | 0.244 | 0.244 |
| Logistic regression | 0.498 | 0.509 | 0.71 | 0.508 | 0.26 | 0.201 | 0.244 |
| Gradient boosting | 0.513 | 0.509 | 0.449 | 0.496 | 0.27 | 0.406 | 0.244 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.6 | 0.0 |  |  |
| Ridge regression | 320.2 | -0.0226 | 0.493 | 0.738 |
| Gradient boosting | 324.3 | -0.0494 | 0.529 | 0.832 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.0%
  P(up) | Gradient boosting        56.6%
  P(up) | historical base rate     53.6%
  expected return (ridge)          +0.25%
  80% range low                    -5.09%
  80% range high                   +5.88%
  daily volatility                 +4.27%
```

Best out-of-sample AUC **0.508**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.517 | 0.469 | 0.249 | 0.79 | 0.791 |
| Logistic regression | 0.549 | 0.535 | 0.261 | 0.553 | 0.252 | 1.394 | 0.791 |
| Gradient boosting | 0.556 | 0.535 | 0.163 | 0.545 | 0.261 | 0.939 | 0.791 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.3 | 0.0 |  |  |
| Ridge regression | 500.7 | -0.0138 | 0.553 | 0.769 |
| Gradient boosting | 511.1 | -0.0563 | 0.478 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.8%
  P(up) | Gradient boosting        65.8%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +1.27%
  80% range low                    -4.34%
  80% range high                   +7.22%
  daily volatility                 +4.45%
```

Best out-of-sample AUC **0.553**; smallest p-value against a naive baseline 0.163, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.512 | 0.251 | 0.901 | 0.902 |
| Logistic regression | 0.545 | 0.507 | 0.04 | 0.54 | 0.253 | 0.287 | 0.902 |
| Gradient boosting | 0.531 | 0.507 | 0.143 | 0.536 | 0.261 | 0.458 | 0.902 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.5 | 0.0 |  |  |
| Ridge regression | 210.0 | -0.0243 | 0.516 | 0.97 |
| Gradient boosting | 213.7 | -0.0604 | 0.52 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.6%
  P(up) | Gradient boosting        52.8%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.17%
  80% range low                    -2.30%
  80% range high                   +2.71%
  daily volatility                 +1.95%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.040, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.461 | 0.25 |  | 0.036 |
| Logistic regression | 0.527 | 0.515 | 0.29 | 0.548 | 0.249 | -0.183 | 0.036 |
| Gradient boosting | 0.525 | 0.515 | 0.32 | 0.527 | 0.262 | -0.129 | 0.036 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 361.0 | 0.0 |  |  |
| Ridge regression | 361.3 | -0.0018 | 0.518 | 0.554 |
| Gradient boosting | 369.9 | -0.0503 | 0.524 | 0.99 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.7%
  P(up) | Gradient boosting        50.3%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.29%
  80% range low                    -3.42%
  80% range high                   +2.95%
  daily volatility                 +2.49%
```

Best out-of-sample AUC **0.548**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.462 | 0.251 | 0.177 | 0.177 |
| Logistic regression | 0.52 | 0.518 | 0.483 | 0.525 | 0.256 | 0.317 | 0.177 |
| Gradient boosting | 0.551 | 0.518 | 0.068 | 0.543 | 0.259 | 0.562 | 0.177 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.2 | 0.0 |  |  |
| Ridge regression | 257.8 | -0.0127 | 0.513 | 0.736 |
| Gradient boosting | 264.5 | -0.0663 | 0.484 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      55.7%
  P(up) | Gradient boosting        61.6%
  P(up) | historical base rate     54.2%
  expected return (ridge)          +0.35%
  80% range low                    -3.24%
  80% range high                   +4.08%
  daily volatility                 +2.85%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.502 | 0.502 | 0.517 | 0.449 | 0.25 | 0.727 | 0.728 |
| Logistic regression | 0.502 | 0.502 | 0.517 | 0.489 | 0.256 | 0.589 | 0.728 |
| Gradient boosting | 0.507 | 0.502 | 0.416 | 0.522 | 0.264 | 0.255 | 0.728 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.9 | 0.0 |  |  |
| Ridge regression | 378.8 | -0.0374 | 0.498 | 0.993 |
| Gradient boosting | 383.9 | -0.0656 | 0.516 | 0.995 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.5%
  P(up) | Gradient boosting        55.7%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +0.17%
  80% range low                    -3.89%
  80% range high                   +4.41%
  daily volatility                 +3.23%
```

Best out-of-sample AUC **0.522**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.471 | 0.25 | 0.653 | 0.654 |
| Logistic regression | 0.522 | 0.515 | 0.383 | 0.543 | 0.251 | 0.63 | 0.654 |
| Gradient boosting | 0.524 | 0.515 | 0.351 | 0.529 | 0.262 | 0.348 | 0.654 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.6 | -0.0251 | 0.527 | 0.936 |
| Gradient boosting | 225.9 | -0.1048 | 0.513 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.2%
  P(up) | Gradient boosting        44.2%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.00%
  80% range low                    -1.86%
  80% range high                   +1.88%
  daily volatility                 +1.46%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.475 | 0.249 | 0.511 | 0.512 |
| Logistic regression | 0.551 | 0.538 | 0.289 | 0.496 | 0.253 | 0.934 | 0.512 |
| Gradient boosting | 0.525 | 0.538 | 0.74 | 0.533 | 0.26 | 0.638 | 0.512 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.7 | 0.0 |  |  |
| Ridge regression | 262.6 | -0.0227 | 0.542 | 0.947 |
| Gradient boosting | 264.2 | -0.0351 | 0.513 | 0.953 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.5%
  P(up) | Gradient boosting        67.2%
  P(up) | historical base rate     55.3%
  expected return (ridge)          -0.22%
  80% range low                    -3.50%
  80% range high                   +3.18%
  daily volatility                 +2.61%
```

Best out-of-sample AUC **0.533**; smallest p-value against a naive baseline 0.289, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 241 unseen days (2026-01-14 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.535 | 0.535 | 0.526 | 0.465 | 0.249 | 0.706 | 0.707 |
| Logistic regression | 0.498 | 0.535 | 0.89 | 0.503 | 0.259 | 0.361 | 0.707 |
| Gradient boosting | 0.531 | 0.535 | 0.577 | 0.534 | 0.267 | 1.072 | 0.707 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 346.3 | 0.0 |  |  |
| Ridge regression | 356.2 | -0.0579 | 0.531 | 0.908 |
| Gradient boosting | 362.4 | -0.095 | 0.523 | 0.959 |

Forecast for the next session:

```
  P(up) | Logistic regression      64.8%
  P(up) | Gradient boosting        56.4%
  P(up) | historical base rate     54.4%
  expected return (ridge)          +0.65%
  80% range low                    -4.11%
  80% range high                   +5.64%
  daily volatility                 +3.77%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.577, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 538 unseen days (2024-11-05 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.491 | 0.251 | 0.412 | 0.413 |
| Logistic regression | 0.472 | 0.504 | 0.934 | 0.493 | 0.26 | -0.03 | 0.413 |
| Gradient boosting | 0.48 | 0.504 | 0.878 | 0.475 | 0.274 | -0.134 | 0.413 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.6 | 0.0 |  |  |
| Ridge regression | 358.5 | -0.0452 | 0.474 | 0.986 |
| Gradient boosting | 360.1 | -0.0546 | 0.507 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.5%
  P(up) | Gradient boosting        34.4%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.13%
  80% range low                    -3.90%
  80% range high                   +4.34%
  daily volatility                 +3.21%
```

Best out-of-sample AUC **0.493**; smallest p-value against a naive baseline 0.878, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.481 | 0.252 | 0.38 | 0.38 |
| Logistic regression | 0.476 | 0.505 | 0.92 | 0.491 | 0.258 | 0.8 | 0.38 |
| Gradient boosting | 0.516 | 0.505 | 0.32 | 0.525 | 0.266 | 0.763 | 0.38 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 384.9 | 0.0 |  |  |
| Ridge regression | 387.4 | -0.0132 | 0.5 | 0.727 |
| Gradient boosting | 397.2 | -0.0648 | 0.515 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.9%
  P(up) | Gradient boosting        50.5%
  P(up) | historical base rate     53.0%
  expected return (ridge)          +0.41%
  80% range low                    -3.21%
  80% range high                   +4.16%
  daily volatility                 +2.86%
```

Best out-of-sample AUC **0.525**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.455 | 0.25 | 1.048 | 1.048 |
| Logistic regression | 0.485 | 0.515 | 0.92 | 0.5 | 0.257 | -0.165 | 1.048 |
| Gradient boosting | 0.502 | 0.515 | 0.739 | 0.488 | 0.272 | 0.064 | 1.048 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.2 | 0.0 |  |  |
| Ridge regression | 437.3 | -0.0285 | 0.491 | 0.975 |
| Gradient boosting | 447.7 | -0.078 | 0.507 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.7%
  P(up) | Gradient boosting        57.3%
  P(up) | historical base rate     52.1%
  expected return (ridge)          +0.40%
  80% range low                    -5.59%
  80% range high                   +6.78%
  daily volatility                 +4.80%
```

Best out-of-sample AUC **0.500**; smallest p-value against a naive baseline 0.739, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.456 | 0.25 | 0.805 | 0.805 |
| Logistic regression | 0.54 | 0.52 | 0.185 | 0.524 | 0.252 | 1.063 | 0.805 |
| Gradient boosting | 0.518 | 0.52 | 0.551 | 0.517 | 0.263 | 0.94 | 0.805 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.5 | 0.0 |  |  |
| Ridge regression | 274.3 | 0.0013 | 0.511 | 0.48 |
| Gradient boosting | 282.4 | -0.0583 | 0.516 | 0.986 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.9%
  P(up) | Gradient boosting        38.3%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.66%
  80% range low                    -3.23%
  80% range high                   +4.71%
  daily volatility                 +3.07%
```

Best out-of-sample AUC **0.524**; smallest p-value against a naive baseline 0.185, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-18 to 2026-12-29).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.476 | 0.518 | 0.978 | 0.463 | 0.251 | -0.031 | 1.786 |
| Logistic regression | 0.473 | 0.518 | 0.985 | 0.461 | 0.267 | 0.96 | 1.786 |
| Gradient boosting | 0.5 | 0.518 | 0.815 | 0.477 | 0.27 | 1.688 | 1.786 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.4 | 0.0 |  |  |
| Ridge regression | 688.2 | -0.0476 | 0.467 | 0.997 |
| Gradient boosting | 690.0 | -0.0532 | 0.464 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      49.5%
  P(up) | Gradient boosting        61.7%
  P(up) | historical base rate     49.6%
  expected return (ridge)          +0.68%
  80% range low                    -6.53%
  80% range high                   +8.45%
  daily volatility                 +5.80%
```

Best out-of-sample AUC **0.477**; smallest p-value against a naive baseline 0.815, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.78 | True | 94.11 | +39.4% | +17.1% | +17.4% | -4.9% | 26.6 | 92.76 | 97.24 | 90.06 | -2.9% | 107 | 9925.0 | 289.0 |  |
| V | 2 | +0.76 | True | 443.11 | +21.9% | +26.7% | +22.4% | -1.0% | 25.8 | 433.91 | 448.3 | 420.1 | -3.2% | 23 | 9980.0 | 318.0 |  |
| LLY | 3 | +0.68 | True | 1339.25 | +30.0% | +12.7% | +29.4% | -7.2% | 26.3 | 1309.86 | 1431.4 | 1251.09 | -4.5% | 7 | 9169.0 | 411.0 |  |
| XOM | 4 | +0.68 | True | 161.81 | +37.5% | +20.3% | +27.5% | -13.0% | 13.3 | 157.88 | 163.64 | 151.86 | -3.8% | 63 | 9947.0 | 379.0 |  |
| PG | 5 | +0.65 | True | 173.85 | +23.1% | +19.6% | +19.6% | -1.8% | 23.4 | 169.63 | 177.43 | 164.88 | -2.8% | 58 | 9839.0 | 276.0 |  |
| AAPL | 6 | +0.64 | True | 339.98 | +29.8% | +15.7% | +21.3% | -5.2% | 32.2 | 333.73 | 354.76 | 321.24 | -3.7% | 29 | 9678.0 | 362.0 |  |
| COST | 7 | +0.52 | True | 1053.83 | +28.7% | +17.5% | +19.3% | -4.6% | 42.0 | 1041.95 | 1107.25 | 1010.8 | -3.0% | 9 | 9378.0 | 280.0 |  |
| AMD | 8 | +0.50 | True | 473.05 | +98.4% | -12.5% | +96.4% | -27.2% | 26.8 | 459.74 | 513.87 | 399.79 | -13.0% | 16 | 7356.0 | 959.0 |  |
| JNJ | 9 | +0.47 | True | 257.93 | +33.3% | +2.6% | +25.7% | -9.3% | 22.9 | 253.17 | 268.83 | 243.65 | -3.8% | 39 | 9874.0 | 371.0 |  |
| AMT | 10 | +0.40 | True | 196.76 | +8.2% | +20.8% | +30.4% | -2.9% | 28.1 | 192.18 | 202.96 | 184.92 | -3.8% | 52 | 9994.0 | 378.0 |  |
| MSFT | 11 | +0.38 | True | 462.17 | +0.8% | +20.7% | +32.1% | -16.7% | 19.1 | 453.24 | 477.83 | 428.68 | -5.4% | 22 | 9971.0 | 540.0 |  |
| LIN | 12 | +0.36 | True | 506.27 | +25.6% | -4.5% | +18.0% | -6.8% | 25.9 | 498.79 | 529.98 | 483.83 | -3.0% | 20 | 9976.0 | 299.0 |  |
| AMZN | 13 | +0.27 | True | 271.84 | +11.5% | +12.5% | +35.4% | -4.3% | 24.9 | 261.92 | 274.76 | 248.93 | -5.0% | 38 | 9953.0 | 493.0 |  |
| GE | 14 | +0.01 | True | 351.43 | +6.9% | -5.9% | +35.0% | -7.6% | 37.6 | 341.95 | 360.37 | 324.64 | -5.1% | 29 | 9917.0 | 502.0 |  |
| AVGO | 15 | -0.00 | True | 393.69 | -6.7% | +7.0% | +63.6% | -17.8% | 12.8 | 361.35 | 404.93 | 329.19 | -8.9% | 27 | 9756.0 | 868.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 121 trading days of history, needs 252); SPCX (only 139 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.2 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.1 | 5.6 | 6.3 | 4.5 | 0.1 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.2 | 6.7 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.8 | 3.6 | 2.1 | 4.3 | 4.5 | 4.2 |
| FSLR | 4.5 | 3.5 | 2.4 | 0.6 | 3.8 | 4.7 | 4.5 | 0.7 |
| ETN | 4.5 | 4.1 | 2.1 | 2.1 | 5.3 | 7.0 | 4.5 | 2.4 |
| TSLA | 4.5 | 3.9 | 2.2 | 0.1 | 4.5 | 5.9 | 4.5 | 0.1 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.6 | 2.1 | 4.2 | 4.5 | 6.5 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 3.0 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.2 |
| CEG | 4.5 | 3.7 | 2.3 | 1.4 | 4.2 | 5.3 | 4.5 | 1.6 |
| VST | 4.5 | 3.5 | 2.0 | 0.0 | 5.0 | 5.8 | 4.5 | 0.0 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.3 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.9 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.4 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.4 | 8.2 | 1.2 | 3.9 | 4.5 | 9.6 |
| XOM | 4.5 | 6.4 | 14.1 | 17.5 | -0.5 | -0.9 | 4.5 | 20.5 |
| UNH | 4.5 | 5.0 | 5.6 | 3.5 | 0.5 | 1.4 | 4.5 | 4.1 |
| COST | 4.5 | 8.3 | 16.4 | 18.0 | -0.7 | -1.1 | 4.5 | 21.0 |
| TLT | 4.5 | 12.9 | 19.9 | 30.0 | 0.1 | 0.9 | 4.5 | 18.0 |
| GLD | 4.5 | 6.0 | 4.3 | 4.9 | 1.8 | 4.2 | 4.5 | 5.8 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.81 | 12.4% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.82 | 7.5% | TSM |
| Risk parity | 12.6% | 2.69 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.80 | 7.07 | 21.0% | COST |

Concentration warnings:

- ALAB and MRVL have correlation 0.71: they tend to fall together
- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-30):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +53.5% | +30.1% | 1.58 | -24.5% |
| Inverse volatility | +36.7% | +21.5% | 1.56 | -16.3% |
| Risk parity | +28.3% | +16.5% | 1.60 | -11.4% |
| Minimum variance | +11.7% | +10.2% | 1.13 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,176 stock-days (18 watchlist stocks, 2022-01-03 to 2026-12-30), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2960 | -1.7% | +0.06% | 52% |
| within 1% | 10963 | +0.0% | +0.02% | 51% |
| up 1-3% | 3420 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 984 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-29 to 2026-12-29 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.6% a year (worst drawdown -41.1%) against +41.0% (-42.1%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference -0.08 (95% block-bootstrap CI [-0.22, +0.08]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +41.0% | 36.0% | 1.13 | -42.1% |
| Board on the pre-market price | +36.6% | 35.4% | 1.06 | -41.1% |
| Equal-weight watchlist | +41.7% | 35.8% | 1.15 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
