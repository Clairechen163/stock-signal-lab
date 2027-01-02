# stocklab report
Generated 2027-01-02 | data source: `yahoo` | history: 5 years | watchlist: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, SKHY, ETN, TSLA, SPCX, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE

> Educational research code, not investment advice. Past results do not predict future returns.

## 1. Decision board

Data as of the 2026-12-31 close. `*` = provisional (under 200 trading days of history).

| ticker | action | close | 1 day | 1 month | buy rank | sell warnings | pullback entry | breakout | stop | why |
|---|---|---|---|---|---|---|---|---|---|---|
| AMZN | BUY | 270.02 | -0.7% | +2.9% | 1/18 | 1/15 | 262.29 | 274.76 | 249.59 | buy rank 1/18; +7% vs 200-day average; distribution days |
| IBM | BUY | 279.22 | -2.2% | +13.3% | 4/18 | 2/15 | 277.31 | 286.76 | 261.66 | buy rank 4/18; +14% vs 200-day average; MACD bearish, distribution days |
| TSLA | BUY | 389.99 | +0.6% | -8.1% | 6/18 | 0/15 | 384.74 | 425.61 | 355.59 | buy rank 6/18; +3% vs 200-day average; no sell warnings |
| AMD | WATCH | 466.37 | -1.4% | +0.6% | 3/18 | 3/15 | 460.17 | 513.87 | 402.41 | +1% vs 200-day average; below 50-day, distribution days, 20%+ off high |
| SPCX | WATCH* | 152.34 | +0.9% | +10.8% | 5/18 | 2/10 | 146.52 | 155.46 | 133.28 | +7% vs 50-day average; distribution days, 20%+ off high (provisional: 140 days of history) |
| BE | AVOID | 205.54 | -2.3% | -9.5% | 8/18 | 5/15 |  |  |  | -10% vs 200-day average; below 200-day, death cross, 20%+ off high |
| DELL | REDUCE | 357.60 | -0.5% | +1.3% | 2/18 | 7/15 |  |  |  | -5% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| CEG | REDUCE | 267.20 | -1.4% | +5.4% | 7/18 | 6/15 |  |  |  | -1% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| VST | REDUCE | 138.68 | -2.7% | +6.0% | 11/18 | 6/15 |  |  |  | -5% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| GOOG | REDUCE | 277.68 | -0.3% | -6.3% | 12/18 | 7/15 |  |  |  | -16% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| GEV | REDUCE | 796.68 | -1.3% | -0.8% | 13/18 | 6/15 |  |  |  | -16% vs 200-day average; below 200-day, death cross, distribution days, 20%+ off high |
| MRVL | REDUCE | 155.54 | -1.5% | +1.2% | 14/18 | 7/15 |  |  |  | -22% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| FSLR | REDUCE | 147.05 | +0.3% | -5.5% | 16/18 | 7/15 |  |  |  | -27% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| ALAB | REDUCE | 193.04 | -1.0% | -14.7% | 18/18 | 7/15 |  |  |  | -28% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high |
| TSM | SELL | 339.09 | -0.7% | -10.1% | 9/18 | 9/15 |  |  |  | -15% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| ETN | SELL | 324.49 | -2.0% | -7.6% | 10/18 | 9/15 |  |  |  | -17% vs 200-day average; below 50-day, below 200-day, death cross, distribution days, 20%+ off high, below chandelier stop |
| NVDA | SELL | 134.85 | -1.3% | -13.8% | 15/18 | 9/15 |  |  |  | -31% vs 200-day average; below 50-day, below 200-day, death cross, 20%+ off high, volatility spike, below chandelier stop |
| SKHY | SELL* | 115.24 | -0.7% | -14.0% | 17/18 | 6/10 |  |  |  | -12% vs 50-day average; below 50-day, MACD bearish, distribution days, 20%+ off high, below chandelier stop (provisional: 122 days of history) |

![Board label each week](board_history.png)

**Trading the labels** (2022-03-29 to 2026-12-31): buy on BUY, exit on SELL, REDUCE or AVOID, reviewed weekly with next-day execution and 5 bp costs.

| strategy | CAGR | Volatility | Sharpe | Max drawdown | Time invested | Avg holdings |
|---|---|---|---|---|---|---|
| Board strategy | +33.3% | 34.3% | 1.01 | -47.9% | 99% | 6.7 |
| Equal-weight watchlist | +41.5% | 35.2% | 1.16 | -36.8% | 100% | 15.2 |
| SPY (buy & hold) | +11.6% | 17.4% | 0.72 | -21.3% |  |  |

Sharpe difference vs equal weight: -0.15, 95% block-bootstrap CI [-0.65, +0.37].

Forward 21-day return after each label, relative to the watchlist average on the same date (sampled every 21 days, t-test across dates):

| label | observations | dates | mean 21d excess return | hit rate | p_value |
|---|---|---|---|---|---|
| BUY | 245 | 53 | +1.3% | 60% | 0.16 |
| HOLD | 122 | 43 | -1.5% | 42% | 0.22 |
| WATCH | 175 | 50 | +1.4% | 44% | 0.43 |
| AVOID | 43 | 24 | -3.8% | 33% | 0.05 |
| REDUCE | 166 | 47 | -1.2% | 51% | 0.32 |
| SELL | 94 | 34 | +1.6% | 59% | 0.50 |

![Board strategy vs holding](board_equity.png)

## 2. Sell check, stock by stock

```
ALAB  REDUCE  (score 7/15, close 193.04 on 2026-12-31)
  RSI 44 | -60.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                268.77  (price is below, -28.2%)
    50-day SMA                 218.09  (price is below, -11.5%)
    Chandelier stop            192.52  (price is above, +0.3%)
```

```
AMD  WATCH  (score 3/15, close 466.37 on 2026-12-31)
  RSI 49 | -28.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    50-day SMA                 480.18  (price is below, -2.9%)
    200-day SMA                463.66  (price is above, +0.6%)
    Chandelier stop            429.00  (price is above, +8.7%)
```

```
NVDA  EXIT  (score 9/15, close 134.85 on 2026-12-31)
  RSI 43 | -43.5% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] 21-day volatility 1.5x+ its 1-year median (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                196.70  (price is below, -31.4%)
    50-day SMA                 160.82  (price is below, -16.1%)
    Chandelier stop            137.45  (price is below, -1.9%)
```

```
MRVL  REDUCE  (score 7/15, close 155.54 on 2026-12-31)
  RSI 46 | -50.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                198.17  (price is below, -21.5%)
    50-day SMA                 165.54  (price is below, -6.0%)
    Chandelier stop            147.23  (price is above, +5.6%)
```

```
GOOG  REDUCE  (score 7/15, close 277.68 on 2026-12-31)
  RSI 47 | -30.3% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                330.43  (price is below, -16.0%)
    50-day SMA                 284.73  (price is below, -2.5%)
    Chandelier stop            274.37  (price is above, +1.2%)
```

```
FSLR  REDUCE  (score 7/15, close 147.05 on 2026-12-31)
  RSI 44 | -53.8% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                202.39  (price is below, -27.3%)
    50-day SMA                 159.85  (price is below, -8.0%)
    Chandelier stop            138.01  (price is above, +6.5%)
```

```
SKHY  EXIT  (score 6/10, close 115.24 on 2026-12-31)
  RSI 41 | -42.0% from high since listing
  Only 122 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    50-day SMA                 130.49  (price is below, -11.7%)
    Chandelier stop            119.66  (price is below, -3.7%)
```

```
ETN  EXIT  (score 9/15, close 324.49 on 2026-12-31)
  RSI 44 | -29.2% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                390.20  (price is below, -16.8%)
    50-day SMA                 343.61  (price is below, -5.6%)
    Chandelier stop            329.73  (price is below, -1.6%)
```

