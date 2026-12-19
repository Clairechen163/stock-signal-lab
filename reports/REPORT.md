# stocklab report
Generated 2026-12-19 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-17 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMD | BUY | 507.18 | +11.6% | +0.7% | 1/18 | 2/15 | 496.19 | 508.19 | 421.00 | buy rank 1/18; +13% vs 200-day average; 20%+ off high, volatility spike |
| AMZN | BUY | 259.43 | +3.7% | +0.6% | 2/18 | 2/15 | 256.39 | 263.00 | 239.48 | buy rank 2/18; +4% vs 200-day average; MACD bearish, distribution days |
| IBM | BUY | 270.82 | +1.1% | +17.2% | 4/18 | 0/15 | 258.24 | 286.76 | 239.33 | buy rank 4/18; +12% vs 200-day average; no sell warnings |
| SPCX | WATCH* | 152.41 | +3.5% | +7.6% | 5/18 | 2/10 | 142.16 | 152.71 | 127.46 | +7% vs 50-day average; distribution days, 20%+ off high (provisional: 131 days of history) |
| SKHY | WATCH* | 136.82 | +6.6% | +11.6% | 15/18 | 2/10 | 135.70 | 140.70 | 116.64 | +1% vs 50-day average; distribution days, 20%+ off high (provisional: 113 days of history) |
| DELL | REDUCE | 349.76 | +8.4% | +8.4% | 3/18 | 6/15 |  |  |  | -4% vs 200-day average; below 50-day, below 200-day, distribution days, 20%+ off high, volatility spike |
| TSLA | REDUCE | 376.03 | +3.4% | -1.1% | 6/18 | 7/15 |  |  |  | -1% vs 200-day average; below 50-day, below 200-day, MACD bearish, distribution days, 20%+ off high, volatility spike |
| TSM | REDUCE | 357.07 | +7.1% | -0.4% | 7/18 | 8/15 |  |  |  | -11% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| CEG | REDUCE | 268.03 | +6.4% | -0.0% | 8/18 | 6/15 |  |  |  | -2% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| ETN | REDUCE | 331.68 | +5.2% | -1.6% | 9/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 275.29 | +5.1% | -0.8% | 10/18 | 8/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, MACD bearish, distribution days, 20%+ off high |
| VST | REDUCE | 135.50 | +4.0% | +6.6% | 11/18 | 7/15 |  |  |  | -8% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| BE | REDUCE | 212.21 | +10.5% | +22.3% | 12/18 | 6/15 |  |  |  | -7% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 805.20 | +5.0% | +3.2% | 13/18 | 7/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 176.69 | +11.0% | +18.8% | 14/18 | 8/15 |  |  |  | -9% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike |
| ALAB | REDUCE | 237.81 | +14.7% | +12.4% | 17/18 | 6/15 |  |  |  | -10% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| FSLR | REDUCE | 148.21 | +5.5% | -3.1% | 18/18 | 7/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| NVDA | SELL | 137.77 | +11.8% | -11.2% | 16/18 | 10/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, volatility spike, below chandelier stop |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-16 to 2026-12-17): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +33.3% | 34.2% | 1.01 | -39.1% | 98% | 6.5 |
| Equal-weight watchlist | +44.4% | 35.2% | 1.22 | -36.8% | 100% | 15.1 |
| SPY (buy & hold) | +12.4% | 17.4% | 0.76 | -22.1% |  |  |

Sharpe difference vs equal weight: -0.21, 95% block-bootstrap CI [-0.67, +0.21].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 239 | 51 | +0.7% | 53% | 0.56 |
| HOLD | 115 | 41 | -0.5% | 46% | 0.77 |
| WATCH | 185 | 52 | +1.6% | 54% | 0.17 |
| AVOID | 45 | 23 | +1.5% | 48% | 0.43 |
| REDUCE | 175 | 52 | -1.5% | 38% | 0.28 |
| SELL | 84 | 36 | -2.7% | 47% | 0.13 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 6/15, close 237.81 on 2026-12-17)
  RSI 57 | -50.8% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                264.82  (price is below, -10.2%)
    50-day SMA                 236.31  (price is above, +0.6%)
    Chandelier stop            175.63  (price is above, +35.4%)
```

```
AMD  HOLD  (score 2/15, close 507.18 on 2026-12-17)
  RSI 57 | -21.9% from 52-week high
  Triggered:
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 496.19  (price is above, +2.2%)
    200-day SMA                450.78  (price is above, +12.5%)
    Chandelier stop            442.23  (price is above, +14.7%)
```

```
NVDA  EXIT  (score 10/15, close 137.77 on 2026-12-17)
  RSI 44 | -42.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                198.61  (price is below, -30.6%)
    50-day SMA                 175.69  (price is below, -21.6%)
    Chandelier stop            142.39  (price is below, -3.2%)
```

```
MRVL  REDUCE  (score 8/15, close 176.69 on 2026-12-17)
  RSI 59 | -44.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                194.80  (price is below, -9.3%)
    50-day SMA                 181.63  (price is below, -2.7%)
    Chandelier stop            138.18  (price is above, +27.9%)
```

```
GOOG  REDUCE  (score 8/15, close 275.29 on 2026-12-17)
  RSI 47 | -30.9% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                331.35  (price is below, -16.9%)
    50-day SMA                 295.57  (price is below, -6.9%)
    Chandelier stop            268.23  (price is above, +2.6%)
```

```
FSLR  REDUCE  (score 7/15, close 148.21 on 2026-12-17)
  RSI 46 | -53.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                204.48  (price is below, -27.5%)
    50-day SMA                 164.87  (price is below, -10.1%)
    Chandelier stop            140.19  (price is above, +5.7%)
```

```
SKHY  WATCH  (score 2/10, close 136.82 on 2026-12-17)
  RSI 54 | -31.1% from high since listing
  Only 113 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 135.70  (price is above, +0.8%)
    Chandelier stop            113.59  (price is above, +20.5%)
```

```
ETN  REDUCE  (score 7/15, close 331.68 on 2026-12-17)
  RSI 48 | -27.7% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                391.08  (price is below, -15.2%)
    50-day SMA                 357.13  (price is below, -7.1%)
    Chandelier stop            318.60  (price is above, +4.1%)
```

```
TSLA  REDUCE  (score 7/15, close 376.03 on 2026-12-17)
  RSI 49 | -23.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 381.24  (price is below, -1.4%)
    200-day SMA                379.13  (price is below, -0.8%)
    Chandelier stop            375.23  (price is above, +0.2%)
