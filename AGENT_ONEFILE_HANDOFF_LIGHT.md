# ORB Strategy Full Agent Handoff (Single File)

Generated: 2026-03-01T12:20:41.999407+00:00
Workspace: `c:/Users/brenn/Desktop/BOT SYSTEM`
Primary script: `backtest_major_forex_mtf_be.py`

## 1. Mission Context
- Goal: optimize ORB framework for stronger profitability while preserving institutional controls.
- Locked reference run: `orb_trades_180d_advanced.csv` with total net pips ~`263.17`.
- Latest optimization run in this workspace: `orb_trades_180d_advanced_opt.csv` with total net pips ~`298.89`.
- User requested month-by-month wins/losses/pips per pair and one-file transfer to another agent.

## 2. How To Run
```powershell
# baseline (locked behavior)
python backtest_major_forex_mtf_be.py --days 180 --mode baseline

# profit mode
python backtest_major_forex_mtf_be.py --days 180 --mode profit

# optimized mode
python backtest_major_forex_mtf_be.py --days 180 --mode opt
```

## 3. Architecture + Controls Implemented
- NY timezone with DST handling via `ZoneInfo("America/New_York")`.
- ORB + breakout + FVG logic with configurable SL/TP/entry models.
- Spread filter + slippage model + latency multiplier.
- Position sizing via risk %, pip risk, point value, and min lot rounding.
- News blackout checks around mapped high-impact windows.
- Broker data validation and DST validation exports.
- Walk-forward based parameter scoring.
- Portfolio controls: daily R drawdown cap and USD-side correlation cap.
- State persistence to `orb_state_*` JSON during runs.
- Exports: trades, weekly stats, monthly stats, pair stats, dropped trades, best configs, validations.

## 4. Complete Backtest History (To Date)
| run_file | trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| orb_trades_90d.csv | 378 | 137 | 241 | -1304.72 |
| orb_trades_90d_optimized.csv | 201 | 121 | 80 | 667.25 |
| orb_trades_180d_optimized.csv | 421 | 242 | 179 | 1377.27 |
| orb_trades_180d_advanced.csv | 187 | 109 | 78 | 263.17 |
| orb_trades_180d_advanced_profit.csv | 58 | 35 | 23 | 129.57 |
| orb_trades_180d_advanced_opt.csv | 136 | 76 | 60 | 298.88 |

## 5. Detailed Per-Pair Results by Major Run
### orb_trades_90d.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 51 | 18 | 33 | -17.0 |
| EUR/USD | 41 | 14 | 27 | 15.9 |
| GBP/USD | 44 | 16 | 28 | 8.4 |
| NZD/USD | 50 | 18 | 32 | 9.1 |
| USD/CAD | 49 | 16 | 33 | -29.8 |
| USD/CHF | 47 | 23 | 24 | 35.6 |
| USD/JPY | 47 | 16 | 31 | 76.7 |
| XAU/USD | 49 | 16 | 33 | -1403.62 |

### orb_trades_90d_optimized.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 23 | 13 | 10 | 57.1 |
| EUR/USD | 13 | 5 | 8 | 33.55 |
| GBP/USD | 44 | 25 | 19 | 164.8 |
| NZD/USD | 18 | 15 | 3 | 85.7 |
| USD/CAD | 27 | 17 | 10 | 106.1 |
| USD/CHF | 29 | 19 | 10 | 85.7 |
| USD/JPY | 46 | 26 | 20 | 106.7 |
| XAU/USD | 1 | 1 | 0 | 27.6 |

### orb_trades_180d_optimized.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 41 | 23 | 18 | 123.8 |
| EUR/USD | 34 | 20 | 14 | 103.15 |
| GBP/USD | 83 | 50 | 33 | 306.45 |
| NZD/USD | 25 | 18 | 7 | 84.45 |
| USD/CAD | 76 | 36 | 40 | 171.3 |
| USD/CHF | 62 | 37 | 25 | 160.9 |
| USD/JPY | 98 | 57 | 41 | 416.1 |
| XAU/USD | 2 | 1 | 1 | 11.12 |