```
TSLA  HOLD  (score 0/15, close 389.99 on 2026-12-31)
  RSI 54 | -13.7% from 52-week high
  Triggered: none
  Levels to watch:
    Chandelier stop            386.77  (price is above, +0.8%)
    50-day SMA                 384.74  (price is above, +1.4%)
    200-day SMA                378.75  (price is above, +3.0%)
```

```
SPCX  WATCH  (score 2/10, close 152.34 on 2026-12-31)
  RSI 58 | -27.9% from high since listing
  Only 140 trading days of history; not scored yet: below_sma200, death_cross, volatility_spike
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the high since listing (+1)
  Levels to watch:
    50-day SMA                 142.02  (price is above, +7.3%)
    Chandelier stop            140.04  (price is above, +8.8%)
```

```
AMZN  HOLD  (score 1/15, close 270.02 on 2026-12-31)
  RSI 58 | -4.9% from 52-week high
  Triggered:
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    50-day SMA                 258.90  (price is above, +4.3%)
    Chandelier stop            256.55  (price is above, +5.3%)
    200-day SMA                252.12  (price is above, +7.1%)
```

```
IBM  HOLD  (score 2/15, close 279.22 on 2026-12-31)
  RSI 58 | -14.0% from 52-week high
  Triggered:
    - [momentum] MACD line below its signal line (+1)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
  Levels to watch:
    Chandelier stop            266.85  (price is above, +4.6%)
    50-day SMA                 257.74  (price is above, +8.3%)
    200-day SMA                244.23  (price is above, +14.3%)
```

```
GEV  REDUCE  (score 6/15, close 796.68 on 2026-12-31)
  RSI 52 | -32.1% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                943.18  (price is below, -15.5%)
    50-day SMA                 794.92  (price is above, +0.2%)
    Chandelier stop            769.26  (price is above, +3.6%)
```

```
CEG  REDUCE  (score 6/15, close 267.20 on 2026-12-31)
  RSI 53 | -26.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                271.18  (price is below, -1.5%)
    50-day SMA                 258.22  (price is above, +3.5%)
    Chandelier stop            253.78  (price is above, +5.3%)
```

```
VST  REDUCE  (score 6/15, close 138.68 on 2026-12-31)
  RSI 51 | -22.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                146.67  (price is below, -5.5%)
    Chandelier stop            135.31  (price is above, +2.5%)
    50-day SMA                 133.79  (price is above, +3.7%)
```

```
DELL  REDUCE  (score 7/15, close 357.60 on 2026-12-31)
  RSI 52 | -39.1% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                375.28  (price is below, -4.7%)
    50-day SMA                 361.19  (price is below, -1.0%)
    Chandelier stop            321.99  (price is above, +11.1%)
```

```
TSM  EXIT  (score 9/15, close 339.09 on 2026-12-31)
  RSI 44 | -30.0% from 52-week high
  Triggered:
    - [trend] Close below the 50-day moving average (+1)
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [volume] 5+ distribution days in the last 25 sessions (institutional selling) (+1)
    - [risk] 20%+ below the 52-week high (+1)
    - [risk] Close below the chandelier stop (22-day high minus 3x ATR) (+2)
  Levels to watch:
    200-day SMA                399.86  (price is below, -15.2%)
    50-day SMA                 368.99  (price is below, -8.1%)
    Chandelier stop            340.78  (price is below, -0.5%)
```

```
BE  WATCH  (score 5/15, close 205.54 on 2026-12-31)
  RSI 52 | -40.6% from 52-week high
  Triggered:
    - [trend] Close below the 200-day moving average (+2)
    - [trend] 50-day average below the 200-day average (+2)
    - [risk] 20%+ below the 52-week high (+1)
  Levels to watch:
    200-day SMA                229.57  (price is below, -10.5%)
    50-day SMA                 196.25  (price is above, +4.7%)
    Chandelier stop            190.03  (price is above, +8.2%)
```

## 3. Which sell signals actually work? (event study)

Panel: 46 stocks, 5 years. Null hypothesis: returns after a signal look like returns on random days from the same stocks.

| rule | horizon | events | mean_after_signal | mean_random_days | difference | p_value | q_value | drop10_after_signal | drop10_base_rate | verdict |
|---|---|---|---|---|---|---|---|---|---|---|
| below_sma50 | 5d | 1095 | +0.56% | +0.72% | -0.16% | 0.217 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 21d | 1076 | +2.74% | +2.95% | -0.21% | 0.309 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma50 | 63d | 1024 | +8.48% | +9.68% | -1.20% | 0.062 | 1.000 | 38% | 36% | weak (not significant) |
| below_sma200 | 5d | 538 | +0.98% | +0.66% | +0.33% | 0.902 | 1.000 | 35% | 36% | no edge |
| below_sma200 | 21d | 528 | +2.66% | +2.68% | -0.02% | 0.486 | 1.000 | 35% | 36% | weak (not significant) |
| below_sma200 | 63d | 488 | +9.86% | +8.66% | +1.20% | 0.847 | 1.000 | 35% | 36% | no edge |
| death_cross | 5d | 164 | +2.06% | +0.71% | +1.35% | 0.995 | 1.000 | 29% | 36% | no edge |
| death_cross | 21d | 158 | +5.57% | +2.88% | +2.69% | 0.993 | 1.000 | 29% | 36% | no edge |
| death_cross | 63d | 143 | +16.00% | +9.21% | +6.79% | 0.997 | 1.000 | 29% | 36% | no edge |
| rsi_divergence | 5d | 504 | +0.45% | +0.79% | -0.34% | 0.103 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 21d | 503 | +3.11% | +3.27% | -0.16% | 0.385 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_divergence | 63d | 490 | +10.71% | +10.95% | -0.24% | 0.428 | 1.000 | 37% | 36% | weak (not significant) |
| rsi_rollover | 5d | 650 | +1.83% | +0.79% | +1.03% | 1.000 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 21d | 648 | +3.63% | +3.20% | +0.43% | 0.798 | 1.000 | 33% | 36% | no edge |
| rsi_rollover | 63d | 627 | +10.15% | +10.82% | -0.67% | 0.263 | 1.000 | 33% | 36% | weak (not significant) |
| macd_bearish | 5d | 1627 | +1.01% | +0.75% | +0.26% | 0.957 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 21d | 1603 | +3.58% | +3.09% | +0.49% | 0.931 | 1.000 | 35% | 36% | no edge |
| macd_bearish | 63d | 1527 | +10.80% | +10.21% | +0.59% | 0.810 | 1.000 | 35% | 36% | no edge |
| distribution_cluster | 5d | 1050 | +0.85% | +0.75% | +0.10% | 0.699 | 1.000 | 37% | 36% | no edge |
| distribution_cluster | 21d | 1042 | +2.26% | +3.11% | -0.84% | 0.020 | 0.676 | 37% | 36% | weak (not significant) |
| distribution_cluster | 63d | 999 | +9.46% | +10.32% | -0.86% | 0.149 | 1.000 | 37% | 36% | weak (not significant) |
| high_volume_breakdown | 5d | 763 | +1.34% | +0.72% | +0.62% | 0.997 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 21d | 757 | +3.57% | +2.94% | +0.63% | 0.905 | 1.000 | 35% | 36% | no edge |
| high_volume_breakdown | 63d | 680 | +12.20% | +9.56% | +2.64% | 0.992 | 1.000 | 35% | 36% | no edge |
| drawdown_20 | 5d | 410 | +2.21% | +0.88% | +1.33% | 1.000 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 21d | 404 | +3.91% | +3.69% | +0.22% | 0.617 | 1.000 | 48% | 36% | no edge |
| drawdown_20 | 63d | 381 | +13.95% | +12.22% | +1.74% | 0.853 | 1.000 | 48% | 36% | no edge |
| volatility_spike | 5d | 362 | +1.09% | +0.79% | +0.30% | 0.813 | 1.000 | 47% | 36% | no edge |
| volatility_spike | 21d | 358 | +2.94% | +3.24% | -0.30% | 0.343 | 1.000 | 47% | 36% | weak (not significant) |
| volatility_spike | 63d | 326 | +10.75% | +10.80% | -0.05% | 0.500 | 1.000 | 47% | 36% | weak (not significant) |
| chandelier_stop | 5d | 1361 | +1.07% | +0.75% | +0.32% | 0.973 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 21d | 1340 | +3.69% | +3.08% | +0.61% | 0.955 | 1.000 | 36% | 36% | no edge |
| chandelier_stop | 63d | 1273 | +11.60% | +10.16% | +1.44% | 0.973 | 1.000 | 36% | 36% | no edge |