```

```
SPCX  WATCH  (score 2/10, close 152.41 on 2026-12-17)
  RSI 62 | -27.9% from high since listing
  Only 131 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 142.16  (price is above, +7.2%)
    Chandelier stop            130.66  (price is above, +16.7%)
```

```
AMZN  HOLD  (score 2/15, close 259.43 on 2026-12-17)
  RSI 53 | -8.7% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 256.39  (price is above, +1.2%)
    200-day SMA                249.48  (price is above, +4.0%)
    Chandelier stop            248.65  (price is above, +4.3%)
```

```
IBM  HOLD  (score 0/15, close 270.82 on 2026-12-17)
  RSI 59 | -16.6% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            261.98  (price is above, +3.4%)
    50-day SMA                 248.44  (price is above, +9.0%)
    200-day SMA                242.65  (price is above, +11.6%)
```

```
GEV  REDUCE  (score 7/15, close 805.20 on 2026-12-17)
  RSI 55 | -31.4% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.79  (price is below, -14.7%)
    50-day SMA                 820.75  (price is below, -1.9%)
    Chandelier stop            731.67  (price is above, +10.1%)
```

```
CEG  REDUCE  (score 6/15, close 268.03 on 2026-12-17)
  RSI 58 | -26.4% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                272.71  (price is below, -1.7%)
    50-day SMA                 258.79  (price is above, +3.6%)
    Chandelier stop            243.07  (price is above, +10.3%)
```

```
VST  REDUCE  (score 7/15, close 135.50 on 2026-12-17)
  RSI 55 | -24.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                147.61  (price is below, -8.2%)
    50-day SMA                 135.69  (price is below, -0.1%)
    Chandelier stop            119.56  (price is above, +13.3%)
```

```
DELL  REDUCE  (score 6/15, close 349.76 on 2026-12-17)
  RSI 51 | -40.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    50-day SMA                 389.85  (price is below, -10.3%)
    200-day SMA                365.84  (price is below, -4.4%)
    Chandelier stop            300.43  (price is above, +16.4%)
```

```
TSM  REDUCE  (score 8/15, close 357.07 on 2026-12-17)
  RSI 50 | -26.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
  Levels to watch:
    200-day SMA                399.57  (price is below, -10.6%)
    50-day SMA                 384.38  (price is below, -7.1%)
    Chandelier stop            333.16  (price is above, +7.2%)