### orb_trades_180d_advanced.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 31 | 17 | 14 | 27.57 |
| EUR/USD | 15 | 9 | 6 | 25.61 |
| GBP/USD | 41 | 23 | 18 | 0.36 |
| NZD/USD | 17 | 11 | 6 | 27.84 |
| USD/CAD | 23 | 13 | 10 | 45.68 |
| USD/CHF | 34 | 21 | 13 | 47.5 |
| USD/JPY | 26 | 15 | 11 | 88.61 |

### orb_trades_180d_advanced_profit.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 17 | 10 | 7 | 35.07 |
| GBP/USD | 28 | 17 | 11 | 46.14 |
| USD/CAD | 13 | 8 | 5 | 48.37 |

### orb_trades_180d_advanced_opt.csv
| pair | total_trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- |
| AUD/USD | 14 | 10 | 4 | 99.48 |
| EUR/USD | 10 | 6 | 4 | 35.63 |
| GBP/USD | 21 | 10 | 11 | 35.1 |
| USD/CAD | 24 | 14 | 10 | 55.15 |
| USD/CHF | 31 | 19 | 12 | 53.53 |
| USD/JPY | 36 | 17 | 19 | 20.0 |

## 6. Pair Stats Snapshots (Advanced Modes)
### orb_pair_stats_180d_advanced.csv
| pair | total_trades | wins | losses | net_pips | win_rate |
| --- | --- | --- | --- | --- | --- |
| EUR/USD | 15 | 9 | 6 | 25.61 | 60.0 |
| GBP/USD | 41 | 23 | 18 | 0.36 | 56.1 |
| AUD/USD | 31 | 17 | 14 | 27.57 | 54.84 |
| NZD/USD | 17 | 11 | 6 | 27.84 | 64.71 |
| USD/JPY | 26 | 15 | 11 | 88.61 | 57.69 |
| USD/CHF | 34 | 21 | 13 | 47.5 | 61.76 |
| USD/CAD | 23 | 13 | 10 | 45.68 | 56.52 |
| XAU/USD | 0 | 0 | 0 | 0.0 | 0.0 |

### orb_pair_stats_180d_advanced_profit.csv
| pair | total_trades | wins | losses | net_pips | win_rate |
| --- | --- | --- | --- | --- | --- |
| EUR/USD | 0 | 0 | 0 | 0.0 | 0.0 |
| GBP/USD | 28 | 17 | 11 | 46.14 | 60.71 |
| AUD/USD | 17 | 10 | 7 | 35.07 | 58.82 |
| NZD/USD | 0 | 0 | 0 | 0.0 | 0.0 |
| USD/JPY | 0 | 0 | 0 | 0.0 | 0.0 |
| USD/CHF | 0 | 0 | 0 | 0.0 | 0.0 |
| USD/CAD | 13 | 8 | 5 | 48.37 | 61.54 |
| XAU/USD | 0 | 0 | 0 | 0.0 | 0.0 |

### orb_pair_stats_180d_advanced_opt.csv
| pair | total_trades | wins | losses | net_pips | win_rate |
| --- | --- | --- | --- | --- | --- |
| EUR/USD | 10 | 6 | 4 | 35.63 | 60.0 |
| GBP/USD | 21 | 10 | 11 | 35.1 | 47.62 |
| AUD/USD | 14 | 10 | 4 | 99.48 | 71.43 |
| NZD/USD | 0 | 0 | 0 | 0.0 | 0.0 |
| USD/JPY | 36 | 17 | 19 | 20.0 | 47.22 |
| USD/CHF | 31 | 19 | 12 | 53.53 | 61.29 |
| USD/CAD | 24 | 14 | 10 | 55.15 | 58.33 |
| XAU/USD | 0 | 0 | 0 | 0.0 | 0.0 |