**0 of 33 rule-by-horizon tests** show significantly weaker returns after the signal (q < 0.10).

![Sell signal event study](sell_event_study.png)

## 4. Strategy backtests

Not included: SKHY (only 122 trading days of history, needs 452); SPCX (only 140 trading days of history, needs 452).

### ALAB (2025-01-03 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +34.3% | +16.0% | -63.2% | +99.0% | 0.64 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -70.6% | -46.1% | -74.0% | +88.9% | -0.25 | 3 | 74% | -0.89 | [-1.78, -0.20] | 0.02 |
| Close > 50-day SMA | -6.9% | -3.5% | -66.4% | +67.9% | 0.29 | 11 | 49% | -0.36 | [-1.47, +0.67] | 0.48 |
| MACD > signal | +23.9% | +11.4% | -70.4% | +69.3% | 0.50 | 23 | 52% | -0.15 | [-1.31, +0.89] | 0.79 |
| RSI 30/70 | -1.0% | -0.5% | -50.3% | +47.9% | 0.22 | 1 | 22% | -0.42 | [-1.89, +0.93] | 0.56 |
| Trailing stop 20% | -29.3% | -16.0% | -69.1% | +69.9% | 0.10 | 10 | 54% | -0.54 | [-1.70, +0.45] | 0.30 |
| Volume breakout | +91.8% | +38.9% | -55.7% | +61.0% | 0.84 | 4 | 38% | +0.19 | [-0.91, +1.21] | 0.73 |

### AMD (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +714.5% | +65.0% | -63.0% | +59.6% | 1.14 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +337.2% | +42.2% | -39.1% | +51.4% | 0.94 | 1 | 68% | -0.20 | [-0.70, +0.28] | 0.45 |
| Close > 50-day SMA | +134.1% | +22.5% | -53.5% | +44.1% | 0.68 | 40 | 54% | -0.46 | [-1.04, +0.04] | 0.09 |
| MACD > signal | +269.9% | +36.7% | -42.4% | +42.4% | 0.95 | 41 | 52% | -0.19 | [-0.77, +0.36] | 0.52 |
| RSI 30/70 | +4.2% | +1.0% | -54.7% | +31.3% | 0.19 | 2 | 28% | -0.95 | [-1.89, -0.06] | 0.04 |
| Trailing stop 20% | +210.4% | +31.1% | -58.9% | +51.2% | 0.78 | 11 | 73% | -0.35 | [-0.84, +0.11] | 0.14 |
| Volume breakout | +161.9% | +25.9% | -36.9% | +37.2% | 0.80 | 11 | 38% | -0.33 | [-1.04, +0.30] | 0.34 |

### NVDA (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1024.3% | +78.2% | -50.1% | +52.0% | 1.37 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +488.9% | +52.7% | -47.5% | +46.6% | 1.14 | 2 | 85% | -0.23 | [-0.67, +0.16] | 0.29 |
| Close > 50-day SMA | +346.8% | +43.0% | -39.1% | +39.0% | 1.11 | 38 | 69% | -0.26 | [-0.93, +0.42] | 0.44 |
| MACD > signal | +107.6% | +19.1% | -54.7% | +34.3% | 0.68 | 41 | 51% | -0.69 | [-1.42, +0.09] | 0.07 |
| RSI 30/70 | -0.2% | -0.1% | -36.3% | +23.8% | 0.11 | 1 | 6% | -1.26 | [-2.20, -0.34] | 0.01 |
| Trailing stop 20% | +872.2% | +72.2% | -36.6% | +44.3% | 1.45 | 7 | 88% | +0.08 | [-0.36, +0.54] | 0.74 |
| Volume breakout | +211.5% | +31.2% | -19.8% | +26.3% | 1.16 | 7 | 31% | -0.21 | [-1.17, +0.59] | 0.63 |

### MRVL (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +313.6% | +40.4% | -61.3% | +68.5% | 0.83 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +43.5% | +9.0% | -65.2% | +59.4% | 0.44 | 3 | 70% | -0.39 | [-0.87, +0.01] | 0.07 |
| Close > 50-day SMA | +65.8% | +12.8% | -51.5% | +52.7% | 0.49 | 36 | 58% | -0.35 | [-0.96, +0.23] | 0.24 |
| MACD > signal | +178.3% | +27.7% | -62.5% | +50.7% | 0.73 | 42 | 52% | -0.10 | [-0.85, +0.59] | 0.76 |
| RSI 30/70 | +61.9% | +12.2% | -32.1% | +33.4% | 0.51 | 2 | 22% | -0.32 | [-1.16, +0.57] | 0.49 |
| Trailing stop 20% | +141.8% | +23.5% | -53.3% | +57.3% | 0.65 | 14 | 76% | -0.18 | [-0.72, +0.25] | 0.46 |
| Volume breakout | +76.0% | +14.5% | -46.2% | +42.0% | 0.53 | 11 | 36% | -0.31 | [-1.22, +0.49] | 0.48 |

### GOOG (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +179.6% | +27.8% | -35.0% | +31.9% | 0.93 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +151.5% | +24.6% | -29.4% | +25.9% | 0.98 | 2 | 76% | +0.05 | [-0.47, +0.59] | 0.83 |
| Close > 50-day SMA | +85.6% | +15.9% | -22.2% | +23.6% | 0.74 | 34 | 63% | -0.18 | [-0.85, +0.45] | 0.63 |
| MACD > signal | +20.4% | +4.5% | -28.3% | +22.2% | 0.31 | 44 | 51% | -0.62 | [-1.31, +0.08] | 0.08 |
| RSI 30/70 | +47.0% | +9.6% | -19.5% | +17.7% | 0.61 | 4 | 25% | -0.32 | [-1.28, +0.66] | 0.48 |
| Trailing stop 20% | +63.6% | +12.5% | -40.4% | +29.2% | 0.55 | 6 | 89% | -0.38 | [-0.81, +0.01] | 0.07 |
| Volume breakout | +105.6% | +18.8% | -17.4% | +19.4% | 0.98 | 8 | 46% | +0.05 | [-0.79, +0.80] | 0.88 |

### FSLR (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +22.3% | +4.9% | -60.0% | +55.3% | 0.36 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +17.0% | +3.8% | -51.1% | +41.1% | 0.29 | 4 | 56% | -0.07 | [-0.76, +0.48] | 0.80 |
| Close > 50-day SMA | +40.6% | +8.5% | -46.8% | +39.7% | 0.40 | 28 | 47% | +0.04 | [-0.55, +0.58] | 0.89 |
| MACD > signal | -61.2% | -20.2% | -74.1% | +41.0% | -0.35 | 48 | 51% | -0.71 | [-1.37, -0.09] | 0.03 |
| RSI 30/70 | +25.8% | +5.6% | -42.8% | +31.4% | 0.32 | 2 | 30% | -0.03 | [-0.99, +0.73] | 0.94 |
| Trailing stop 20% | +4.8% | +1.1% | -57.9% | +44.8% | 0.25 | 12 | 66% | -0.11 | [-0.66, +0.39] | 0.67 |
| Volume breakout | -18.0% | -4.6% | -53.8% | +31.5% | 0.01 | 13 | 35% | -0.35 | [-1.19, +0.44] | 0.40 |

