# Strategy families — 2026-12-01

GC=F 1h, 12807 bars up to the sealed holdout (2026-10-05), $10k, real costs. Random = same exits/sizing/costs with random entries (150 runs); p = share of random runs ≥ real. WF = 4 walk-forward OOS folds. Robust = guardrails + p ≤ 0.05 + PF > 1.1 at 2× costs + ≥3/4 folds positive.

| Config | Return % | Max DD % | Trades | PF | Win % | Random median % | p | Return 2× cost % | PF 2× | WF score | WF fold returns % | Longs $ | Shorts $ | Robust |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| breakout | 50.85 | 11.36 | 334 | 1.54 | 50.0 | 8.44 | 0.007 | 43.83 | 1.47 | 1.7561 | [6.1, 3.82, 1.36, 6.16] | 3726.1 | 1359.09 | ✅ |
| squeeze | 42.11 | 6.43 | 246 | 1.54 | 46.7 | 3.17 | 0.013 | 39.77 | 1.51 | 0.1049 | [0.19, 0.51, 3.95, -0.74] | 4042.39 | 168.5 | — |
| overnight | 5.89 | 10.65 | 214 | 1.13 | 54.7 | 14.86 | 0.76 | 4.47 | 1.1 | -0.165 | [0.0, -0.31, -0.43, -0.14] | 589.43 | 0 | — |
| spike | -0.1 | 13.73 | 114 | 1.0 | 41.2 | 0.46 | 0.527 | -1.81 | 0.97 | -0.2214 | [-3.95, -3.92, 3.48, -1.62] | -414.89 | 405.31 | — |
| meanrev | -9.14 | 9.85 | 154 | 0.77 | 53.2 | -1.38 | 0.9 | -9.46 | 0.76 | -0.4105 | [-2.08, -0.49, -1.17, -1.69] | -195.29 | -718.52 | — |
| spike follow | -12.97 | 15.31 | 114 | 0.79 | 33.3 | -1.04 | 0.98 | -15.26 | 0.75 | 0.0402 | [-0.64, 3.46, 0.99, -5.31] | -336.55 | -960.06 | — |
| ensemble: all | 51.97 | 8.42 | 540 | 1.29 | 49.4 | 10.13 | 0.027 | 50.29 | 1.29 | 1.3917 | [6.36, 2.72, 8.97, 1.26] | 3404.51 | 1793.1 | ✅ |
| ensemble: breakout+squeeze | 57.85 | 6.94 | 401 | 1.49 | 48.6 | 3.99 | 0.0 | 54.02 | 1.46 | 1.2304 | [3.75, 2.11, 5.39, 6.52] | 4794.09 | 991.08 | ✅ |
| ensemble: breakout+meanrev | 39.77 | 9.41 | 400 | 1.36 | 50.2 | 7.76 | 0.027 | 27.84 | 1.26 | 2.4226 | [5.59, 5.89, 0.08, 6.65] | 3065.24 | 912.38 | ✅ |
| ensemble: all + vol-scaled risk | 58.85 | 12.1 | 500 | 1.29 | 49.8 | 10.66 | 0.033 | 48.41 | 1.25 | 1.4988 | [5.44, 7.12, 7.86, 2.81] | 4856.41 | 1029.84 | ✅ |
| breakout + vol-scaled risk | 55.42 | 13.86 | 308 | 1.51 | 50.3 | 8.23 | 0.0 | 48.16 | 1.45 | 1.7297 | [7.19, 7.18, 2.02, 7.08] | 4636.77 | 905.76 | ✅ |
| current + confluence tiers | 68.07 | 12.09 | 390 | 1.5 | 49.2 | 7.35 | 0.0 | 64.22 | 1.47 | 1.3751 | [5.06, 4.36, 6.55, 4.83] | 4731.84 | 2075.97 | ✅ |
| current + tiers downsize-only (1/1/0.5) | 55.63 | 8.32 | 387 | 1.51 | 48.8 | 6.04 | 0.0 | 50.88 | 1.47 | 1.2235 | [3.97, 3.17, 3.3, 4.86] | 4016.96 | 1547.05 | ✅ |
| current + tiers mild (1.25/1/0.5) | 58.38 | 10.86 | 389 | 1.47 | 49.1 | 7.21 | 0.0 | 55.47 | 1.46 | 1.2626 | [4.7, 4.62, 5.94, 3.61] | 4111.3 | 1727.36 | ✅ |
| current + no-chase (2.5 ATR) | 24.61 | 7.65 | 245 | 1.37 | 45.7 | 2.52 | 0.047 | 22.01 | 1.33 | 0.3547 | [0.0, 1.65, 0.6, 2.18] | 2013.43 | 447.7 | ✅ |
| breakout touch-entry | 64.3 | 7.53 | 434 | 1.47 | 45.6 | 31.9 | 0.087 | 50.02 | 1.38 | 1.2226 | [7.49, 2.23, -0.16, 6.09] | 4594.73 | 1835.9 | — |
| current + touch-entry | 68.87 | 7.17 | 483 | 1.45 | 46.4 | 20.73 | 0.027 | 60.52 | 1.41 | 1.1208 | [4.09, 1.37, 6.21, 5.54] | 5437.53 | 1450.4 | ✅ |