## 7. Monthly Stats (Per Pair, Wins/Losses/Pips)
### orb_monthly_stats_180d_advanced_profit.csv
| month | pair | trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- | --- |
| 2025-08 | AUD/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | AUD/USD | 3 | 2 | 1 | 15.44 |
| 2025-10 | AUD/USD | 1 | 0 | 1 | -2.16 |
| 2025-11 | AUD/USD | 4 | 3 | 1 | 28.74 |
| 2025-12 | AUD/USD | 3 | 1 | 2 | -10.49 |
| 2026-01 | AUD/USD | 3 | 2 | 1 | -7.11 |
| 2026-02 | AUD/USD | 3 | 2 | 1 | 10.64 |
| 2025-08 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-10 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-11 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-08 | GBP/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | GBP/USD | 9 | 7 | 2 | 38.67 |
| 2025-10 | GBP/USD | 7 | 3 | 4 | -20.61 |
| 2025-11 | GBP/USD | 3 | 3 | 0 | 22.24 |
| 2025-12 | GBP/USD | 3 | 1 | 2 | -7.55 |
| 2026-01 | GBP/USD | 1 | 0 | 1 | -7.08 |
| 2026-02 | GBP/USD | 5 | 3 | 2 | 20.46 |
| 2025-08 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-10 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-11 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-08 | USD/CAD | 0 | 0 | 0 | 0.0 |
| 2025-09 | USD/CAD | 1 | 1 | 0 | 5.11 |
| 2025-10 | USD/CAD | 1 | 1 | 0 | 2.0 |
| 2025-11 | USD/CAD | 1 | 1 | 0 | 10.03 |
| 2025-12 | USD/CAD | 3 | 2 | 1 | 3.63 |
| 2026-01 | USD/CAD | 5 | 2 | 3 | 16.49 |
| 2026-02 | USD/CAD | 2 | 1 | 1 | 11.11 |
| 2025-08 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2025-09 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2025-10 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2025-11 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2025-12 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2026-01 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2026-02 | USD/CHF | 0 | 0 | 0 | 0.0 |
| 2025-08 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-09 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-10 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-11 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-12 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2026-01 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2026-02 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-08 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-10 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-11 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | XAU/USD | 0 | 0 | 0 | 0.0 |

### orb_monthly_stats_180d_advanced_opt.csv
| month | pair | trades | wins | losses | net_pips |
| --- | --- | --- | --- | --- | --- |
| 2025-09 | AUD/USD | 4 | 2 | 2 | 10.26 |
| 2025-10 | AUD/USD | 3 | 2 | 1 | 27.8 |
| 2025-11 | AUD/USD | 3 | 3 | 0 | 25.93 |
| 2025-12 | AUD/USD | 1 | 1 | 0 | 9.66 |
| 2026-01 | AUD/USD | 1 | 0 | 1 | -5.35 |
| 2026-02 | AUD/USD | 2 | 2 | 0 | 31.16 |
| 2025-09 | EUR/USD | 8 | 4 | 4 | 0.94 |
| 2025-10 | EUR/USD | 1 | 1 | 0 | 9.36 |
| 2025-11 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | EUR/USD | 1 | 1 | 0 | 25.33 |
| 2026-02 | EUR/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | GBP/USD | 8 | 5 | 3 | 9.19 |
| 2025-10 | GBP/USD | 6 | 2 | 4 | -5.92 |
| 2025-11 | GBP/USD | 2 | 1 | 1 | 10.55 |
| 2025-12 | GBP/USD | 2 | 0 | 2 | -5.59 |
| 2026-01 | GBP/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | GBP/USD | 3 | 2 | 1 | 26.86 |
| 2025-09 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-10 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-11 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | NZD/USD | 0 | 0 | 0 | 0.0 |
| 2025-09 | USD/CAD | 3 | 2 | 1 | -3.37 |
| 2025-10 | USD/CAD | 1 | 0 | 1 | -2.29 |
| 2025-11 | USD/CAD | 4 | 3 | 1 | 14.02 |
| 2025-12 | USD/CAD | 4 | 1 | 3 | -20.49 |
| 2026-01 | USD/CAD | 6 | 2 | 4 | 6.36 |
| 2026-02 | USD/CAD | 6 | 6 | 0 | 60.93 |
| 2025-09 | USD/CHF | 9 | 4 | 5 | -4.02 |
| 2025-10 | USD/CHF | 9 | 5 | 4 | -10.56 |
| 2025-11 | USD/CHF | 2 | 1 | 1 | 8.64 |
| 2025-12 | USD/CHF | 1 | 0 | 1 | -6.39 |
| 2026-01 | USD/CHF | 4 | 4 | 0 | 29.27 |
| 2026-02 | USD/CHF | 6 | 5 | 1 | 36.61 |
| 2025-09 | USD/JPY | 15 | 7 | 8 | -1.01 |
| 2025-10 | USD/JPY | 17 | 7 | 10 | -3.23 |
| 2025-11 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-12 | USD/JPY | 2 | 2 | 0 | 27.51 |
| 2026-01 | USD/JPY | 2 | 1 | 1 | -3.28 |
| 2026-02 | USD/JPY | 0 | 0 | 0 | 0.0 |
| 2025-09 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-10 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-11 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2025-12 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2026-01 | XAU/USD | 0 | 0 | 0 | 0.0 |
| 2026-02 | XAU/USD | 0 | 0 | 0 | 0.0 |