### ETN (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +147.7% | +24.2% | -34.5% | +34.7% | 0.80 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +47.6% | +9.7% | -38.7% | +30.7% | 0.46 | 3 | 84% | -0.34 | [-0.77, +0.04] | 0.09 |
| Close > 50-day SMA | +46.1% | +9.5% | -37.5% | +24.3% | 0.50 | 42 | 64% | -0.30 | [-0.91, +0.31] | 0.34 |
| MACD > signal | +25.6% | +5.6% | -31.8% | +22.7% | 0.35 | 48 | 51% | -0.44 | [-1.12, +0.31] | 0.23 |
| RSI 30/70 | +15.7% | +3.6% | -18.6% | +11.5% | 0.36 | 1 | 5% | -0.44 | [-1.39, +0.75] | 0.37 |
| Trailing stop 20% | +182.5% | +28.2% | -23.6% | +30.4% | 0.97 | 2 | 91% | +0.17 | [-0.07, +0.45] | 0.21 |
| Volume breakout | +21.6% | +4.8% | -29.3% | +18.1% | 0.35 | 10 | 38% | -0.45 | [-1.28, +0.33] | 0.30 |

### TSLA (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +75.5% | +14.4% | -53.8% | +58.3% | 0.52 | 0 | 100% |  |  |  |
| 50/200 SMA cross | -30.1% | -8.2% | -62.9% | +40.7% | -0.01 | 4 | 49% | -0.53 | [-1.37, +0.25] | 0.20 |
| Close > 50-day SMA | +38.4% | +8.1% | -41.1% | +38.9% | 0.39 | 43 | 53% | -0.13 | [-0.88, +0.63] | 0.77 |
| MACD > signal | +341.7% | +42.6% | -40.7% | +41.1% | 1.07 | 42 | 51% | +0.54 | [-0.09, +1.23] | 0.12 |
| RSI 30/70 | +90.1% | +16.6% | -48.5% | +40.6% | 0.58 | 4 | 44% | +0.06 | [-0.65, +0.79] | 0.86 |
| Trailing stop 20% | +36.9% | +7.8% | -47.9% | +46.2% | 0.39 | 11 | 73% | -0.13 | [-0.71, +0.51] | 0.67 |
| Volume breakout | +40.5% | +8.5% | -35.4% | +25.7% | 0.44 | 9 | 18% | -0.08 | [-1.07, +0.93] | 0.86 |

### AMZN (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +134.5% | +22.6% | -32.2% | +33.7% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +38.8% | +8.2% | -41.4% | +28.4% | 0.42 | 2 | 77% | -0.35 | [-1.01, +0.23] | 0.24 |
| Close > 50-day SMA | +20.3% | +4.5% | -47.1% | +23.4% | 0.30 | 37 | 64% | -0.47 | [-1.20, +0.24] | 0.21 |
| MACD > signal | +0.2% | +0.1% | -27.4% | +23.0% | 0.12 | 51 | 51% | -0.65 | [-1.34, +0.05] | 0.07 |
| RSI 30/70 | +94.0% | +17.1% | -22.0% | +21.6% | 0.84 | 4 | 33% | +0.07 | [-0.70, +0.82] | 0.87 |
| Trailing stop 20% | +88.9% | +16.4% | -29.6% | +30.1% | 0.65 | 3 | 88% | -0.12 | [-0.46, +0.22] | 0.48 |
| Volume breakout | +2.2% | +0.5% | -38.8% | +19.2% | 0.12 | 12 | 47% | -0.65 | [-1.54, +0.19] | 0.14 |

### IBM (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +164.3% | +26.1% | -37.5% | +32.0% | 0.89 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +72.0% | +13.8% | -28.7% | +22.8% | 0.68 | 2 | 72% | -0.21 | [-0.92, +0.48] | 0.55 |
| Close > 50-day SMA | +64.6% | +12.6% | -43.2% | +26.1% | 0.59 | 28 | 62% | -0.30 | [-0.77, +0.25] | 0.27 |
| MACD > signal | +147.7% | +24.2% | -43.1% | +24.7% | 1.01 | 29 | 52% | +0.12 | [-0.45, +0.82] | 0.73 |
| RSI 30/70 | +142.2% | +23.5% | -16.5% | +16.8% | 1.34 | 7 | 33% | +0.45 | [-0.58, +1.36] | 0.37 |
| Trailing stop 20% | +100.6% | +18.1% | -45.9% | +30.8% | 0.70 | 3 | 92% | -0.19 | [-0.40, +0.03] | 0.09 |
| Volume breakout | +59.6% | +11.8% | -31.5% | +17.7% | 0.72 | 11 | 42% | -0.17 | [-1.08, +0.80] | 0.72 |

### GEV (2025-01-13 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +109.2% | +45.6% | -41.7% | +56.5% | 0.95 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +133.0% | +53.8% | -38.3% | +52.9% | 1.08 | 1 | 91% | +0.13 | [-0.17, +0.49] | 0.42 |
| Close > 50-day SMA | +73.5% | +32.4% | -34.8% | +42.4% | 0.88 | 16 | 60% | -0.07 | [-0.70, +0.57] | 0.81 |
| MACD > signal | +35.4% | +16.7% | -39.6% | +41.6% | 0.58 | 18 | 48% | -0.37 | [-1.24, +0.45] | 0.40 |
| RSI 30/70 | +24.0% | +11.6% | -41.7% | +37.3% | 0.48 | 1 | 36% | -0.47 | [-1.57, +0.63] | 0.38 |
| Trailing stop 20% | +39.6% | +18.5% | -47.6% | +48.4% | 0.60 | 5 | 83% | -0.35 | [-0.93, +0.20] | 0.21 |
| Volume breakout | +24.5% | +11.8% | -24.6% | +32.3% | 0.51 | 3 | 33% | -0.44 | [-1.71, +0.69] | 0.45 |

### CEG (2022-11-02 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +192.1% | +29.5% | -50.7% | +49.4% | 0.77 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +96.8% | +17.8% | -50.7% | +42.8% | 0.59 | 3 | 70% | -0.18 | [-0.66, +0.24] | 0.45 |
| Close > 50-day SMA | +122.7% | +21.3% | -45.0% | +36.8% | 0.71 | 49 | 56% | -0.06 | [-0.58, +0.50] | 0.82 |
| MACD > signal | +14.9% | +3.4% | -48.1% | +36.8% | 0.27 | 43 | 49% | -0.50 | [-1.11, +0.13] | 0.12 |
| RSI 30/70 | +97.9% | +17.9% | -31.6% | +33.1% | 0.66 | 3 | 39% | -0.11 | [-0.82, +0.66] | 0.77 |
| Trailing stop 20% | +89.8% | +16.7% | -58.4% | +44.1% | 0.57 | 9 | 84% | -0.20 | [-0.61, +0.20] | 0.34 |
| Volume breakout | +77.0% | +14.8% | -33.4% | +30.2% | 0.61 | 9 | 38% | -0.16 | [-0.83, +0.53] | 0.66 |

### VST (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +561.3% | +57.0% | -48.8% | +52.4% | 1.13 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +480.9% | +52.2% | -48.8% | +43.5% | 1.19 | 3 | 65% | +0.06 | [-0.29, +0.49] | 0.74 |
| Close > 50-day SMA | +43.7% | +9.0% | -69.5% | +38.0% | 0.42 | 44 | 63% | -0.70 | [-1.36, -0.06] | 0.03 |
| MACD > signal | +82.6% | +15.5% | -49.9% | +37.7% | 0.58 | 47 | 52% | -0.55 | [-1.17, +0.18] | 0.09 |
| RSI 30/70 | +164.3% | +26.1% | -27.3% | +25.2% | 1.04 | 2 | 13% | -0.08 | [-0.99, +0.73] | 0.87 |
| Trailing stop 20% | +226.9% | +32.7% | -57.8% | +44.2% | 0.87 | 9 | 85% | -0.26 | [-0.77, +0.17] | 0.30 |
| Volume breakout | +253.9% | +35.2% | -31.5% | +31.5% | 1.12 | 9 | 44% | -0.00 | [-0.76, +0.84] | 0.99 |

