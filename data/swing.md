Generated 2026-11-30 16:44 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 7 | 43 | -3.39 | 9.7 | -13.2 | -15.47 | 0.55 | 7.4 | 0.76 (2) | $-508 ($-508) | 15.42 | 10.86 | 19.43 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 6.02 | 5.17 | 6.11 |  |
| SOFI | SOFI | ✗ | 9 | 33 | -2.32 | 13.87 | -10.41 | -12.62 | 0.67 | 6.3 | 0.95 (5) | $-348 ($-348) | 13.48 | 11.76 | 14.93 |  |
| RKLB | RKLB | ✗ | 5 | 40 | -1.4 | 10.85 | -9.57 | -15.39 | 0.76 | 8.4 | 99.00 (1) | $-210 ($-210) | 54.27 | 41.78 | 54.05 |  |
| IONQ | IONQ | ✗ | 6 | 17 | -6.13 | 28.42 | -13.04 | -20.32 | 0.44 | 9.0 | 0.00 (2) | $-920 ($-920) | 26.26 | 18.63 | 27.48 |  |
| RIVN | RIVN | ✗ | 3 | 0 | -10.82 | 0.0 | -10.82 | -13.66 | 0.0 | 9.3 | 0.00 (2) | $-1.6K ($-1.6K) | 12.24 | 10.37 | 12.49 |  |
| LCID | LCID | ✗ | 10 | 50 | -1.58 | 8.17 | -11.34 | -17.56 | 0.72 | 6.8 | 0.29 (3) | $-237 ($-237) | 2.75 | 2.24 | 3.0 |  |
| SOUN | SOUN | ✗ | 11 | 18 | -8.13 | 7.61 | -11.63 | -18.47 | 0.15 | 7.0 | 0.18 (7) | $-1.2K ($-1.2K) | 2.83 | 2.18 | 3.42 |  |
| ACHR | ACHR | ✗ | 7 | 29 | -2.64 | 10.64 | -7.95 | -11.03 | 0.54 | 10.1 | 0.49 (3) | $-396 ($-396) | 3.33 | 2.47 | 3.78 |  |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 21.64 | 17.95 | 22.39 |  |

## Today's swing signals (passing names that closed below the lower band)
- None today.

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (5) | $963 ($482) | 96.1 | 83.32 | 93.08 |  |
| PSN | Parsons Corporation | ✓ | 8 | 75 | 4.77 | 8.81 | -7.33 | -7.39 | 3.61 | 9.2 | 99.00 (3) | $716 ($358) | 54.21 | 48.56 | 51.45 |  |
| CDNS | Cadence Design Systems | ✓ | 8 | 88 | 4.04 | 5.7 | -7.61 | -7.61 | 5.25 | 6.9 | 99.00 (3) | $606 ($303) | 306.92 | 284.02 | 314.15 |  |
| GEHC | GE HealthCare | ✓ | 8 | 75 | 2.57 | 4.63 | -3.6 | -4.68 | 3.86 | 7.1 | 2.67 (4) | $386 ($193) | 83.2 | 79.71 | 82.66 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 7.03 (4) | $303 ($152) | 245.35 | 239.34 | 244.94 |  |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 1.71 (5) | $242 ($121) | 87.56 | 85.89 | 88.3 |  |
| ALLY | Ally Financial | ✓ | 11 | 73 | 1.08 | 3.88 | -6.41 | -7.31 | 1.62 | 6.0 | 1.68 (4) | $162 ($81) | 38.38 | 36.62 | 38.03 |  |
| CCI | Crown Castle | ✓ | 9 | 56 | 1.2 | 6.95 | -5.99 | -6.99 | 1.45 | 4.6 | 1.00 (5) | $180 ($90) | 85.07 | 79.77 | 86.54 |  |
| GNTX | Gentex | ✓ | 8 | 62 | 1.2 | 4.65 | -4.54 | -5.25 | 1.7 | 5.6 | 1.74 (5) | $180 ($90) | 19.59 | 18.51 | 19.59 |  |
| SYF | Synchrony Financial | ✓ | 8 | 62 | 1.1 | 4.96 | -5.33 | -5.67 | 1.55 | 7.6 | 1.47 (3) | $165 ($82) | 68.2 | 65.94 | 71.37 |  |
| MDLZ | Mondelez International | ✓ | 8 | 62 | 0.94 | 3.16 | -2.75 | -4.23 | 1.91 | 6.4 | 2.69 (4) | $141 ($70) | 66.96 | 65.33 | 66.71 |  |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 30.10 (4) | $88 ($44) | 135.43 | 129.48 | 141.64 |  |

Screened 492 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 12 pass.