```

```
BE  REDUCE  (score 6/15, close 212.21 on 2026-12-17)
  RSI 56 | -38.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                227.00  (price is below, -6.5%)
    50-day SMA                 202.77  (price is above, +4.7%)
    Chandelier stop            179.37  (price is above, +18.3%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1087 | +0.03% | +0.69% | -0.66% | 0.000 | 0.016 | 40% | 36% | useful |
| below_sma50 | 21d | 1075 | +2.14% | +3.01% | -0.87% | 0.016 | 0.088 | 40% | 36% | useful |
| below_sma50 | 63d | 1020 | +8.04% | +9.91% | -1.86% | 0.008 | 0.066 | 40% | 36% | useful |
| below_sma200 | 5d | 535 | -0.07% | +0.64% | -0.71% | 0.003 | 0.038 | 38% | 36% | useful |
| below_sma200 | 21d | 523 | +1.42% | +2.75% | -1.33% | 0.011 | 0.073 | 38% | 36% | useful |
| below_sma200 | 63d | 487 | +8.98% | +8.83% | +0.15% | 0.555 | 1.000 | 38% | 36% | no edge |
| death_cross | 5d | 161 | -0.92% | +0.68% | -1.59% | 0.001 | 0.016 | 38% | 36% | useful |
| death_cross | 21d | 152 | +1.99% | +2.86% | -0.87% | 0.207 | 0.621 | 38% | 36% | weak (not significant) |
| death_cross | 63d | 139 | +13.90% | +9.47% | +4.43% | 0.973 | 1.000 | 38% | 36% | no edge |
| rsi_divergence | 5d | 506 | +0.42% | +0.78% | -0.36% | 0.089 | 0.326 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.10% | +3.37% | -0.28% | 0.320 | 0.718 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 491 | +10.70% | +11.21% | -0.51% | 0.326 | 0.718 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 649 | +1.83% | +0.75% | +1.07% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 645 | +3.65% | +3.27% | +0.38% | 0.782 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 625 | +10.32% | +11.10% | -0.78% | 0.226 | 0.621 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1630 | +0.86% | +0.72% | +0.14% | 0.811 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1600 | +3.44% | +3.14% | +0.30% | 0.816 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1534 | +10.83% | +10.41% | +0.42% | 0.738 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1061 | +1.01% | +0.73% | +0.29% | 0.933 | 1.000 | 36% | 36% | no edge |
| distribution_cluster | 21d | 1052 | +2.40% | +3.16% | -0.76% | 0.032 | 0.151 | 36% | 36% | weak (not significant) |
| distribution_cluster | 63d | 1007 | +9.76% | +10.55% | -0.79% | 0.177 | 0.585 | 36% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 770 | +1.21% | +0.69% | +0.52% | 0.986 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 741 | +3.40% | +3.00% | +0.41% | 0.786 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 689 | +12.41% | +9.78% | +2.63% | 0.993 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 408 | +0.92% | +0.84% | +0.08% | 0.594 | 1.000 | 52% | 36% | no edge |
| drawdown_20 | 21d | 403 | +2.49% | +3.69% | -1.20% | 0.058 | 0.241 | 52% | 36% | weak (not significant) |
| drawdown_20 | 63d | 379 | +13.13% | +12.45% | +0.68% | 0.672 | 1.000 | 52% | 36% | no edge |
| volatility_spike | 5d | 359 | +1.10% | +0.77% | +0.33% | 0.828 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 347 | +2.88% | +3.30% | -0.42% | 0.293 | 0.718 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 325 | +10.74% | +11.06% | -0.31% | 0.421 | 0.868 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1372 | +0.74% | +0.72% | +0.02% | 0.552 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 21d | 1345 | +3.42% | +3.15% | +0.27% | 0.772 | 1.000 | 37% | 36% | no edge |
| chandelier_stop | 63d | 1283 | +11.44% | +10.45% | +0.98% | 0.904 | 1.000 | 37% | 36% | no edge |

**6 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 113 trading days of history, needs 452); SPCX (only 131 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +65.5% | +29.5% | -63.2% | +99.5% | 0.76 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.7% | -74.0% | +89.7% | -0.25 | 3 | 76% | -1.01 | [-1.88, -0.35] | 0.01 |
| Close > 50-day SMA | +7.6% | +3.8% | -66.4% | +68.2% | 0.40 | 10 | 49% | -0.36 | [-1.43, +0.62] | 0.50 |
| MACD > signal | +52.6% | +24.2% | -70.4% | +69.4% | 0.65 | 23 | 51% | -0.10 | [-1.35, +1.05] | 0.85 |
| RSI 30/70 | +21.9% | +10.7% | -50.3% | +47.6% | 0.45 | 1 | 21% | -0.31 | [-1.78, +1.14] | 0.70 |
| Trailing stop 20% | -11.8% | -6.3% | -69.1% | +70.1% | 0.26 | 10 | 53% | -0.50 | [-1.61, +0.51] | 0.35 |
| Volume breakout | +91.8% | +39.7% | -55.7% | +61.6% | 0.85 | 4 | 39% | +0.09 | [-1.05, +1.13] | 0.87 |

### AMD (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +647.1% | +61.7% | -63.0% | +60.0% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +375.5% | +45.1% | -39.1% | +51.3% | 0.98 | 1 | 68% | -0.12 | [-0.62, +0.36] | 0.65 |
| Close > 50-day SMA | +147.4% | +24.2% | -49.9% | +44.0% | 0.71 | 37 | 54% | -0.39 | [-1.00, +0.12] | 0.16 |
| MACD > signal | +242.5% | +34.2% | -42.4% | +42.8% | 0.90 | 42 | 51% | -0.20 | [-0.80, +0.33] | 0.50 |
| RSI 30/70 | +72.9% | +14.0% | -54.7% | +35.0% | 0.55 | 3 | 34% | -0.55 | [-1.47, +0.39] | 0.23 |
| Trailing stop 20% | +188.0% | +28.7% | -58.9% | +51.6% | 0.75 | 11 | 73% | -0.35 | [-0.85, +0.09] | 0.14 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.30 | [-0.91, +0.36] | 0.38 |

### NVDA (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +954.2% | +75.5% | -50.1% | +52.3% | 1.33 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.20 | [-0.73, +0.23] | 0.39 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.22 | [-0.87, +0.41] | 0.51 |
| MACD > signal | +99.6% | +18.0% | -53.5% | +34.7% | 0.65 | 41 | 51% | -0.68 | [-1.40, -0.01] | 0.06 |
| RSI 30/70 | +1.9% | +0.5% | -36.3% | +23.5% | 0.13 | 1 | 5% | -1.20 | [-2.14, -0.17] | 0.02 |
| Trailing stop 20% | +792.3% | +68.7% | -36.6% | +44.8% | 1.39 | 7 | 89% | +0.06 | [-0.38, +0.50] | 0.78 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.17 | [-1.09, +0.63] | 0.72 |

### MRVL (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +273.3% | +37.0% | -61.3% | +68.8% | 0.80 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.36 | [-0.78, +0.06] | 0.09 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.31 | [-0.97, +0.24] | 0.31 |
| MACD > signal | +150.1% | +24.5% | -62.5% | +51.0% | 0.68 | 43 | 52% | -0.12 | [-0.85, +0.62] | 0.75 |
| RSI 30/70 | +84.0% | +15.7% | -32.1% | +33.2% | 0.61 | 2 | 22% | -0.19 | [-1.11, +0.76] | 0.68 |
| Trailing stop 20% | +73.2% | +14.0% | -53.3% | +56.7% | 0.51 | 15 | 75% | -0.29 | [-0.80, +0.22] | 0.28 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.27 | [-1.15, +0.51] | 0.54 |

### GOOG (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +171.9% | +27.0% | -35.0% | +32.0% | 0.91 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.07 | [-0.43, +0.54] | 0.75 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.16 | [-0.82, +0.49] | 0.65 |
| MACD > signal | +21.6% | +4.8% | -26.1% | +22.3% | 0.32 | 44 | 51% | -0.59 | [-1.25, +0.09] | 0.09 |
| RSI 30/70 | +45.8% | +9.4% | -19.5% | +17.6% | 0.60 | 4 | 25% | -0.31 | [-1.17, +0.64] | 0.50 |
| Trailing stop 20% | +60.5% | +12.0% | -40.4% | +29.4% | 0.53 | 6 | 90% | -0.37 | [-0.83, +0.01] | 0.09 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.08 | [-0.72, +0.87] | 0.85 |

### FSLR (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +12.2% | +2.8% | -60.0% | +55.4% | 0.32 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +6.5% | +1.5% | -51.1% | +41.2% | 0.24 | 4 | 57% | -0.08 | [-0.72, +0.49] | 0.78 |
| Close > 50-day SMA | +25.8% | +5.6% | -46.8% | +39.8% | 0.33 | 29 | 48% | +0.01 | [-0.60, +0.53] | 0.97 |
| MACD > signal | -60.9% | -20.1% | -74.1% | +41.0% | -0.34 | 48 | 50% | -0.67 | [-1.35, -0.01] | 0.06 |
| RSI 30/70 | +26.8% | +5.8% | -42.8% | +31.4% | 0.33 | 2 | 29% | +0.01 | [-0.88, +0.78] | 0.98 |
| Trailing stop 20% | -4.6% | -1.1% | -57.9% | +44.9% | 0.20 | 12 | 67% | -0.13 | [-0.67, +0.34] | 0.65 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.32 | [-1.18, +0.41] | 0.43 |

### ETN (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +147.0% | +24.1% | -34.5% | +34.7% | 0.80 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.34 | [-0.75, +0.01] | 0.08 |
| Close > 50-day SMA | +40.2% | +8.4% | -37.5% | +24.4% | 0.45 | 43 | 64% | -0.34 | [-0.96, +0.29] | 0.28 |
| MACD > signal | +24.4% | +5.4% | -31.4% | +22.8% | 0.34 | 49 | 51% | -0.45 | [-1.16, +0.27] | 0.22 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.44 | [-1.39, +0.68] | 0.40 |
| Trailing stop 20% | +175.7% | +27.4% | -23.6% | +30.6% | 0.95 | 2 | 92% | +0.15 | [-0.09, +0.43] | 0.27 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.45 | [-1.28, +0.40] | 0.29 |

### TSLA (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +57.8% | +11.5% | -54.6% | +58.6% | 0.48 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -32.6% | -9.0% | -62.9% | +40.6% | -0.03 | 4 | 48% | -0.51 | [-1.38, +0.30] | 0.21 |
| Close > 50-day SMA | +39.0% | +8.2% | -41.1% | +38.9% | 0.40 | 43 | 52% | -0.08 | [-0.83, +0.72] | 0.84 |
| MACD > signal | +344.4% | +42.8% | -39.5% | +41.1% | 1.07 | 42 | 51% | +0.59 | [-0.07, +1.32] | 0.10 |
| RSI 30/70 | +46.0% | +9.5% | -52.7% | +41.5% | 0.42 | 4 | 45% | -0.05 | [-0.75, +0.68] | 0.87 |
| Trailing stop 20% | +14.6% | +3.3% | -47.9% | +46.4% | 0.30 | 11 | 73% | -0.18 | [-0.80, +0.41] | 0.55 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.03 | [-0.89, +0.98] | 0.94 |

### AMZN (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +115.5% | +20.1% | -32.2% | +34.0% | 0.71 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +33.4% | +7.1% | -41.4% | +28.4% | 0.38 | 2 | 76% | -0.32 | [-0.96, +0.27] | 0.26 |
| Close > 50-day SMA | +17.8% | +4.0% | -47.1% | +23.4% | 0.28 | 37 | 63% | -0.42 | [-1.13, +0.27] | 0.24 |
| MACD > signal | -6.1% | -1.5% | -28.7% | +23.1% | 0.05 | 52 | 51% | -0.66 | [-1.38, +0.03] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.13 | [-0.58, +0.89] | 0.72 |
| Trailing stop 20% | +73.6% | +14.1% | -29.6% | +30.4% | 0.58 | 3 | 88% | -0.12 | [-0.46, +0.23] | 0.46 |
| Volume breakout | +2.1% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 46% | -0.59 | [-1.43, +0.25] | 0.21 |

### IBM (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +156.9% | +25.3% | -37.5% | +32.1% | 0.87 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +66.8% | +13.0% | -28.7% | +22.7% | 0.65 | 2 | 71% | -0.22 | [-0.88, +0.47] | 0.56 |
| Close > 50-day SMA | +59.7% | +11.8% | -43.2% | +26.0% | 0.56 | 28 | 61% | -0.30 | [-0.77, +0.29] | 0.24 |
| MACD > signal | +133.1% | +22.4% | -43.1% | +24.6% | 0.95 | 30 | 52% | +0.08 | [-0.52, +0.88] | 0.81 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.47 | [-0.63, +1.39] | 0.35 |
| Trailing stop 20% | +95.0% | +17.3% | -45.9% | +30.9% | 0.68 | 3 | 92% | -0.19 | [-0.44, +0.01] | 0.10 |
| Volume breakout | +54.8% | +11.0% | -31.5% | +17.6% | 0.68 | 11 | 41% | -0.19 | [-1.06, +0.76] | 0.67 |

### GEV (2025-01-13 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +111.4% | +47.4% | -41.7% | +57.0% | 0.97 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +55.0% | -38.3% | +53.4% | 1.09 | 1 | 93% | +0.12 | [-0.20, +0.49] | 0.48 |
| Close > 50-day SMA | +79.1% | +35.3% | -32.7% | +42.7% | 0.92 | 15 | 60% | -0.04 | [-0.66, +0.61] | 0.87 |
| MACD > signal | +36.9% | +17.7% | -39.0% | +41.9% | 0.60 | 18 | 47% | -0.37 | [-1.19, +0.59] | 0.40 |
| RSI 30/70 | +25.4% | +12.4% | -41.7% | +37.6% | 0.50 | 1 | 35% | -0.47 | [-1.51, +0.67] | 0.41 |
| Trailing stop 20% | +44.2% | +20.9% | -45.9% | +48.8% | 0.64 | 5 | 83% | -0.33 | [-0.94, +0.20] | 0.24 |
| Volume breakout | +24.5% | +12.0% | -24.6% | +32.6% | 0.52 | 3 | 34% | -0.45 | [-1.69, +0.80] | 0.47 |

### CEG (2022-11-02 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +193.0% | +29.9% | -50.7% | +49.5% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.9% | -50.7% | +43.0% | 0.60 | 3 | 70% | -0.18 | [-0.63, +0.25] | 0.43 |
| Close > 50-day SMA | +128.2% | +22.2% | -43.6% | +36.9% | 0.73 | 49 | 56% | -0.05 | [-0.57, +0.46] | 0.84 |
| MACD > signal | +15.3% | +3.5% | -48.1% | +36.9% | 0.28 | 43 | 49% | -0.50 | [-1.16, +0.12] | 0.13 |
| RSI 30/70 | +98.5% | +18.2% | -31.6% | +33.1% | 0.67 | 3 | 39% | -0.11 | [-0.80, +0.66] | 0.79 |
| Trailing stop 20% | +90.4% | +17.0% | -58.4% | +44.2% | 0.57 | 9 | 84% | -0.20 | [-0.66, +0.19] | 0.31 |
| Volume breakout | +86.0% | +16.3% | -30.0% | +30.3% | 0.65 | 9 | 38% | -0.12 | [-0.86, +0.57] | 0.70 |

### VST (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +532.3% | +55.3% | -48.8% | +52.4% | 1.11 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +469.4% | +51.5% | -48.8% | +43.6% | 1.18 | 3 | 66% | +0.07 | [-0.28, +0.51] | 0.73 |
| Close > 50-day SMA | +54.1% | +10.9% | -67.2% | +37.9% | 0.47 | 44 | 62% | -0.64 | [-1.25, -0.02] | 0.04 |
| MACD > signal | +75.3% | +14.4% | -49.9% | +37.5% | 0.55 | 47 | 51% | -0.56 | [-1.17, +0.14] | 0.09 |
| RSI 30/70 | +157.8% | +25.4% | -27.3% | +24.9% | 1.03 | 2 | 12% | -0.08 | [-0.96, +0.75] | 0.87 |
| Trailing stop 20% | +243.7% | +34.3% | -56.3% | +44.2% | 0.89 | 9 | 86% | -0.22 | [-0.65, +0.22] | 0.34 |
| Volume breakout | +278.5% | +37.4% | -31.2% | +31.4% | 1.18 | 9 | 43% | +0.07 | [-0.69, +0.87] | 0.87 |

### DELL (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +913.1% | +73.9% | -59.6% | +60.4% | 1.21 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +430.0% | +48.9% | -52.7% | +53.7% | 1.00 | 3 | 71% | -0.21 | [-0.69, +0.24] | 0.34 |
| Close > 50-day SMA | +1326.9% | +88.7% | -27.5% | +49.3% | 1.52 | 21 | 67% | +0.31 | [-0.20, +0.84] | 0.20 |
| MACD > signal | +166.1% | +26.3% | -57.7% | +44.3% | 0.74 | 45 | 53% | -0.47 | [-1.14, +0.19] | 0.18 |
| RSI 30/70 | +149.3% | +24.4% | -25.6% | +29.4% | 0.88 | 4 | 18% | -0.33 | [-1.23, +0.61] | 0.48 |
| Trailing stop 20% | +983.8% | +76.7% | -55.9% | +51.2% | 1.36 | 7 | 80% | +0.15 | [-0.28, +0.56] | 0.47 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.14 | [-0.84, +0.47] | 0.66 |

### TSM (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +411.4% | +47.7% | -36.8% | +40.8% | 1.16 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.45 | [-0.92, -0.02] | 0.05 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.20 | [-0.77, +0.37] | 0.52 |
| MACD > signal | +95.1% | +17.3% | -32.1% | +29.0% | 0.70 | 46 | 50% | -0.46 | [-1.08, +0.15] | 0.14 |
| RSI 30/70 | +49.4% | +10.1% | -23.0% | +19.7% | 0.58 | 3 | 14% | -0.58 | [-1.47, +0.29] | 0.17 |
| Trailing stop 20% | +302.3% | +39.4% | -30.6% | +37.0% | 1.08 | 5 | 91% | -0.08 | [-0.46, +0.28] | 0.66 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.51 | [-1.33, +0.26] | 0.19 |

### BE (2022-10-05 to 2026-12-17)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1011.6% | +77.8% | -66.5% | +91.8% | 1.07 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +451.2% | +50.3% | -67.6% | +76.4% | 0.91 | 5 | 62% | -0.16 | [-0.78, +0.40] | 0.61 |
| Close > 50-day SMA | +373.0% | +44.9% | -49.4% | +69.5% | 0.86 | 31 | 51% | -0.21 | [-0.76, +0.31] | 0.46 |
| MACD > signal | +121.1% | +20.9% | -60.0% | +66.3% | 0.60 | 43 | 51% | -0.47 | [-1.23, +0.14] | 0.17 |
| RSI 30/70 | +147.7% | +24.2% | -61.8% | +47.0% | 0.69 | 4 | 47% | -0.38 | [-1.30, +0.46] | 0.38 |
| Trailing stop 20% | +108.1% | +19.1% | -63.1% | +73.9% | 0.59 | 20 | 60% | -0.48 | [-1.01, +0.02] | 0.07 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.33 | [-1.09, +0.33] | 0.40 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 113 trading days of history, needs 452); SPCX (only 131 trading days of history, needs 452).