### DELL (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1014.9% | +77.9% | -59.6% | +60.3% | 1.25 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +441.7% | +49.7% | -52.7% | +53.7% | 1.01 | 4 | 71% | -0.24 | [-0.65, +0.18] | 0.27 |
| Close > 50-day SMA | +1323.7% | +88.6% | -27.5% | +49.3% | 1.52 | 22 | 67% | +0.27 | [-0.23, +0.78] | 0.30 |
| MACD > signal | +192.8% | +29.3% | -57.7% | +44.2% | 0.79 | 45 | 53% | -0.46 | [-1.14, +0.23] | 0.20 |
| RSI 30/70 | +154.9% | +25.0% | -25.6% | +29.5% | 0.90 | 4 | 19% | -0.35 | [-1.27, +0.55] | 0.42 |
| Trailing stop 20% | +1065.9% | +79.8% | -55.9% | +51.0% | 1.39 | 7 | 79% | +0.14 | [-0.26, +0.60] | 0.52 |
| Volume breakout | +378.1% | +45.3% | -37.8% | +43.2% | 1.07 | 11 | 45% | -0.18 | [-0.83, +0.42] | 0.60 |

### TSM (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +467.2% | +51.4% | -36.8% | +40.4% | 1.23 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +127.8% | +21.7% | -36.8% | +37.5% | 0.71 | 3 | 83% | -0.52 | [-1.00, -0.13] | 0.02 |
| Close > 50-day SMA | +190.3% | +29.0% | -28.8% | +31.6% | 0.96 | 37 | 68% | -0.26 | [-0.80, +0.24] | 0.31 |
| MACD > signal | +118.5% | +20.5% | -32.6% | +28.6% | 0.79 | 45 | 50% | -0.43 | [-1.12, +0.17] | 0.20 |
| RSI 30/70 | +48.7% | +9.9% | -23.0% | +19.4% | 0.58 | 3 | 14% | -0.64 | [-1.51, +0.20] | 0.15 |
| Trailing stop 20% | +369.9% | +44.7% | -30.6% | +36.6% | 1.19 | 5 | 90% | -0.03 | [-0.41, +0.35] | 0.85 |
| Volume breakout | +77.0% | +14.6% | -26.8% | +26.4% | 0.65 | 11 | 46% | -0.58 | [-1.32, +0.13] | 0.11 |

### BE (2022-10-18 to 2026-12-31)

| strategy | Total return | CAGR | Max drawdown | Volatility | Sharpe | Round trips | Time in market | Sharpe vs B&H | 95% CI | p-value |
|---|---|---|---|---|---|---|---|---|---|---|
| Buy & Hold | +1142.8% | +82.6% | -66.5% | +91.7% | 1.10 | 0 | 100% |  |  |  |
| 50/200 SMA cross | +536.3% | +55.6% | -67.6% | +76.2% | 0.96 | 5 | 61% | -0.14 | [-0.73, +0.39] | 0.64 |
| Close > 50-day SMA | +356.4% | +43.7% | -49.4% | +69.6% | 0.85 | 31 | 51% | -0.25 | [-0.83, +0.24] | 0.38 |
| MACD > signal | +114.0% | +19.9% | -60.0% | +66.4% | 0.59 | 43 | 52% | -0.51 | [-1.26, +0.10] | 0.14 |
| RSI 30/70 | +133.3% | +22.4% | -51.5% | +42.6% | 0.68 | 4 | 38% | -0.41 | [-1.33, +0.46] | 0.38 |
| Trailing stop 20% | +201.7% | +30.2% | -60.6% | +74.9% | 0.71 | 19 | 62% | -0.39 | [-0.92, +0.10] | 0.13 |
| Volume breakout | +224.4% | +32.5% | -58.1% | +61.2% | 0.74 | 12 | 30% | -0.35 | [-1.21, +0.33] | 0.36 |

![Strategy equity curves](backtest_equity.png)

## 5. Next-day forecasts

Not included: SKHY (only 122 trading days of history, needs 452); SPCX (only 140 trading days of history, needs 452).

### ALAB

Walk-forward test on 247 unseen days (2026-01-07 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.514 | 0.514 | 0.526 | 0.467 | 0.25 | 0.673 | 0.673 |
| Logistic regression | 0.49 | 0.514 | 0.796 | 0.494 | 0.258 | 0.21 | 0.673 |
| Gradient boosting | 0.494 | 0.514 | 0.758 | 0.481 | 0.278 | 0.57 | 0.673 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 666.3 | 0.0 |  |  |
| Ridge regression | 677.9 | -0.0353 | 0.474 | 0.866 |
| Gradient boosting | 696.3 | -0.0923 | 0.462 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.4%
  P(up) | Gradient boosting        71.2%
  P(up) | historical base rate     51.5%
  expected return (ridge)          +2.15%
  80% range low                    -5.55%
  80% range high                   +10.48%
  daily volatility                 +6.11%
```

Best out-of-sample AUC **0.494**; smallest p-value against a naive baseline 0.758, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ALAB feature effects](forecast_ALAB.png)

### AMD

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.525 | 0.711 | 0.485 | 0.25 | 0.991 | 1.065 |
| Logistic regression | 0.489 | 0.525 | 0.96 | 0.477 | 0.259 | 0.504 | 1.065 |
| Gradient boosting | 0.513 | 0.525 | 0.739 | 0.502 | 0.265 | 0.893 | 1.065 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 424.6 | 0.0 |  |  |
| Ridge regression | 428.9 | -0.0203 | 0.485 | 0.83 |
| Gradient boosting | 434.5 | -0.0473 | 0.476 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.1%
  P(up) | Gradient boosting        41.2%
  P(up) | historical base rate     51.7%
  expected return (ridge)          +0.60%
  80% range low                    -5.61%
  80% range high                   +7.22%
  daily volatility                 +4.97%
```

Best out-of-sample AUC **0.502**; smallest p-value against a naive baseline 0.739, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMD feature effects](forecast_AMD.png)

### NVDA

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.507 | 0.507 | 0.517 | 0.512 | 0.252 | 0.195 | 0.196 |
| Logistic regression | 0.5 | 0.507 | 0.649 | 0.511 | 0.26 | 0.227 | 0.196 |
| Gradient boosting | 0.498 | 0.507 | 0.681 | 0.48 | 0.273 | 0.283 | 0.196 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 316.2 | 0.0 |  |  |
| Ridge regression | 320.5 | -0.0276 | 0.493 | 0.776 |
| Gradient boosting | 324.2 | -0.0512 | 0.511 | 0.822 |

Forecast for the next session:

```
  P(up) | Logistic regression      52.8%
  P(up) | Gradient boosting        46.8%
  P(up) | historical base rate     53.5%
  expected return (ridge)          +0.18%
  80% range low                    -5.08%
  80% range high                   +5.73%
  daily volatility                 +4.21%
```

Best out-of-sample AUC **0.511**; smallest p-value against a naive baseline 0.649, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![NVDA feature effects](forecast_NVDA.png)

### MRVL

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.533 | 0.533 | 0.517 | 0.464 | 0.249 | 0.767 | 0.768 |
| Logistic regression | 0.542 | 0.533 | 0.351 | 0.551 | 0.252 | 1.115 | 0.768 |
| Gradient boosting | 0.54 | 0.533 | 0.383 | 0.548 | 0.261 | 0.719 | 0.768 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 497.3 | 0.0 |  |  |
| Ridge regression | 500.3 | -0.0123 | 0.558 | 0.753 |
| Gradient boosting | 509.2 | -0.0487 | 0.476 | 0.992 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.7%
  P(up) | Gradient boosting        61.7%
  P(up) | historical base rate     52.7%
  expected return (ridge)          +1.34%
  80% range low                    -4.08%
  80% range high                   +7.06%
  daily volatility                 +4.29%