## Confluence score vs realised R (breakout+squeeze, equal sizing)

Does a higher quality score predict better trades? (If not, tiers only add variance.)

| Score bucket | Trades | Avg R | Win % | Sum R |
|---|---|---|---|---|
| ≥0.75 | 122 | 0.172 | 54.1 | 21.0 |
| 0.5–0.75 | 216 | 0.167 | 48.1 | 36.0 |
| <0.5 | 52 | -0.057 | 38.5 | -3.0 |

## Concurrent positions (one per family, no hedging, total open risk capped)

| Config | Return % | Max DD % | Return/DD | Trades | PF | Sharpe | WF fold returns % |
|---|---|---|---|---|---|---|---|
| 1 position (current) | 57.85 | 6.94 | 8.34 | 401 | 1.49 | 1.96 | [3.75, 2.11, 5.39, 6.52] |
| 2 positions b+s, 2% total | 94.45 | 12.52 | 7.54 | 582 | 1.43 | 1.91 | [6.6, 3.01, 6.06, 4.44] |
| 2 positions b+s, 3% total | 94.45 | 12.52 | 7.54 | 582 | 1.43 | 1.91 | [6.6, 3.01, 6.06, 4.44] |
| 3 positions all families, 3% total | 128.77 | 18.52 | 6.95 | 882 | 1.33 | 1.95 | [8.05, -0.39, 10.87, -0.23] |

## Per-family attribution inside ensembles

- **ensemble: all**: breakout: 229 trades, $1745.97, win 45.9%, squeeze: 135 trades, $2641.06, win 48.1%, spike: 53 trades, $623.13, win 47.2%, overnight: 90 trades, $226.54, win 57.8%, meanrev: 33 trades, $-39.09, win 60.6%
- **ensemble: breakout+squeeze**: breakout: 240 trades, $2277.09, win 48.8%, squeeze: 161 trades, $3508.08, win 48.4%
- **ensemble: breakout+meanrev**: breakout: 321 trades, $4273.1, win 48.9%, meanrev: 79 trades, $-295.47, win 55.7%
- **ensemble: all + vol-scaled risk**: breakout: 207 trades, $951.79, win 47.3%, squeeze: 130 trades, $4354.67, win 48.5%, spike: 54 trades, $561.15, win 48.1%, overnight: 79 trades, $-21.6, win 54.4%, meanrev: 30 trades, $40.24, win 63.3%
- **current + confluence tiers**: breakout: 236 trades, $2695.13, win 49.6%, squeeze: 154 trades, $4112.68, win 48.7%
- **current + tiers downsize-only (1/1/0.5)**: breakout: 235 trades, $2358.08, win 48.9%, squeeze: 152 trades, $3205.93, win 48.7%
- **current + tiers mild (1.25/1/0.5)**: breakout: 237 trades, $2342.8, win 49.4%, squeeze: 152 trades, $3495.87, win 48.7%
- **current + no-chase (2.5 ATR)**: breakout: 132 trades, $514.06, win 45.5%, squeeze: 113 trades, $1947.07, win 46.0%
- **current + touch-entry**: breakout: 387 trades, $5455.13, win 46.8%, squeeze: 96 trades, $1432.8, win 44.8%
