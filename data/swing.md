Generated 2026-12-23 19:08 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 6 | 33 | -5.95 | 8.54 | -13.2 | -15.47 | 0.32 | 7.0 | 0.76 (2) | $-892 ($-892) | 13.37 | 11.71 | 13.98 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 5.54 | 5.31 | 5.94 |  |
| SOFI | SOFI | ✗ | 8 | 25 | -4.54 | 13.09 | -10.41 | -12.62 | 0.42 | 6.6 | 0.95 (5) | $-681 ($-681) | 13.31 | 11.98 | 12.99 |  |
| RKLB | RKLB | ✗ | 3 | 67 | 5.4 | 10.85 | -5.51 | -5.51 | 3.94 | 9.7 | 99.00 (1) | $810 ($405) | 57.4 | 47.9 | 55.8 |  |
| IONQ | IONQ | ✗ | 6 | 33 | -1.28 | 18.7 | -11.28 | -20.32 | 0.83 | 9.3 | 0.40 (3) | $-192 ($-192) | 31.21 | 22.34 | 29.91 |  |
| RIVN | RIVN | ✗ | 4 | 25 | -4.8 | 13.25 | -10.82 | -13.66 | 0.41 | 8.5 | 0.71 (3) | $-720 ($-720) | 13.08 | 10.68 | 12.04 |  |
| LCID | LCID | ✗ | 9 | 44 | -2.83 | 8.07 | -11.55 | -17.56 | 0.56 | 7.3 | 0.14 (3) | $-424 ($-424) | 2.86 | 2.33 | 2.76 |  |
| SOUN | SOUN | ✗ | 10 | 20 | -7.16 | 7.61 | -10.85 | -18.47 | 0.18 | 7.1 | 0.22 (6) | $-1.1K ($-1.1K) | 2.54 | 2.25 | 2.75 |  |
| ACHR | ACHR | ✗ | 7 | 29 | -1.45 | 10.64 | -6.29 | -11.03 | 0.68 | 10.1 | 0.80 (3) | $-218 ($-218) | 2.93 | 2.58 | 3.11 |  |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 20.48 | 16.83 | 20.15 |  |

## Today's swing signals (passing names that closed below the lower band)
- **CDNS** close 278.68 · entry: limit near 278.68 at the open · stop 247.65 (-11.1%) · target 20-day avg 304.49 (+9.3%) · 53 shares ≈ $14.8K · exit by 10 trading days · backtest: 8 trades, 88% wins, avg 3.66%, PF 4.85

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (4) | $963 ($482) | 108.79 | 90.03 | 100.32 |  |
| BWXT | BWX Technologies | ✓ | 8 | 75 | 4.7 | 6.78 | -1.53 | -2.0 | 13.26 | 8.2 | 7.10 (5) | $705 ($352) | 141.3 | 112.41 | 127.77 |  |
| ACI | Albertsons | ✓ | 8 | 88 | 3.83 | 5.35 | -6.87 | -6.87 | 5.46 | 7.2 | 99.00 (3) | $574 ($287) | 10.86 | 9.94 | 11.79 |  |
| CDNS | Cadence Design Systems | ✓ | 8 | 88 | 3.66 | 5.27 | -7.61 | -7.61 | 4.85 | 7.1 | 99.00 (4) | $549 ($274) | 278.68 | 281.95 | 304.49 | BUY SIGNAL |
| MSM | MSC Industrial Direct | ✓ | 8 | 75 | 3.05 | 5.18 | -3.35 | -5.4 | 4.64 | 6.5 | 13.68 (4) | $458 ($229) | 120.91 | 106.91 | 115.29 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 3.73 (3) | $303 ($152) | 262.81 | 241.81 | 251.32 |  |
| CDP | COPT Defense Properties | ✓ | 8 | 62 | 1.66 | 4.02 | -2.28 | -4.16 | 2.95 | 7.4 | 1.62 (5) | $249 ($124) | 31.47 | 30.36 | 31.25 |  |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 3.27 (3) | $242 ($121) | 91.75 | 86.4 | 88.9 |  |
| SBAC | SBA Communications | ✓ | 9 | 56 | 1.42 | 7.36 | -5.99 | -7.15 | 1.53 | 6.6 | 1.65 (3) | $213 ($106) | 189.05 | 171.0 | 180.62 |  |
| ALLY | Ally Financial | ✓ | 11 | 73 | 0.91 | 3.65 | -6.41 | -7.31 | 1.52 | 6.2 | 2.41 (5) | $136 ($68) | 37.81 | 34.77 | 36.85 |  |
| REXR | Rexford Industrial Realty | ✓ | 8 | 62 | 1.07 | 3.65 | -3.23 | -4.76 | 1.88 | 8.5 | 99.00 (3) | $161 ($80) | 37.13 | 34.83 | 36.14 |  |
| GL | Globe Life | ✓ | 9 | 67 | 0.78 | 2.67 | -2.99 | -5.89 | 1.79 | 7.9 | 1.47 (6) | $117 ($58) | 141.79 | 135.7 | 149.05 |  |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 99.00 (3) | $88 ($44) | 126.94 | 124.12 | 133.04 |  |

Screened 477 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 13 pass.