```

Best out-of-sample AUC **0.551**; smallest p-value against a naive baseline 0.351, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![MRVL feature effects](forecast_MRVL.png)

### GOOG

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.514 | 0.251 | 0.891 | 0.892 |
| Logistic regression | 0.549 | 0.505 | 0.022 | 0.54 | 0.253 | 0.382 | 0.892 |
| Gradient boosting | 0.535 | 0.505 | 0.093 | 0.539 | 0.261 | 0.507 | 0.892 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 207.5 | 0.0 |  |  |
| Ridge regression | 210.1 | -0.0248 | 0.505 | 0.972 |
| Gradient boosting | 213.4 | -0.0576 | 0.511 | 0.996 |

Forecast for the next session:

```
  P(up) | Logistic regression      58.6%
  P(up) | Gradient boosting        56.4%
  P(up) | historical base rate     52.8%
  expected return (ridge)          +0.33%
  80% range low                    -2.09%
  80% range high                   +2.81%
  daily volatility                 +1.90%
```

Best out-of-sample AUC **0.540**; smallest p-value against a naive baseline 0.022, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GOOG feature effects](forecast_GOOG.png)

### FSLR

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.461 | 0.25 |  | 0.055 |
| Logistic regression | 0.536 | 0.513 | 0.143 | 0.545 | 0.25 | 0.009 | 0.055 |
| Gradient boosting | 0.511 | 0.513 | 0.551 | 0.54 | 0.259 | -0.285 | 0.055 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 360.8 | 0.0 |  |  |
| Ridge regression | 361.5 | -0.0038 | 0.515 | 0.61 |
| Gradient boosting | 368.5 | -0.0427 | 0.524 | 0.979 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.3%
  P(up) | Gradient boosting        38.4%
  P(up) | historical base rate     48.9%
  expected return (ridge)          -0.48%
  80% range low                    -3.25%
  80% range high                   +2.37%
  daily volatility                 +2.20%
```

Best out-of-sample AUC **0.545**; smallest p-value against a naive baseline 0.143, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![FSLR feature effects](forecast_FSLR.png)

### ETN

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.47 | 0.251 | 0.157 | 0.158 |
| Logistic regression | 0.518 | 0.518 | 0.517 | 0.523 | 0.256 | 0.329 | 0.158 |
| Gradient boosting | 0.531 | 0.518 | 0.29 | 0.541 | 0.258 | 0.34 | 0.158 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 256.3 | 0.0 |  |  |
| Ridge regression | 258.1 | -0.0142 | 0.515 | 0.759 |
| Gradient boosting | 263.5 | -0.0569 | 0.489 | 0.983 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.1%
  P(up) | Gradient boosting        55.0%
  P(up) | historical base rate     54.1%
  expected return (ridge)          +0.68%
  80% range low                    -2.50%
  80% range high                   +3.97%
  daily volatility                 +2.51%
```

Best out-of-sample AUC **0.541**; smallest p-value against a naive baseline 0.290, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![ETN feature effects](forecast_ETN.png)

### TSLA

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.504 | 0.504 | 0.517 | 0.453 | 0.25 | 0.739 | 0.739 |
| Logistic regression | 0.493 | 0.504 | 0.71 | 0.488 | 0.256 | 0.626 | 0.739 |
| Gradient boosting | 0.522 | 0.504 | 0.209 | 0.543 | 0.259 | 0.637 | 0.739 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 371.9 | 0.0 |  |  |
| Ridge regression | 378.7 | -0.0369 | 0.505 | 0.992 |
| Gradient boosting | 384.6 | -0.0695 | 0.507 | 0.994 |

Forecast for the next session:

```
  P(up) | Logistic regression      50.8%
  P(up) | Gradient boosting        48.0%
  P(up) | historical base rate     50.9%
  expected return (ridge)          +0.44%
  80% range low                    -3.56%
  80% range high                   +4.60%
  daily volatility                 +3.17%
```

Best out-of-sample AUC **0.543**; smallest p-value against a naive baseline 0.209, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSLA feature effects](forecast_TSLA.png)

### AMZN

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.513 | 0.513 | 0.517 | 0.469 | 0.25 | 0.644 | 0.644 |
| Logistic regression | 0.52 | 0.513 | 0.383 | 0.547 | 0.251 | 0.596 | 0.644 |
| Gradient boosting | 0.52 | 0.513 | 0.383 | 0.53 | 0.262 | 0.354 | 0.644 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 214.9 | 0.0 |  |  |
| Ridge regression | 217.6 | -0.0249 | 0.533 | 0.935 |
| Gradient boosting | 226.0 | -0.1058 | 0.505 | 1.0 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.7%
  P(up) | Gradient boosting        42.4%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.23%
  80% range low                    -1.61%
  80% range high                   +2.10%
  daily volatility                 +1.44%
```

Best out-of-sample AUC **0.547**; smallest p-value against a naive baseline 0.383, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![AMZN feature effects](forecast_AMZN.png)

### IBM

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.538 | 0.538 | 0.517 | 0.483 | 0.249 | 0.488 | 0.488 |
| Logistic regression | 0.553 | 0.538 | 0.261 | 0.502 | 0.253 | 0.872 | 0.488 |
| Gradient boosting | 0.507 | 0.538 | 0.933 | 0.517 | 0.263 | 0.316 | 0.488 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 259.8 | 0.0 |  |  |
| Ridge regression | 262.4 | -0.0194 | 0.545 | 0.923 |
| Gradient boosting | 264.1 | -0.0331 | 0.52 | 0.952 |

Forecast for the next session:

```
  P(up) | Logistic regression      46.0%
  P(up) | Gradient boosting        38.1%
  P(up) | historical base rate     55.2%
  expected return (ridge)          -0.28%
  80% range low                    -3.67%
  80% range high                   +3.22%
  daily volatility                 +2.69%
```

Best out-of-sample AUC **0.517**; smallest p-value against a naive baseline 0.261, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![IBM feature effects](forecast_IBM.png)

### GEV