## 8. Validation + Data Files
| file |
| --- |
| orb_data_validation_180d.csv |
| orb_data_validation_180d_opt.csv |
| orb_data_validation_180d_profit.csv |
| orb_dst_validation_180d.csv |
| orb_dst_validation_180d_opt.csv |
| orb_dst_validation_180d_profit.csv |

## 9. Full Artifact Inventory (orb_*)
| file |
| --- |
| orb_best_configs_180d.csv |
| orb_best_configs_180d_advanced.csv |
| orb_best_configs_180d_advanced_opt.csv |
| orb_best_configs_180d_advanced_profit.csv |
| orb_best_configs_90d.csv |
| orb_data_validation_180d.csv |
| orb_data_validation_180d_opt.csv |
| orb_data_validation_180d_profit.csv |
| orb_dropped_trades_180d_advanced.csv |
| orb_dropped_trades_180d_advanced_opt.csv |
| orb_dropped_trades_180d_advanced_profit.csv |
| orb_dst_validation_180d.csv |
| orb_dst_validation_180d_opt.csv |
| orb_dst_validation_180d_profit.csv |
| orb_monthly_stats_180d_advanced_opt.csv |
| orb_monthly_stats_180d_advanced_profit.csv |
| orb_pair_stats_180d_advanced.csv |
| orb_pair_stats_180d_advanced_opt.csv |
| orb_pair_stats_180d_advanced_profit.csv |
| orb_state_180d.json |
| orb_state_180d_opt.json |
| orb_state_180d_profit.json |
| orb_state_30d_profit.json |
| orb_trades_180d_advanced.csv |
| orb_trades_180d_advanced_opt.csv |
| orb_trades_180d_advanced_profit.csv |
| orb_trades_180d_optimized.csv |
| orb_trades_90d.csv |
| orb_trades_90d_optimized.csv |
| orb_weekly_stats_180d_advanced.csv |
| orb_weekly_stats_180d_advanced_opt.csv |
| orb_weekly_stats_180d_advanced_profit.csv |
| orb_weekly_stats_180d_optimized.csv |
| orb_weekly_stats_90d.csv |
| orb_weekly_stats_90d_optimized.csv |

## 10. Transfer Notes For Next Agent
- Treat `--mode baseline` as locked reference behavior.
- Use `--mode opt` as current best performing advanced branch in this workspace.
- Use `orb_pair_stats_180d_advanced_opt.csv` and `orb_monthly_stats_180d_advanced_opt.csv` as latest reporting sources.
- If changing scoring/profile logic, keep outputs versioned by mode suffix to preserve traceability.

## 11. Full Current Script
See: `backtest_major_forex_mtf_be.py`
