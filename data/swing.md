Generated 2026-12-07 16:51 ET

# Swing scan (setup G) — range trades, backtested

Rule tested over ~2 years of daily prices: buy the open after a close below the lower band (20-day average − 2 std dev); stop 2 ATR below entry; sell at the first close back at the 20-day average; time stop 10 trading days; 0.1% slippage each side. PASS = 8+ trades, profit factor ≥ 1.3, average trade ≥ +0.5%, worst trade better than −12%, last 6 months not losing. Only PASS names (or a watch name that passes) may be traded under setup G.

Position: shares = min($2,000 ÷ (entry − stop), $15,000 ÷ entry). $ per trade assumes a $15K position; after-tax halves net gains.

## Watch names (tested every day regardless of screen)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| HIMS | Hims & Hers Health | ✗ | 7 | 43 | -3.39 | 9.7 | -13.2 | -15.47 | 0.55 | 7.4 | 0.76 (2) | $-508 ($-508) | 14.49 | 11.84 | 16.82 |  |
| BFLY | BFLY | ✗ | 3 | 33 | 0.61 | 22.34 | -10.26 | -11.09 | 1.09 | 10.3 | 2.37 (2) | $92 ($46) | 5.92 | 5.18 | 6.05 |  |
| SOFI | SOFI | ✗ | 9 | 33 | -2.32 | 13.87 | -10.41 | -12.62 | 0.67 | 6.3 | 0.95 (5) | $-348 ($-348) | 12.69 | 11.48 | 14.11 |  |
| RKLB | RKLB | ✗ | 4 | 50 | 2.09 | 10.85 | -6.67 | -7.83 | 1.63 | 10.0 | 99.00 (1) | $313 ($156) | 54.49 | 43.58 | 55.52 |  |
| IONQ | IONQ | ✗ | 7 | 29 | -3.97 | 18.7 | -13.04 | -20.32 | 0.57 | 9.0 | 0.40 (3) | $-596 ($-596) | 31.21 | 18.52 | 27.82 |  |
| RIVN | RIVN | ✗ | 4 | 25 | -4.8 | 13.25 | -10.82 | -13.66 | 0.41 | 8.5 | 0.71 (3) | $-720 ($-720) | 11.84 | 10.43 | 12.17 |  |
| LCID | LCID | ✗ | 10 | 50 | -1.58 | 8.17 | -11.34 | -17.56 | 0.72 | 6.8 | 0.29 (3) | $-237 ($-237) | 2.36 | 2.12 | 2.9 |  |
| SOUN | SOUN | ✗ | 10 | 20 | -7.16 | 7.61 | -10.85 | -18.47 | 0.18 | 7.1 | 0.18 (7) | $-1.1K ($-1.1K) | 2.88 | 2.28 | 3.14 |  |
| ACHR | ACHR | ✗ | 7 | 29 | -1.45 | 10.64 | -6.29 | -11.03 | 0.68 | 10.1 | 0.48 (4) | $-218 ($-218) | 3.18 | 2.35 | 3.6 |  |
| OKLO | OKLO | ✗ | 8 | 50 | 4.96 | 19.7 | -9.78 | -14.76 | 2.01 | 7.2 | 1.54 (4) | $744 ($372) | 18.52 | 17.53 | 22.14 |  |

## Today's swing signals (passing names that closed below the lower band)
- None today.

