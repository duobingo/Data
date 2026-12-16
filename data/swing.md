Generated 2026-12-16 17:12 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 6 | 33 | -5.95 | 8.54 | -13.2 | -15.47 | 0.32 | 7.0 | 0.76 (2) | $-892 ($-892) | 12.45 | 11.82 | 14.46 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 5.87 | 5.37 | 5.85 |  |
| SOFI | SOFI | ✗ | 8 | 25 | -4.54 | 13.09 | -10.41 | -12.62 | 0.42 | 6.6 | 0.95 (5) | $-681 ($-681) | 11.98 | 11.89 | 13.05 | near |
| RKLB | RKLB | ✗ | 3 | 67 | 5.4 | 10.85 | -5.51 | -5.51 | 3.94 | 9.7 | 99.00 (1) | $810 ($405) | 53.79 | 45.3 | 54.0 |  |
| IONQ | IONQ | ✗ | 6 | 33 | -1.28 | 18.7 | -11.28 | -20.32 | 0.83 | 9.3 | 0.40 (3) | $-192 ($-192) | 29.97 | 19.81 | 27.57 |  |
| RIVN | RIVN | ✗ | 4 | 25 | -4.8 | 13.25 | -10.82 | -13.66 | 0.41 | 8.5 | 0.71 (3) | $-720 ($-720) | 11.65 | 10.59 | 11.7 |  |
| LCID | LCID | ✗ | 9 | 44 | -2.83 | 8.07 | -11.55 | -17.56 | 0.56 | 7.3 | 0.14 (3) | $-424 ($-424) | 2.77 | 2.34 | 2.7 |  |
| SOUN | SOUN | ✗ | 10 | 20 | -7.16 | 7.61 | -10.85 | -18.47 | 0.18 | 7.1 | 0.22 (6) | $-1.1K ($-1.1K) | 2.34 | 2.28 | 2.79 | near |
| ACHR | ACHR | ✗ | 7 | 29 | -1.45 | 10.64 | -6.29 | -11.03 | 0.68 | 10.1 | 0.80 (3) | $-218 ($-218) | 2.62 | 2.66 | 3.15 | BUY SIGNAL |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 18.6 | 16.86 | 20.09 |  |

## Today's swing signals (passing names that closed below the lower band)
- **ACI** close 10.16 · entry: limit near 10.16 at the open · stop 9.15 (-10.0%) · target 20-day avg 12.12 (+19.3%) · 1476 shares ≈ $15.0K · exit by 10 trading days · backtest: 8 trades, 88% wins, avg 3.83%, PF 5.46
- **GL** close 140.77 · entry: limit near 140.77 at the open · stop 132.62 (-5.8%) · target 20-day avg 151.82 (+7.9%) · 106 shares ≈ $14.9K · exit by 10 trading days · backtest: 8 trades, 75% wins, avg 1.62%, PF 5.2
- Watch name **ACHR** closed below its lower band (FAILS the backtest — do not trade). Stop 2.19, target 3.15, 4686 shares ≈ $12.3K.

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (4) | $963 ($482) | 103.8 | 88.77 | 97.41 |  |
| BWXT | BWX Technologies | ✓ | 8 | 75 | 4.7 | 6.78 | -1.53 | -2.0 | 13.26 | 8.2 | 7.10 (5) | $705 ($352) | 128.6 | 108.37 | 123.32 |  |
| ACI | Albertsons | ✓ | 8 | 88 | 3.83 | 5.35 | -6.87 | -6.87 | 5.46 | 7.2 | 2.64 (4) | $574 ($287) | 10.16 | 10.73 | 12.12 | BUY SIGNAL |
| CDNS | Cadence Design Systems | ✓ | 8 | 88 | 3.66 | 5.27 | -7.61 | -7.61 | 4.85 | 7.1 | 99.00 (4) | $549 ($274) | 307.23 | 286.61 | 301.93 |  |
| MSM | MSC Industrial Direct | ✓ | 8 | 75 | 3.05 | 5.18 | -3.35 | -5.4 | 4.64 | 6.5 | 13.68 (4) | $458 ($229) | 113.0 | 102.86 | 113.05 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 3.73 (3) | $303 ($152) | 253.16 | 239.1 | 248.6 |  |
| CCI | Crown Castle | ✓ | 10 | 60 | 1.45 | 6.4 | -5.99 | -6.99 | 1.6 | 5.1 | 1.20 (6) | $218 ($109) | 87.78 | 80.99 | 84.54 |  |
| CDP | COPT Defense Properties | ✓ | 8 | 62 | 1.66 | 4.02 | -2.28 | -4.16 | 2.95 | 7.4 | 1.62 (5) | $249 ($124) | 30.97 | 30.16 | 31.46 |  |
| GL | Globe Life | ✓ | 8 | 75 | 1.62 | 2.67 | -1.54 | -2.41 | 5.2 | 8.2 | 5.07 (5) | $243 ($122) | 140.77 | 142.03 | 151.82 | BUY SIGNAL |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 3.27 (3) | $242 ($121) | 88.31 | 86.04 | 88.27 |  |
| SRE | Sempra | ✓ | 12 | 67 | 0.93 | 3.03 | -3.28 | -5.14 | 1.85 | 6.1 | 1.10 (7) | $140 ($70) | 77.38 | 75.14 | 79.02 |  |
| KBR | KBR, Inc. | ✓ | 10 | 50 | 1.02 | 7.38 | -5.35 | -10.16 | 1.38 | 7.1 | 1.15 (5) | $153 ($76) | 35.3 | 31.1 | 35.28 |  |
| PAYX | Paychex | ✓ | 8 | 62 | 1.04 | 4.89 | -5.37 | -6.47 | 1.52 | 6.6 | 0.40 (2) | $156 ($78) | 107.13 | 106.99 | 113.62 | near |
| ALLY | Ally Financial | ✓ | 10 | 70 | 0.59 | 3.59 | -6.41 | -7.31 | 1.31 | 6.1 | 1.68 (4) | $88 ($44) | 35.28 | 34.87 | 36.91 | near |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 99.00 (3) | $88 ($44) | 128.81 | 127.38 | 134.64 | near |

Screened 484 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 15 pass.