### ALAB

Walk-forward test on 238 unseen days (2026-01-07 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.521 | 0.521 | 0.526 | 0.462 | 0.25 | 0.889 | 0.889 |
| Logistic regression | 0.496 | 0.521 | 0.801 | 0.501 | 0.257 | 0.388 | 0.889 |
| Gradient boosting | 0.492 | 0.521 | 0.835 | 0.481 | 0.277 | 0.645 | 0.889 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 674.2 | 0.0 |  |  |
| Ridge regression | 685.6 | -0.0341 | 0.479 | 0.856 |
| Gradient boosting | 704.6 | -0.0923 | 0.458 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      39.5%
  P(up) | Gradient boosting        50.8%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -1.31%
  80% range low                    -12.14%
  80% range high                   +10.85%
  daily volatility                 +9.07%
```

Best out-of-sample AUC **0.501**; smallest p-value against a naive baseline 0.801, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.525 | 0.739 | 0.487 | 0.25 | 1.102 | 1.061 |
| Logistic regression | 0.496 | 0.525 | 0.921 | 0.483 | 0.258 | 0.577 | 1.061 |
| Gradient boosting | 0.496 | 0.525 | 0.921 | 0.498 | 0.267 | 0.592 | 1.061 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.6 | 0.0 |  |  |
| Ridge regression | 427.3 | -0.0125 | 0.485 | 0.733 |
| Gradient boosting | 434.2 | -0.0456 | 0.482 | 0.984 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.9%
  P(up) | Gradient boosting        44.0%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.50%
  80% range low                    -8.93%
  80% range high                   +8.71%
  daily volatility                 +6.91%
```

Best out-of-sample AUC **0.498**; smallest p-value against a naive baseline 0.733, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.517 | 0.251 | 0.285 | 0.285 |
| Logistic regression | 0.493 | 0.509 | 0.791 | 0.511 | 0.258 | 0.225 | 0.285 |
| Gradient boosting | 0.515 | 0.509 | 0.416 | 0.489 | 0.272 | 0.52 | 0.285 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.2 | 0.0 |  |  |
| Ridge regression | 317.8 | -0.01 | 0.496 | 0.619 |
| Gradient boosting | 321.3 | -0.032 | 0.507 | 0.74 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.9%
  P(up) | Gradient boosting        54.5%
  P(up) | historical base rate     53.3%
  expected return (ridge)          -0.66%
  80% range low                    -10.62%
  80% range high                   +10.41%
  daily volatility                 +8.25%
```

Best out-of-sample AUC **0.511**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.468 | 0.249 | 0.907 | 0.907 |
| Logistic regression | 0.529 | 0.538 | 0.681 | 0.549 | 0.252 | 0.764 | 0.907 |
| Gradient boosting | 0.544 | 0.538 | 0.416 | 0.552 | 0.258 | 0.932 | 0.907 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 496.7 | 0.0 |  |  |
| Ridge regression | 499.0 | -0.0091 | 0.536 | 0.685 |
| Gradient boosting | 508.7 | -0.0487 | 0.495 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      30.7%
  P(up) | Gradient boosting        51.5%
  P(up) | historical base rate     52.7%
  expected return (ridge)          -1.68%
  80% range low                    -9.89%
  80% range high                   +7.29%
  daily volatility                 +6.81%
```

Best out-of-sample AUC **0.552**; smallest p-value against a naive baseline 0.416, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.509 | 0.509 | 0.517 | 0.504 | 0.251 | 0.881 | 0.882 |
| Logistic regression | 0.542 | 0.509 | 0.068 | 0.534 | 0.254 | 0.418 | 0.882 |
| Gradient boosting | 0.507 | 0.509 | 0.551 | 0.532 | 0.263 | 0.071 | 0.882 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.2 | 0.0 |  |  |
| Ridge regression | 209.4 | -0.0215 | 0.515 | 0.951 |
| Gradient boosting | 212.9 | -0.0565 | 0.533 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      54.4%
  P(up) | Gradient boosting        58.9%
  P(up) | historical base rate     52.9%
  expected return (ridge)          -0.03%
  80% range low                    -3.63%
  80% range high                   +3.71%
  daily volatility                 +2.86%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.068, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.475 | 0.25 |  | -0.045 |
| Logistic regression | 0.531 | 0.515 | 0.234 | 0.545 | 0.249 | 0.032 | -0.045 |
| Gradient boosting | 0.489 | 0.515 | 0.892 | 0.525 | 0.261 | -0.358 | -0.045 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 363.8 | 0.0 |  |  |
| Ridge regression | 364.1 | -0.0015 | 0.511 | 0.547 |
| Gradient boosting | 372.6 | -0.0486 | 0.529 | 0.989 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.1%
  P(up) | Gradient boosting        54.4%
  P(up) | historical base rate     48.8%
  expected return (ridge)          -0.09%
  80% range low                    -4.56%
  80% range high                   +4.59%
  daily volatility                 +3.57%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.52 | 0.52 | 0.517 | 0.457 | 0.251 | 0.22 | 0.221 |
| Logistic regression | 0.524 | 0.52 | 0.449 | 0.534 | 0.254 | 0.472 | 0.221 |
| Gradient boosting | 0.524 | 0.52 | 0.449 | 0.533 | 0.261 | 0.235 | 0.221 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.3 | 0.0 |  |  |
| Ridge regression | 257.0 | -0.006 | 0.524 | 0.624 |
| Gradient boosting | 263.1 | -0.0539 | 0.511 | 0.965 |

Forecast for the next session:

```
  P(up) | Logistic regression      33.4%
  P(up) | Gradient boosting        56.0%
  P(up) | historical base rate     54.1%
  expected return (ridge)          -0.62%
  80% range low                    -5.33%
  80% range high                   +4.32%
  daily volatility                 +3.79%
```

Best out-of-sample AUC **0.534**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.5 | 0.5 | 0.517 | 0.456 | 0.25 | 0.625 | 0.625 |
| Logistic regression | 0.531 | 0.5 | 0.08 | 0.504 | 0.254 | 0.942 | 0.625 |
| Gradient boosting | 0.509 | 0.5 | 0.351 | 0.517 | 0.267 | 0.536 | 0.625 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 373.4 | 0.0 |  |  |
| Ridge regression | 379.0 | -0.0301 | 0.5 | 0.973 |
| Gradient boosting | 382.5 | -0.0493 | 0.498 | 0.981 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.3%
  P(up) | Gradient boosting        42.9%
  P(up) | historical base rate     50.9%
  expected return (ridge)          -0.06%
  80% range low                    -5.70%
  80% range high                   +5.92%
  daily volatility                 +4.54%
```

Best out-of-sample AUC **0.517**; smallest p-value against a naive baseline 0.080, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.446 | 0.25 | 0.636 | 0.637 |
| Logistic regression | 0.533 | 0.516 | 0.234 | 0.55 | 0.25 | 0.924 | 0.637 |
| Gradient boosting | 0.511 | 0.516 | 0.618 | 0.522 | 0.263 | 0.117 | 0.637 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.7 | 0.0 |  |  |
| Ridge regression | 216.6 | -0.0175 | 0.547 | 0.869 |
| Gradient boosting | 225.6 | -0.1038 | 0.509 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      44.0%
  P(up) | Gradient boosting        68.6%
  P(up) | historical base rate     51.4%
  expected return (ridge)          -0.13%
  80% range low                    -3.25%
  80% range high                   +3.09%
  daily volatility                 +2.48%
```

Best out-of-sample AUC **0.550**; smallest p-value against a naive baseline 0.234, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.517 | 0.467 | 0.249 | 0.469 | 0.469 |
| Logistic regression | 0.538 | 0.536 | 0.483 | 0.493 | 0.253 | 0.735 | 0.469 |
| Gradient boosting | 0.522 | 0.536 | 0.766 | 0.524 | 0.26 | 0.61 | 0.469 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.5 | 0.0 |  |  |
| Ridge regression | 262.0 | -0.0189 | 0.527 | 0.907 |
| Gradient boosting | 262.6 | -0.0241 | 0.513 | 0.9 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.3%
  P(up) | Gradient boosting        65.9%
  P(up) | historical base rate     55.1%
  expected return (ridge)          -0.51%
  80% range low                    -4.05%
  80% range high                   +3.17%
  daily volatility                 +2.83%
```

Best out-of-sample AUC **0.524**; smallest p-value against a naive baseline 0.483, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 233 unseen days (2026-01-14 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.536 | 0.536 | 0.527 | 0.462 | 0.249 | 0.714 | 0.715 |
| Logistic regression | 0.506 | 0.536 | 0.838 | 0.515 | 0.257 | 0.389 | 0.715 |
| Gradient boosting | 0.536 | 0.536 | 0.527 | 0.532 | 0.268 | 1.155 | 0.715 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 351.3 | 0.0 |  |  |
| Ridge regression | 360.2 | -0.0515 | 0.541 | 0.882 |
| Gradient boosting | 366.1 | -0.0861 | 0.524 | 0.943 |

Forecast for the next session:

```
  P(up) | Logistic regression      40.2%
  P(up) | Gradient boosting        62.5%
  P(up) | historical base rate     54.4%
  expected return (ridge)          -2.23%
  80% range low                    -8.06%
  80% range high                   +3.97%
  daily volatility                 +4.80%
```

Best out-of-sample AUC **0.532**; smallest p-value against a naive baseline 0.527, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 530 unseen days (2024-11-05 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.491 | 0.251 | 0.406 | 0.406 |
| Logistic regression | 0.472 | 0.504 | 0.936 | 0.493 | 0.26 | -0.016 | 0.406 |
| Gradient boosting | 0.481 | 0.504 | 0.861 | 0.475 | 0.273 | -0.0 | 0.406 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 352.6 | 0.0 |  |  |
| Ridge regression | 360.3 | -0.0443 | 0.474 | 0.984 |
| Gradient boosting | 361.3 | -0.05 | 0.515 | 0.971 |

Forecast for the next session:

```
  P(up) | Logistic regression      41.0%
  P(up) | Gradient boosting        27.2%
  P(up) | historical base rate     52.0%
  expected return (ridge)          -0.72%
  80% range low                    -5.56%
  80% range high                   +4.37%
  daily volatility                 +3.90%
```

Best out-of-sample AUC **0.493**; smallest p-value against a naive baseline 0.861, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.478 | 0.251 | 0.36 | 0.361 |
| Logistic regression | 0.493 | 0.507 | 0.766 | 0.49 | 0.259 | 0.895 | 0.361 |
| Gradient boosting | 0.533 | 0.507 | 0.125 | 0.54 | 0.265 | 1.173 | 0.361 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 386.6 | 0.0 |  |  |
| Ridge regression | 390.2 | -0.0187 | 0.495 | 0.795 |
| Gradient boosting | 397.9 | -0.0596 | 0.498 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      47.7%
  P(up) | Gradient boosting        44.5%
  P(up) | historical base rate     53.0%
  expected return (ridge)          -1.02%
  80% range low                    -5.31%
  80% range high                   +3.46%
  daily volatility                 +3.45%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.125, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.516 | 0.516 | 0.517 | 0.47 | 0.25 | 1.054 | 1.054 |
| Logistic regression | 0.502 | 0.516 | 0.766 | 0.513 | 0.255 | 0.137 | 1.054 |
| Gradient boosting | 0.52 | 0.516 | 0.449 | 0.523 | 0.263 | 0.545 | 1.054 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.0 | 0.0 |  |  |
| Ridge regression | 436.7 | -0.0267 | 0.478 | 0.965 |
| Gradient boosting | 445.2 | -0.067 | 0.52 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.9%
  P(up) | Gradient boosting        50.9%
  P(up) | historical base rate     51.8%
  expected return (ridge)          -0.65%
  80% range low                    -9.79%
  80% range high                   +9.42%
  daily volatility                 +7.53%
```

Best out-of-sample AUC **0.523**; smallest p-value against a naive baseline 0.449, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.525 | 0.525 | 0.517 | 0.468 | 0.25 | 0.926 | 0.927 |
| Logistic regression | 0.538 | 0.525 | 0.29 | 0.527 | 0.251 | 0.968 | 0.927 |
| Gradient boosting | 0.527 | 0.525 | 0.483 | 0.528 | 0.259 | 1.107 | 0.927 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 277.6 | 0.0 |  |  |
| Ridge regression | 277.1 | 0.0037 | 0.513 | 0.443 |
| Gradient boosting | 283.6 | -0.0435 | 0.509 | 0.926 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.3%
  P(up) | Gradient boosting        49.6%
  P(up) | historical base rate     51.7%
  expected return (ridge)          -0.71%
  80% range low                    -6.88%
  80% range high                   +5.86%
  daily volatility                 +5.00%
```

Best out-of-sample AUC **0.528**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-08 to 2026-12-16).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.485 | 0.515 | 0.92 | 0.47 | 0.251 |  | 1.786 |
| Logistic regression | 0.487 | 0.515 | 0.907 | 0.467 | 0.266 | 1.057 | 1.786 |
| Gradient boosting | 0.498 | 0.515 | 0.791 | 0.471 | 0.27 | 1.203 | 1.786 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.6 | 0.0 |  |  |
| Ridge regression | 690.1 | -0.0529 | 0.467 | 0.999 |
| Gradient boosting | 690.6 | -0.0544 | 0.453 | 0.998 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.9%
  P(up) | Gradient boosting        62.5%
  P(up) | historical base rate     49.4%
  expected return (ridge)          +0.42%
  80% range low                    -10.28%
  80% range high                   +12.40%
  daily volatility                 +8.79%
```

Best out-of-sample AUC **0.471**; smallest p-value against a naive baseline 0.791, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| KO | 1 | +0.83 | True | 92.79 | +43.1% | +18.2% | +18.0% | -6.2% | 26.4 | 91.16 | 97.27 | 87.9 | -3.6% | 109 | 9936.0 | 355.0 |  |
| LLY | 2 | +0.78 | True | 1325.00 | +35.1% | +20.9% | +30.2% | -8.2% | 25.7 | 1290.0 | 1431.4 | 1220.01 | -5.4% | 7 | 9030.0 | 490.0 |  |
| V | 3 | +0.76 | True | 423.64 | +21.7% | +29.9% | +23.1% | -3.7% | 25.0 | 415.74 | 440.6 | 398.99 | -4.0% | 24 | 9978.0 | 402.0 |  |
| AMD | 4 | +0.68 | True | 507.18 | +140.7% | -5.6% | +97.9% | -21.9% | 29.1 | 496.19 | 508.19 | 421.0 | -15.2% | 13 | 6450.0 | 977.0 |  |
| PG | 5 | +0.61 | True | 171.90 | +21.7% | +15.9% | +20.4% | -2.9% | 23.4 | 166.3 | 177.43 | 160.79 | -3.3% | 60 | 9978.0 | 330.0 |  |
| AAPL | 6 | +0.60 | True | 328.73 | +28.6% | +10.5% | +21.4% | -8.3% | 31.9 | 321.68 | 359.26 | 307.59 | -4.4% | 31 | 9972.0 | 437.0 |  |
| JNJ | 7 | +0.55 | True | 252.92 | +35.3% | +11.8% | +25.9% | -11.0% | 22.6 | 246.85 | 277.01 | 234.72 | -4.9% | 40 | 9874.0 | 485.0 |  |
| COST | 8 | +0.45 | True | 1019.70 | +29.8% | +10.5% | +19.7% | -7.7% | 41.5 | 1000.68 | 1107.25 | 962.65 | -3.8% | 9 | 9006.0 | 342.0 |  |
| AMT | 9 | +0.33 | True | 196.13 | +6.4% | +12.6% | +30.9% | +0.0% | 28.3 | 186.62 | 196.52 | 178.04 | -4.6% | 53 | 9891.0 | 455.0 |  |
| AMZN | 10 | +0.25 | True | 259.43 | +15.9% | +6.2% | +35.6% | -8.7% | 24.2 | 256.39 | 263.0 | 239.48 | -6.6% | 39 | 9999.0 | 659.0 |  |
| GE | 11 | -0.02 | True | 331.85 | +9.9% | -7.0% | +34.8% | -12.8% | 36.4 | 330.31 | 346.88 | 310.15 | -6.1% | 30 | 9909.0 | 605.0 |  |
| AVGO | 12 | -0.06 | True | 389.05 | +0.8% | -5.1% | +63.3% | -18.9% | 12.7 | 334.16 | 389.83 | 295.44 | -11.6% | 25 | 8354.0 | 968.0 |  |
| IBM | 13 | -0.09 | True | 270.82 | -21.7% | +10.3% | +34.3% | -16.6% | 20.9 | 258.24 | 286.76 | 239.33 | -7.3% | 38 | 9813.0 | 718.0 |  |
| XOM | 14 | +0.70 | False | 150.13 | +49.7% | +10.3% | +27.7% | -19.3% | 12.7 | 146.5 | 163.64 | 139.23 | -5.0% | 68 | 9962.0 | 494.0 | below 200-day SMA |
| DELL | 15 | +0.63 | False | 349.76 | +143.9% | -14.3% | +99.0% | -40.5% | 10.1 | 326.75 | 376.93 | 268.71 | -17.8% | 17 | 5555.0 | 987.0 | below 200-day SMA |

## 7. Portfolio construction

Not included: SKHY (only 113 trading days of history, needs 252); SPCX (only 131 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.1 | 0.0 | 12.2 | 6.6 | 4.6 | 0.0 |
| AMD | 4.5 | 2.4 | 1.4 | 0.0 | 9.2 | 7.0 | 4.6 | 0.0 |
| NVDA | 4.5 | 3.4 | 2.1 | 0.1 | 5.6 | 6.3 | 4.7 | 0.1 |
| MRVL | 4.5 | 2.1 | 1.3 | 0.0 | 10.0 | 6.7 | 4.6 | 0.0 |
| GOOG | 4.5 | 5.3 | 4.1 | 3.5 | 2.2 | 4.4 | 4.8 | 4.1 |
| FSLR | 4.5 | 3.5 | 2.7 | 0.6 | 3.9 | 4.6 | 4.7 | 0.7 |
| ETN | 4.5 | 4.1 | 2.4 | 2.0 | 5.3 | 7.0 | 4.7 | 2.3 |
| TSLA | 4.5 | 3.8 | 2.4 | 0.3 | 4.5 | 6.0 | 4.7 | 0.3 |
| AMZN | 4.5 | 5.2 | 4.2 | 5.8 | 2.1 | 4.2 | 4.8 | 6.7 |
| IBM | 4.5 | 3.7 | 5.1 | 2.5 | 1.0 | 1.6 | 4.8 | 3.0 |
| GEV | 4.5 | 3.4 | 2.2 | 1.8 | 5.9 | 6.4 | 4.7 | 2.1 |
| CEG | 4.5 | 3.7 | 2.6 | 1.2 | 4.3 | 5.3 | 4.7 | 1.4 |
| VST | 4.5 | 3.5 | 2.4 | 0.3 | 5.0 | 5.8 | 4.7 | 0.4 |
| DELL | 4.5 | 2.2 | 1.5 | 0.0 | 8.2 | 5.7 | 4.6 | 0.0 |
| TSM | 4.5 | 3.9 | 2.0 | 0.0 | 5.8 | 7.6 | 4.6 | 0.0 |
| BE | 4.5 | 1.7 | 1.0 | 0.0 | 12.5 | 6.6 | 4.6 | 0.0 |
| JPM | 4.5 | 7.6 | 6.4 | 8.2 | 1.2 | 3.9 | 4.9 | 9.5 |
| XOM | 4.5 | 6.4 | 0.0 | 17.9 | -0.6 | -1.0 | -0.0 | 20.9 |
| UNH | 4.5 | 5.0 | 6.8 | 3.4 | 0.5 | 1.4 | 4.8 | 4.0 |
| COST | 4.5 | 8.3 | 21.7 | 18.1 | -0.7 | -1.1 | 5.2 | 21.2 |
| TLT | 4.5 | 13.0 | 21.4 | 30.0 | 0.1 | 0.9 | 5.5 | 18.1 |
| GLD | 4.5 | 6.0 | 5.0 | 4.4 | 1.8 | 4.1 | 4.8 | 5.1 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 31.0% | 1.70 | 12.81 | 12.5% | BE |
| Inverse volatility | 20.3% | 2.04 | 16.76 | 7.6% | TSM |
| Risk parity | 14.6% | 2.37 | 20.96 | 5.5% | TLT |
| Minimum variance | 9.2% | 2.83 | 6.99 | 21.2% | COST |

Concentration warnings:

- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.73: they tend to fall together
- ETN and GEV have correlation 0.76: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-17):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +55.3% | +30.3% | 1.61 | -24.5% |
| Inverse volatility | +37.2% | +21.6% | 1.57 | -16.3% |
| Risk parity | +28.5% | +16.6% | 1.59 | -11.4% |
| Minimum variance | +10.6% | +10.3% | 1.04 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,136 stock-days (18 watchlist stocks, 2021-12-21 to 2026-12-17), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 835 | -5.3% | +0.32% | 50% |
| down 1-3% | 2933 | -1.7% | +0.04% | 51% |
| within 1% | 10968 | +0.0% | +0.02% | 51% |
| up 1-3% | 3417 | +1.7% | +0.10% | 52% |
| gap up 3%+ | 983 | +5.6% | -0.10% | 48% |

## 9. Deciding before the open vs at the previous close

From 2022-03-17 to 2026-12-16 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +42.3% a year (worst drawdown -35.9%) against +36.5% (-41.3%) for labels set at the previous close; the two agreed on 88% of stock-weeks. Sharpe ratio difference +0.12 (95% block-bootstrap CI [-0.06, +0.31]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +36.5% | 34.6% | 1.07 | -41.3% |
| Board on the pre-market price | +42.3% | 34.5% | 1.19 | -35.9% |
| Equal-weight watchlist | +43.6% | 35.7% | 1.19 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