## Passing swing names (top 20 by total backtest edge)
| Ticker | Company | Pass | Trades | Win % | Avg % | Avg win % | Avg loss % | Worst % | PF | Days | Last 6m PF (n) | $/trade (after tax) | Close | Lower band | 20-day avg | Signal |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NRG | NRG Energy | ✓ | 9 | 89 | 6.42 | 8.38 | -9.21 | -9.21 | 7.27 | 5.6 | 99.00 (5) | $963 ($482) | 98.69 | 88.33 | 96.15 |  |
| PSN | Parsons Corporation | ✓ | 8 | 75 | 4.77 | 8.81 | -7.33 | -7.39 | 3.61 | 9.2 | 99.00 (3) | $716 ($358) | 56.87 | 47.22 | 52.91 |  |
| BWXT | BWX Technologies | ✓ | 9 | 67 | 4.15 | 6.78 | -1.1 | -2.0 | 12.3 | 8.6 | 7.10 (5) | $623 ($312) | 129.59 | 108.35 | 121.4 |  |
| CDNS | Cadence Design Systems | ✓ | 8 | 88 | 4.04 | 5.7 | -7.61 | -7.61 | 5.25 | 6.9 | 99.00 (3) | $606 ($303) | 290.14 | 278.75 | 308.85 |  |
| ACI | Albertsons | ✓ | 8 | 88 | 3.83 | 5.35 | -6.87 | -6.87 | 5.46 | 7.2 | 2.64 (4) | $574 ($287) | 12.71 | 11.72 | 12.61 |  |
| PEGA | Pegasystems | ✓ | 8 | 75 | 3.16 | 7.45 | -9.71 | -10.21 | 2.3 | 7.0 | 2.67 (4) | $474 ($237) | 28.73 | 27.04 | 29.99 |  |
| MSM | MSC Industrial Direct | ✓ | 8 | 75 | 3.05 | 5.18 | -3.35 | -5.4 | 4.64 | 6.5 | 13.68 (4) | $458 ($229) | 117.59 | 102.94 | 114.49 |  |
| WELL | Welltower | ✓ | 8 | 75 | 2.02 | 3.86 | -3.51 | -4.61 | 3.3 | 7.1 | 3.73 (3) | $303 ($152) | 254.49 | 238.82 | 246.34 |  |
| CCI | Crown Castle | ✓ | 10 | 60 | 1.45 | 6.4 | -5.99 | -6.99 | 1.6 | 5.1 | 1.20 (6) | $218 ($109) | 85.85 | 79.5 | 85.38 |  |
| KBR | KBR, Inc. | ✓ | 11 | 55 | 1.18 | 6.62 | -5.35 | -10.16 | 1.49 | 7.3 | 1.15 (5) | $177 ($88) | 37.93 | 30.88 | 35.15 |  |
| VTR | Ventas | ✓ | 8 | 75 | 1.61 | 3.56 | -4.25 | -4.66 | 2.52 | 6.1 | 3.27 (3) | $242 ($121) | 89.85 | 85.94 | 88.5 |  |
| ALLY | Ally Financial | ✓ | 11 | 73 | 1.08 | 3.88 | -6.41 | -7.31 | 1.62 | 6.0 | 1.68 (4) | $162 ($81) | 36.7 | 36.23 | 37.64 | near |
| SRE | Sempra | ✓ | 13 | 69 | 0.9 | 2.76 | -3.28 | -5.14 | 1.89 | 5.8 | 1.10 (7) | $135 ($68) | 81.79 | 75.72 | 78.95 |  |
| GNTX | Gentex | ✓ | 8 | 62 | 1.2 | 4.65 | -4.54 | -5.25 | 1.7 | 5.6 | 1.74 (5) | $180 ($90) | 19.91 | 18.64 | 19.53 |  |
| VNO | Vornado Realty Trust | ✓ | 8 | 50 | 1.15 | 6.88 | -4.58 | -6.14 | 1.5 | 6.9 | 2.01 (5) | $172 ($86) | 35.99 | 32.66 | 34.79 |  |
| PAYX | Paychex | ✓ | 8 | 62 | 1.04 | 4.89 | -5.37 | -6.47 | 1.52 | 6.6 | 0.40 (2) | $156 ($78) | 115.92 | 111.58 | 115.21 |  |
| MDLZ | Mondelez International | ✓ | 8 | 62 | 0.94 | 3.16 | -2.75 | -4.23 | 1.91 | 6.4 | 2.69 (4) | $141 ($70) | 66.4 | 65.67 | 66.76 |  |
| HLI | Houlihan Lokey | ✓ | 9 | 56 | 0.59 | 3.05 | -2.49 | -6.44 | 1.53 | 8.1 | 99.00 (3) | $88 ($44) | 135.75 | 129.73 | 139.06 |  |

Screened 457 swingy names (liquid, ≥$10, median 5-day range ≥ 4%, 3-month move within ±20%, crosses its 20-day average often; no tracked names or semiconductors); 18 pass.
