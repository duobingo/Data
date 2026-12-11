Generated 2026-12-11 16:56 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 6 | 33 | -5.95 | 8.54 | -13.2 | -15.47 | 0.32 | 7.0 | 0.76 (2) | $-892 ($-892) | 12.91 | 12.09 | 15.42 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 5.56 | 5.37 | 5.86 | near |
| SOFI | SOFI | ✗ | 9 | 33 | -2.32 | 13.87 | -10.41 | -12.62 | 0.67 | 6.3 | 0.95 (5) | $-348 ($-348) | 12.74 | 11.94 | 13.45 |  |
| RKLB | RKLB | ✗ | 3 | 67 | 5.4 | 10.85 | -5.51 | -5.51 | 3.94 | 9.7 | 99.00 (1) | $810 ($405) | 55.84 | 45.03 | 54.31 |  |
| IONQ | IONQ | ✗ | 7 | 43 | 2.96 | 21.94 | -11.28 | -20.32 | 1.46 | 9.3 | 0.40 (3) | $444 ($222) | 29.0 | 19.47 | 27.17 |  |
| RIVN | RIVN | ✗ | 4 | 25 | -4.8 | 13.25 | -10.82 | -13.66 | 0.41 | 8.5 | 0.71 (3) | $-720 ($-720) | 11.98 | 10.61 | 11.75 |  |
| LCID | LCID | ✗ | 10 | 50 | -1.91 | 7.74 | -11.55 | -17.56 | 0.67 | 7.7 | 0.14 (3) | $-286 ($-286) | 2.98 | 2.33 | 2.72 |  |
| SOUN | SOUN | ✗ | 10 | 20 | -7.16 | 7.61 | -10.85 | -18.47 | 0.18 | 7.1 | 0.22 (6) | $-1.1K ($-1.1K) | 2.59 | 2.43 | 2.92 |  |
| ACHR | ACHR | ✗ | 7 | 29 | -1.45 | 10.64 | -6.29 | -11.03 | 0.68 | 10.1 | 0.80 (3) | $-218 ($-218) | 3.18 | 2.74 | 3.3 |  |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 18.13 | 17.24 | 20.79 |  |

## Today's swing signals (passing names that closed below the lower band)
- **GL** close 147.35 · entry: limit near 147.35 at the open · stop 139.86 (-5.1%) · target 20-day avg 154.43 (+4.8%) · 101 shares ≈ $14.9K · exit by 10 trading days · backtest: 8 trades, 75% wins, avg 1.62%, PF 5.2
- **MDLZ** close 64.59 · entry: limit near 64.59 at the open · stop 62.03 (-4.0%) · target 20-day avg 66.62 (+3.1%) · 232 shares ≈ $15.0K · exit by 10 trading days · backtest: 8 trades, 62% wins, avg 0.94%, PF 1.91

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AVAV | AeroVironment | ✓ | 8 | 75 | 7.39 | 10.94 | -3.25 | -4.49 | 10.11 | 9.2 | 99.00 (3) | $1.1K ($554) | 135.82 | 74.42 | 106.1 |  |
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (4) | $963 ($482) | 96.77 | 88.17 | 96.32 |  |
| BWXT | BWX Technologies | ✓ | 8 | 75 | 4.7 | 6.78 | -1.53 | -2.0 | 13.26 | 8.2 | 7.10 (5) | $705 ($352) | 125.85 | 107.37 | 122.12 |  |
| CDNS | Cadence Design Systems | ✓ | 9 | 89 | 3.73 | 5.15 | -7.61 | -7.61 | 5.41 | 7.3 | 99.00 (4) | $560 ($280) | 300.29 | 284.96 | 303.14 |  |
| ACI | Albertsons | ✓ | 8 | 88 | 3.83 | 5.35 | -6.87 | -6.87 | 5.46 | 7.2 | 2.64 (4) | $574 ($287) | 11.84 | 11.61 | 12.43 | near |
| MSM | MSC Industrial Direct | ✓ | 8 | 75 | 3.05 | 5.18 | -3.35 | -5.4 | 4.64 | 6.5 | 13.68 (4) | $458 ($229) | 114.69 | 103.11 | 113.77 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 3.73 (3) | $303 ($152) | 251.32 | 238.41 | 247.42 |  |
| CCI | Crown Castle | ✓ | 10 | 60 | 1.45 | 6.4 | -5.99 | -6.99 | 1.6 | 5.1 | 1.20 (6) | $218 ($109) | 85.61 | 80.03 | 84.8 |  |
| CDP | COPT Defense Properties | ✓ | 8 | 62 | 1.66 | 4.02 | -2.28 | -4.16 | 2.95 | 7.4 | 1.62 (5) | $249 ($124) | 30.82 | 30.0 | 31.75 |  |
| KBR | KBR, Inc. | ✓ | 11 | 55 | 1.18 | 6.62 | -5.35 | -10.16 | 1.49 | 7.3 | 1.15 (5) | $177 ($88) | 36.84 | 31.03 | 35.19 |  |
| GL | Globe Life | ✓ | 8 | 75 | 1.62 | 2.67 | -1.54 | -2.41 | 5.2 | 8.2 | 5.07 (5) | $243 ($122) | 147.35 | 147.9 | 154.43 | BUY SIGNAL |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 3.27 (3) | $242 ($121) | 88.69 | 86.1 | 88.27 |  |
| ALLY | Ally Financial | ✓ | 11 | 73 | 1.08 | 3.88 | -6.41 | -7.31 | 1.62 | 6.0 | 1.68 (4) | $162 ($81) | 36.05 | 35.59 | 37.29 | near |
| GNTX | Gentex | ✓ | 8 | 62 | 1.2 | 4.65 | -4.54 | -5.25 | 1.7 | 5.6 | 1.74 (5) | $180 ($90) | 20.06 | 18.67 | 19.59 |  |
| VNO | Vornado Realty Trust | ✓ | 8 | 50 | 1.15 | 6.88 | -4.58 | -6.14 | 1.5 | 6.9 | 2.01 (5) | $172 ($86) | 36.57 | 32.64 | 34.88 |  |
| PAYX | Paychex | ✓ | 8 | 62 | 1.04 | 4.89 | -5.37 | -6.47 | 1.52 | 6.6 | 0.40 (2) | $156 ($78) | 110.62 | 110.59 | 114.86 | near |
| MDLZ | Mondelez International | ✓ | 8 | 62 | 0.94 | 3.16 | -2.75 | -4.23 | 1.91 | 6.4 | 2.69 (4) | $141 ($70) | 64.59 | 65.04 | 66.62 | BUY SIGNAL |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 99.00 (3) | $88 ($44) | 131.72 | 129.67 | 136.36 |  |

Screened 479 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 18 pass.
