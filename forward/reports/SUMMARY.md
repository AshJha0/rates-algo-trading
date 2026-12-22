# Forward log summary

Client RFQs, fills and hedge fills are synthetic (fitted models). Rates and the close mark are real (US Treasury par curve, NY Fed SOFR, DTCC SOFR OIS prints). See docs/research/PAPER_TRADING_PLAN.md.

Decisions 25, marked sessions 24, skipped 0.

## Real component: close mark on the residual position

The end-of-session position times the real move from the committed close to the marking close. The desk takes no view on direction, so the expected value is zero: this line measures the exposure left overnight, not skill.

Cumulative 42,049,284.70 USD over 24 sessions. Mean 1,752,053.53 USD a session, standard error 1,159,705.29 USD.

## Synthetic component: session P&L

Synthetic. Spread income, hedge cost, carry, funding and fees from model-generated client flow against a market with no intraday moves. With the market held still the income carries almost no market risk, so its mean is many times its day-to-day variation by construction. That is a property of the set-up, not a track record, and no ratio of mean to standard deviation is printed for it or for any total that contains it.

Cumulative 37,342,213.75 USD (synthetic) over 24 sessions.

| Session | Marked on | Session P&L (synthetic) | Cumulative (synthetic) | Close mark (real) | Cumulative close mark (real) | End net DV01 |
|---|---|---:|---:|---:|---:|---:|
| 2026-11-10 | 2026-11-10 | 1,532,143.87 | 1,532,143.87 | 480,032.18 | 480,032.18 | -21,077.50 |
| 2026-11-11 | 2026-11-12 | 2,023,939.61 | 3,556,083.48 | -2,493,497.26 | -2,013,465.08 | -50,801.00 |
| 2026-11-13 | 2026-11-13 | 544,318.77 | 4,100,402.25 | 68,552.68 | -1,944,912.40 | 144,104.00 |
| 2026-11-16 | 2026-11-16 | 1,114,390.91 | 5,214,793.16 | -126,049.84 | -2,070,962.24 | 19,787.50 |
| 2026-11-17 | 2026-11-17 | 1,960,996.67 | 7,175,789.83 | -193,581.60 | -2,264,543.84 | 136,736.00 |
| 2026-11-18 | 2026-11-18 | 946,452.24 | 8,122,242.07 | -184,193.88 | -2,448,737.72 | 42,902.00 |
| 2026-11-19 | 2026-11-19 | 1,558,257.47 | 9,680,499.54 | 406,239.38 | -2,042,498.34 | 8,384.00 |
| 2026-11-20 | 2026-11-20 | 1,392,971.88 | 11,073,471.42 | -353,528.33 | -2,396,026.67 | -11,886.50 |
| 2026-11-23 | 2026-11-23 | 1,635,558.01 | 12,709,029.43 | 2,154,076.85 | -241,949.82 | 49,990.00 |
| 2026-11-24 | 2026-11-24 | 1,872,603.56 | 14,581,632.99 | -497,006.99 | -738,956.81 | -4,574.50 |
| 2026-11-25 | 2026-11-25 | 2,250,914.83 | 16,832,547.82 | -900,664.54 | -1,639,621.35 | 24,669.00 |
| 2026-11-26 | 2026-11-27 | 1,862,926.73 | 18,695,474.55 | 364,042.00 | -1,275,579.35 | 43,996.00 |
| 2026-11-30 | 2026-12-03 | 843,966.31 | 19,539,440.86 | 6,275,818.57 | 5,000,239.22 | -12,149.00 |
| 2026-12-04 | 2026-12-07 | 2,041,436.32 | 21,580,877.18 | 27,004,056.98 | 32,004,296.20 | -73,368.50 |
| 2026-12-08 | 2026-12-08 | 1,541,257.45 | 23,122,134.63 | 993,990.99 | 32,998,287.19 | -18,950.00 |
| 2026-12-09 | 2026-12-09 | 1,743,106.49 | 24,865,241.12 | 3,453,969.59 | 36,452,256.78 | -69,185.00 |
| 2026-12-10 | 2026-12-10 | 1,744,543.95 | 26,609,785.07 | 4,568,730.28 | 41,020,987.06 | 121,471.50 |
| 2026-12-11 | 2026-12-11 | 2,117,880.69 | 28,727,665.76 | 627,578.40 | 41,648,565.46 | 924.00 |
| 2026-12-14 | 2026-12-14 | 1,936,397.76 | 30,664,063.52 | 36,883.56 | 41,685,449.02 | -150,006.00 |
| 2026-12-15 | 2026-12-15 | 764,852.16 | 31,428,915.68 | -214,730.89 | 41,470,718.13 | -49,755.00 |
| 2026-12-16 | 2026-12-16 | 1,318,776.26 | 32,747,691.94 | -226,364.54 | 41,244,353.59 | -62,715.00 |
| 2026-12-17 | 2026-12-17 | 1,859,843.40 | 34,607,535.34 | -65,569.97 | 41,178,783.62 | -34,921.00 |
| 2026-12-18 | 2026-12-18 | 1,388,662.22 | 35,996,197.56 | 693,816.18 | 41,872,599.80 | -14,252.50 |
| 2026-12-21 | 2026-12-21 | 1,346,016.19 | 37,342,213.75 | 176,684.90 | 42,049,284.70 | 42,889.00 |
