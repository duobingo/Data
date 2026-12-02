Generated 2026-12-02 17:36 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 7 | 43 | -3.39 | 9.7 | -13.2 | -15.47 | 0.55 | 7.4 | 0.76 (2) | $-508 ($-508) | 15.16 | 10.62 | 18.42 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 6.06 | 5.17 | 6.1 |  |
| SOFI | SOFI | ✗ | 9 | 33 | -2.32 | 13.87 | -10.41 | -12.62 | 0.67 | 6.3 | 0.95 (5) | $-348 ($-348) | 13.78 | 11.66 | 14.64 |  |
| RKLB | RKLB | ✗ | 4 | 50 | 0.16 | 10.85 | -10.53 | -15.56 | 1.03 | 8.2 | 99.00 (1) | $24 ($12) | 58.56 | 42.05 | 54.56 |  |
| IONQ | IONQ | ✗ | 7 | 29 | -3.97 | 18.7 | -13.04 | -20.32 | 0.57 | 9.0 | 0.40 (3) | $-596 ($-596) | 28.79 | 18.61 | 27.41 |  |
| RIVN | RIVN | ✗ | 4 | 25 | -4.8 | 13.25 | -10.82 | -13.66 | 0.41 | 8.5 | 0.71 (3) | $-720 ($-720) | 12.28 | 10.34 | 12.4 |  |
| LCID | LCID | ✗ | 10 | 50 | -1.58 | 8.17 | -11.34 | -17.56 | 0.72 | 6.8 | 0.29 (3) | $-237 ($-237) | 2.79 | 2.21 | 2.98 |  |
| SOUN | SOUN | ✗ | 10 | 20 | -7.16 | 7.61 | -10.85 | -18.47 | 0.18 | 7.1 | 0.18 (7) | $-1.1K ($-1.1K) | 3.18 | 2.16 | 3.32 |  |
| ACHR | ACHR | ✗ | 7 | 29 | -3.9 | 10.64 | -9.72 | -17.31 | 0.44 | 9.9 | 0.49 (3) | $-585 ($-585) | 3.51 | 2.42 | 3.72 |  |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 22.68 | 17.94 | 22.33 |  |

## Today's swing signals (passing names that closed below the lower band)
- None today.

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (5) | $963 ($482) | 101.78 | 82.66 | 93.71 |  |
| BWXT | BWX Technologies | ✓ | 9 | 67 | 4.15 | 6.78 | -1.1 | -2.0 | 12.3 | 8.6 | 7.10 (5) | $623 ($312) | 126.69 | 109.16 | 119.57 |  |
| CDNS | Cadence Design Systems | ✓ | 8 | 88 | 4.04 | 5.7 | -7.61 | -7.61 | 5.25 | 6.9 | 99.00 (3) | $606 ($303) | 307.1 | 283.5 | 312.45 |  |
| MSM | MSC Industrial Direct | ✓ | 8 | 75 | 3.05 | 5.18 | -3.35 | -5.4 | 4.64 | 6.5 | 13.68 (4) | $458 ($229) | 118.15 | 102.73 | 113.65 |  |
| GEHC | GE HealthCare | ✓ | 8 | 75 | 2.57 | 4.63 | -3.6 | -4.68 | 3.86 | 7.1 | 2.67 (4) | $386 ($193) | 83.32 | 80.62 | 83.01 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 7.03 (4) | $303 ($152) | 245.24 | 240.58 | 245.29 |  |
| KBR | KBR, Inc. | ✓ | 11 | 55 | 1.18 | 6.62 | -5.35 | -10.16 | 1.49 | 7.3 | 1.15 (5) | $177 ($88) | 36.01 | 30.64 | 35.27 |  |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 3.78 (4) | $242 ($121) | 88.29 | 86.09 | 88.38 |  |
| ALLY | Ally Financial | ✓ | 11 | 73 | 1.08 | 3.88 | -6.41 | -7.31 | 1.62 | 6.0 | 1.68 (4) | $162 ($81) | 37.23 | 36.52 | 37.95 |  |
| CCI | Crown Castle | ✓ | 9 | 56 | 1.2 | 6.95 | -5.99 | -6.99 | 1.45 | 4.6 | 1.00 (5) | $180 ($90) | 83.68 | 79.28 | 86.24 |  |
| GNTX | Gentex | ✓ | 8 | 62 | 1.2 | 4.65 | -4.54 | -5.25 | 1.7 | 5.6 | 1.74 (5) | $180 ($90) | 19.75 | 18.58 | 19.54 |  |
| VNO | Vornado Realty Trust | ✓ | 8 | 50 | 1.15 | 6.88 | -4.58 | -6.14 | 1.5 | 6.9 | 2.01 (5) | $172 ($86) | 35.91 | 32.62 | 34.85 |  |
| SYF | Synchrony Financial | ✓ | 8 | 62 | 1.1 | 4.96 | -5.33 | -5.67 | 1.55 | 7.6 | 1.47 (3) | $165 ($82) | 67.27 | 65.56 | 70.49 |  |
| PAYX | Paychex | ✓ | 8 | 62 | 1.04 | 4.89 | -5.37 | -6.47 | 1.52 | 6.6 | 0.40 (2) | $156 ($78) | 116.02 | 111.2 | 115.59 |  |
| MDLZ | Mondelez International | ✓ | 8 | 62 | 0.94 | 3.16 | -2.75 | -4.23 | 1.91 | 6.4 | 2.69 (4) | $141 ($70) | 66.96 | 65.65 | 66.8 |  |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 99.00 (3) | $88 ($44) | 138.56 | 128.63 | 140.67 |  |

Screened 477 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 16 pass.