Walk-forward test on 242 unseen days (2026-01-14 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.533 | 0.533 | 0.526 | 0.468 | 0.249 | 0.68 | 0.68 |
| Logistic regression | 0.496 | 0.533 | 0.889 | 0.5 | 0.26 | 0.334 | 0.68 |
| Gradient boosting | 0.529 | 0.533 | 0.577 | 0.53 | 0.269 | 1.04 | 0.68 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 345.7 | 0.0 |  |  |
| Ridge regression | 355.6 | -0.0582 | 0.529 | 0.909 |
| Gradient boosting | 361.9 | -0.096 | 0.521 | 0.961 |

Forecast for the next session:

```
  P(up) | Logistic regression      65.3%
  P(up) | Gradient boosting        67.3%
  P(up) | historical base rate     54.3%
  expected return (ridge)          +0.72%
  80% range low                    -3.97%
  80% range high                   +5.63%
  daily volatility                 +3.72%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.577, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![GEV feature effects](forecast_GEV.png)

### CEG

Walk-forward test on 539 unseen days (2024-11-05 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.503 | 0.503 | 0.517 | 0.493 | 0.251 | 0.4 | 0.4 |
| Logistic regression | 0.471 | 0.503 | 0.934 | 0.493 | 0.26 | -0.043 | 0.4 |
| Gradient boosting | 0.481 | 0.503 | 0.859 | 0.475 | 0.274 | -0.021 | 0.4 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 350.3 | 0.0 |  |  |
| Ridge regression | 358.2 | -0.0453 | 0.473 | 0.986 |
| Gradient boosting | 359.6 | -0.0532 | 0.508 | 0.978 |

Forecast for the next session:

```
  P(up) | Logistic regression      57.1%
  P(up) | Gradient boosting        46.0%
  P(up) | historical base rate     52.0%
  expected return (ridge)          +0.22%
  80% range low                    -3.58%
  80% range high                   +4.18%
  daily volatility                 +3.02%
```

Best out-of-sample AUC **0.493**; smallest p-value against a naive baseline 0.859, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![CEG feature effects](forecast_CEG.png)

### VST

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.505 | 0.505 | 0.517 | 0.479 | 0.252 | 0.364 | 0.364 |
| Logistic regression | 0.482 | 0.505 | 0.875 | 0.489 | 0.259 | 0.893 | 0.364 |
| Gradient boosting | 0.533 | 0.505 | 0.108 | 0.53 | 0.265 | 0.826 | 0.364 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 385.1 | 0.0 |  |  |
| Ridge regression | 387.8 | -0.0143 | 0.495 | 0.744 |
| Gradient boosting | 398.5 | -0.0707 | 0.489 | 0.991 |

Forecast for the next session:

```
  P(up) | Logistic regression      56.0%
  P(up) | Gradient boosting        55.4%
  P(up) | historical base rate     52.9%
  expected return (ridge)          +0.62%
  80% range low                    -3.02%
  80% range high                   +4.40%
  daily volatility                 +2.88%
```

Best out-of-sample AUC **0.530**; smallest p-value against a naive baseline 0.108, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![VST feature effects](forecast_VST.png)

### DELL

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.515 | 0.515 | 0.517 | 0.454 | 0.25 | 1.049 | 1.049 |
| Logistic regression | 0.487 | 0.515 | 0.907 | 0.503 | 0.256 | -0.095 | 1.049 |
| Gradient boosting | 0.498 | 0.515 | 0.791 | 0.5 | 0.269 | 0.142 | 1.049 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 431.2 | 0.0 |  |  |
| Ridge regression | 437.2 | -0.0281 | 0.491 | 0.971 |
| Gradient boosting | 446.5 | -0.0723 | 0.516 | 0.999 |

Forecast for the next session:

```
  P(up) | Logistic regression      51.1%
  P(up) | Gradient boosting        50.4%
  P(up) | historical base rate     52.1%
  expected return (ridge)          +0.48%
  80% range low                    -5.21%
  80% range high                   +6.50%
  daily volatility                 +4.54%
```

Best out-of-sample AUC **0.503**; smallest p-value against a naive baseline 0.791, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![DELL feature effects](forecast_DELL.png)

### TSM

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.518 | 0.518 | 0.517 | 0.461 | 0.25 | 0.791 | 0.792 |
| Logistic regression | 0.529 | 0.518 | 0.32 | 0.523 | 0.252 | 0.897 | 0.792 |
| Gradient boosting | 0.511 | 0.518 | 0.65 | 0.531 | 0.259 | 0.904 | 0.792 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 274.5 | 0.0 |  |  |
| Ridge regression | 274.6 | -0.0012 | 0.513 | 0.517 |
| Gradient boosting | 282.7 | -0.0609 | 0.5 | 0.987 |

Forecast for the next session:

```
  P(up) | Logistic regression      53.9%
  P(up) | Gradient boosting        44.8%
  P(up) | historical base rate     51.6%
  expected return (ridge)          +0.72%
  80% range low                    -3.02%
  80% range high                   +4.60%
  daily volatility                 +2.95%
```

Best out-of-sample AUC **0.531**; smallest p-value against a naive baseline 0.320, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![TSM feature effects](forecast_TSM.png)

### BE

Walk-forward test on 550 unseen days (2024-10-21 to 2026-12-30).

| model | accuracy | always-majority accuracy | p (beats majority) | AUC | Brier | strategy Sharpe | buy & hold Sharpe |
|---|---|---|---|---|---|---|---|
| Majority class (baseline) | 0.473 | 0.518 | 0.985 | 0.464 | 0.251 | -0.172 | 1.789 |
| Logistic regression | 0.478 | 0.518 | 0.973 | 0.468 | 0.266 | 1.016 | 1.789 |
| Gradient boosting | 0.513 | 0.518 | 0.618 | 0.486 | 0.268 | 1.338 | 1.789 |

| model | RMSE (bps) | R2 out-of-sample vs zero | direction hit rate | DM p (beats zero) |
|---|---|---|---|---|
| Zero / random walk (baseline) | 672.3 | 0.0 |  |  |
| Ridge regression | 688.5 | -0.0487 | 0.48 | 0.997 |
| Gradient boosting | 688.6 | -0.0491 | 0.471 | 0.997 |

Forecast for the next session:

```
  P(up) | Logistic regression      48.3%
  P(up) | Gradient boosting        58.9%
  P(up) | historical base rate     49.5%
  expected return (ridge)          +0.02%
  80% range low                    -5.55%
  80% range high                   +5.93%
  daily volatility                 +4.48%
```

Best out-of-sample AUC **0.486**; smallest p-value against a naive baseline 0.618, before correcting for the four models tested here and the other stocks (the corrected count is in the summary).

![BE feature effects](forecast_BE.png)

## 6. Stock screen and entry plans

| ticker | rank | score | passes_filters | close | momentum_12_1 | momentum_6m | volatility | off_52w_high | forward_pe | pullback_entry | breakout_trigger | stop | stop_% | shares | position_$ | max_loss_$ | filter_notes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V | 1 | +0.74 | True | 434.24 | +21.1% | +20.4% | +22.9% | -2.9% | 25.3 | 433.97 | 448.3 | 419.78 | -3.3% | 23 | 9981.0 | 326.0 |  |
| KO | 2 | +0.70 | True | 93.24 | +37.5% | +12.1% | +17.5% | -5.8% | 26.4 | 91.92 | 97.24 | 89.27 | -2.9% | 108 | 9927.0 | 286.0 |  |
| XOM | 3 | +0.66 | True | 163.73 | +37.5% | +21.0% | +27.6% | -12.0% | 13.4 | 157.92 | 164.06 | 152.05 | -3.7% | 63 | 9949.0 | 369.0 |  |
| LLY | 4 | +0.62 | True | 1326.73 | +28.3% | +9.6% | +29.4% | -8.1% | 26.1 | 1297.82 | 1431.4 | 1239.99 | -4.5% | 7 | 9085.0 | 405.0 |  |
| PG | 5 | +0.61 | True | 172.63 | +22.9% | +15.6% | +19.5% | -2.5% | 23.2 | 169.92 | 177.43 | 165.25 | -2.7% | 58 | 9855.0 | 271.0 |  |
| AAPL | 6 | +0.56 | True | 337.33 | +29.1% | +9.5% | +21.3% | -5.9% | 31.9 | 331.16 | 354.76 | 318.83 | -3.7% | 30 | 9935.0 | 370.0 |  |
| AMD | 7 | +0.53 | True | 466.37 | +115.3% | -9.9% | +96.4% | -28.2% | 26.4 | 460.17 | 513.87 | 402.41 | -12.6% | 17 | 7823.0 | 982.0 |  |
| COST | 8 | +0.48 | True | 1051.37 | +28.7% | +13.9% | +19.3% | -4.9% | 41.9 | 1043.66 | 1107.25 | 1012.97 | -2.9% | 9 | 9393.0 | 276.0 |  |
| JNJ | 9 | +0.40 | True | 257.09 | +31.2% | -1.3% | +25.3% | -9.6% | 22.9 | 252.53 | 268.83 | 243.4 | -3.6% | 39 | 9849.0 | 356.0 |  |
| AMT | 10 | +0.39 | True | 195.84 | +6.2% | +20.3% | +30.2% | -3.3% | 28.0 | 192.91 | 202.96 | 185.88 | -3.6% | 51 | 9839.0 | 359.0 |  |
| MSFT | 11 | +0.35 | True | 457.31 | -1.7% | +17.6% | +32.2% | -17.6% | 18.9 | 452.28 | 477.83 | 428.1 | -5.3% | 22 | 9950.0 | 532.0 |  |
| LIN | 12 | +0.28 | True | 499.12 | +23.5% | -8.1% | +18.1% | -8.1% | 25.5 | 491.6 | 529.98 | 476.55 | -3.1% | 20 | 9832.0 | 301.0 |  |
| AMZN | 13 | +0.27 | True | 270.02 | +12.9% | +11.3% | +35.4% | -4.9% | 24.7 | 262.29 | 274.76 | 249.59 | -4.8% | 38 | 9967.0 | 483.0 |  |
| AVGO | 14 | +0.06 | True | 386.85 | -1.7% | +7.7% | +63.6% | -19.2% | 12.6 | 363.7 | 404.93 | 332.64 | -8.5% | 27 | 9820.0 | 839.0 |  |
| GE | 15 | -0.02 | True | 340.96 | +8.5% | -9.3% | +35.5% | -10.3% | 36.5 | 327.7 | 360.37 | 309.79 | -5.5% | 30 | 9831.0 | 537.0 |  |

## 7. Portfolio construction

Not included: SKHY (only 122 trading days of history, needs 252); SPCX (only 140 trading days of history, needs 252).

Assets: ALAB, AMD, NVDA, MRVL, GOOG, FSLR, ETN, TSLA, AMZN, IBM, GEV, CEG, VST, DELL, TSM, BE, JPM, XOM, UNH, COST, TLT, GLD. Covariance: Ledoit-Wolf shrinkage on the last 252 trading days.

Weights and share of risk (%):

| asset | weight: Equal weight | weight: Inverse volatility | weight: Risk parity | weight: Minimum variance | risk share: Equal weight | risk share: Inverse volatility | risk share: Risk parity | risk share: Minimum variance |
|---|---|---|---|---|---|---|---|---|
| ALAB | 4.5 | 1.8 | 1.0 | 0.0 | 12.2 | 6.6 | 4.5 | 0.0 |
| AMD | 4.5 | 2.4 | 1.2 | 0.0 | 9.2 | 7.0 | 4.5 | 0.0 |
| NVDA | 4.5 | 3.4 | 1.9 | 0.1 | 5.6 | 6.3 | 4.5 | 0.1 |
| MRVL | 4.5 | 2.1 | 1.1 | 0.0 | 10.2 | 6.7 | 4.5 | 0.0 |
| GOOG | 4.5 | 5.3 | 3.9 | 3.6 | 2.1 | 4.3 | 4.5 | 4.2 |
| FSLR | 4.5 | 3.5 | 2.5 | 0.6 | 3.8 | 4.6 | 4.5 | 0.7 |
| ETN | 4.5 | 4.1 | 2.1 | 2.0 | 5.3 | 7.0 | 4.5 | 2.3 |
| TSLA | 4.5 | 3.9 | 2.2 | 0.2 | 4.5 | 5.9 | 4.5 | 0.2 |
| AMZN | 4.5 | 5.2 | 4.0 | 5.6 | 2.1 | 4.2 | 4.5 | 6.5 |
| IBM | 4.5 | 3.7 | 4.3 | 2.5 | 1.0 | 1.6 | 4.5 | 2.9 |
| GEV | 4.5 | 3.4 | 2.0 | 1.9 | 5.8 | 6.4 | 4.5 | 2.2 |
| CEG | 4.5 | 3.7 | 2.3 | 1.3 | 4.2 | 5.3 | 4.5 | 1.6 |
| VST | 4.5 | 3.5 | 2.0 | 0.0 | 5.0 | 5.8 | 4.5 | 0.0 |
| DELL | 4.5 | 2.2 | 1.3 | 0.0 | 8.3 | 5.7 | 4.5 | 0.0 |
| TSM | 4.5 | 3.9 | 1.8 | 0.0 | 5.9 | 7.5 | 4.5 | 0.0 |
| BE | 4.5 | 1.7 | 0.9 | 0.0 | 12.4 | 6.5 | 4.5 | 0.0 |
| JPM | 4.5 | 7.6 | 5.4 | 8.1 | 1.2 | 3.9 | 4.5 | 9.5 |
| XOM | 4.5 | 6.4 | 14.2 | 17.6 | -0.5 | -0.9 | 4.5 | 20.6 |
| UNH | 4.5 | 5.0 | 5.6 | 3.5 | 0.5 | 1.4 | 4.5 | 4.1 |
| COST | 4.5 | 8.3 | 16.4 | 17.9 | -0.7 | -1.1 | 4.5 | 20.9 |
| TLT | 4.5 | 12.9 | 19.8 | 30.0 | 0.1 | 1.0 | 4.5 | 18.3 |
| GLD | 4.5 | 6.0 | 4.3 | 5.1 | 1.8 | 4.1 | 4.5 | 5.9 |

| method | expected volatility | diversification ratio | effective number of bets | largest risk share | largest risk holder |
|---|---|---|---|---|---|
| Equal weight | 30.8% | 1.71 | 12.81 | 12.4% | BE |
| Inverse volatility | 20.2% | 2.04 | 16.83 | 7.5% | TSM |
| Risk parity | 12.7% | 2.69 | 22.00 | 4.5% | TLT |
| Minimum variance | 9.3% | 2.80 | 7.05 | 20.9% | COST |

Concentration warnings:

- ALAB and MRVL have correlation 0.71: they tend to fall together
- AMD and TSM have correlation 0.73: they tend to fall together
- NVDA and TSM have correlation 0.72: they tend to fall together
- ETN and GEV have correlation 0.77: they tend to fall together
- ETN and TSM have correlation 0.71: they tend to fall together
- CEG and VST have correlation 0.80: they tend to fall together

Out-of-sample comparison, monthly rebalance (2025-04-01 to 2026-12-31):

| method | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Equal weight | +52.6% | +30.0% | 1.56 | -24.5% |
| Inverse volatility | +36.0% | +21.5% | 1.54 | -16.3% |
| Risk parity | +27.6% | +16.5% | 1.57 | -11.4% |
| Minimum variance | +11.3% | +10.2% | 1.10 | -7.4% |

![Correlations](portfolio_correlation.png)

![Risk shares](portfolio_risk_shares.png)

![Walk-forward](portfolio_walk_forward.png)

## 8. Opening gaps: do pre-market moves carry into the day?

Across 19,181 stock-days (18 watchlist stocks, 2022-01-04 to 2026-12-31), each 1% of opening gap went with a -0.02% move from the open to the close (95% block-bootstrap CI [-0.08%, +0.03%]): no reliable relationship, so the size of a gap has not told you which way the session goes.

| opening gap | days | avg gap | avg open-to-close | closed above open |
|---|---|---|---|---|
| gap down 3%+ | 849 | -5.3% | +0.32% | 50% |
| down 1-3% | 2961 | -1.7% | +0.06% | 52% |
| within 1% | 10971 | +0.0% | +0.02% | 50% |
| up 1-3% | 3418 | +1.7% | +0.09% | 52% |
| gap up 3%+ | 982 | +5.5% | -0.11% | 47% |

## 9. Deciding before the open vs at the previous close

From 2022-03-30 to 2026-12-30 (239 weekly decisions, both traded at the open), labels set with the pre-market price returned +36.7% a year (worst drawdown -38.3%) against +29.0% (-46.4%) for labels set at the previous close; the two agreed on 89% of stock-weeks. Sharpe ratio difference +0.17 (95% block-bootstrap CI [-0.02, +0.39]): deciding before the open has been **not distinguishable from deciding on the previous close**.

| strategy | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Board on the previous close | +29.0% | 35.6% | 0.90 | -46.4% |
| Board on the pre-market price | +36.7% | 35.0% | 1.07 | -38.3% |
| Equal-weight watchlist | +41.3% | 35.8% | 1.15 | -40.7% |

The pre-market version uses the official opening price as a stand-in for the last pre-market trade (free pre-market history is only days long), which slightly flatters it.
