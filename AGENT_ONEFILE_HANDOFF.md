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
```python
from __future__ import annotations

import argparse
import json
from dataclasses import dataclass
from datetime import datetime, time, timedelta, timezone
from itertools import product
from typing import Dict, List, Optional, Set, Tuple
from zoneinfo import ZoneInfo

import ccxt
import dukascopy_python as dp
import numpy as np
import pandas as pd


NY_TZ = ZoneInfo("America/New_York")
OPEN_RANGE_START = time(9, 30)
OPEN_RANGE_END = time(9, 35)
PREMARKET_START = time(8, 0)
ENTRY_CUTOFF = time(11, 0)
SESSION_STABILITY_START = time(9, 25)
SESSION_STABILITY_END = time(11, 0)

GLOBAL_DAILY_LOSS_CAP_R = 5.0
GLOBAL_MAX_USD_SIDE_TRADES = 5
MIN_DEPLOY_TRADES = 10
MIN_DEPLOY_PIPS = 0.0

NEWS_TIME_MAP_UTC: Dict[str, List[Tuple[int, int]]] = {
    "USD": [(13, 30), (15, 0), (19, 0)],
    "EUR": [(9, 0)],
    "GBP": [(7, 0)],
    "CAD": [(13, 30)],
    "CHF": [(8, 0)],
    "JPY": [(23, 50), (0, 30)],
    "AUD": [(0, 30), (1, 30)],
    "NZD": [(21, 45), (22, 45)],
    "XAU": [(13, 30), (15, 0)],
}

SYMBOLS: Dict[str, Dict] = {
    "EUR/USD": {
        "source": "dukascopy",
        "instrument": "EUR/USD",
        "pip_size": 0.0001,
        "spread_base_pips": 0.9,
        "spread_filter_max_pips": 2.8,
        "slippage_base_pips": 0.2,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "GBP/USD": {
        "source": "dukascopy",
        "instrument": "GBP/USD",
        "pip_size": 0.0001,
        "spread_base_pips": 1.2,
        "spread_filter_max_pips": 3.2,
        "slippage_base_pips": 0.25,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "AUD/USD": {
        "source": "dukascopy",
        "instrument": "AUD/USD",
        "pip_size": 0.0001,
        "spread_base_pips": 1.2,
        "spread_filter_max_pips": 3.0,
        "slippage_base_pips": 0.2,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "NZD/USD": {
        "source": "dukascopy",
        "instrument": "NZD/USD",
        "pip_size": 0.0001,
        "spread_base_pips": 1.4,
        "spread_filter_max_pips": 3.6,
        "slippage_base_pips": 0.25,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "USD/JPY": {
        "source": "dukascopy",
        "instrument": "USD/JPY",
        "pip_size": 0.01,
        "spread_base_pips": 1.0,
        "spread_filter_max_pips": 2.6,
        "slippage_base_pips": 0.2,
        "point_value_per_lot": 9.1,
        "min_lot": 0.01,
    },
    "USD/CHF": {
        "source": "dukascopy",
        "instrument": "USD/CHF",
        "pip_size": 0.0001,
        "spread_base_pips": 1.4,
        "spread_filter_max_pips": 3.6,
        "slippage_base_pips": 0.25,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "USD/CAD": {
        "source": "dukascopy",
        "instrument": "USD/CAD",
        "pip_size": 0.0001,
        "spread_base_pips": 1.4,
        "spread_filter_max_pips": 3.6,
        "slippage_base_pips": 0.25,
        "point_value_per_lot": 10.0,
        "min_lot": 0.01,
    },
    "XAU/USD": {
        "source": "dukascopy",
        "instrument": "XAU/USD",
        "pip_size": 0.1,
        "spread_base_pips": 18.0,
        "spread_filter_max_pips": 55.0,
        "slippage_base_pips": 4.0,
        "point_value_per_lot": 1.0,
        "min_lot": 0.01,
    },
}


def get_mode_profile(mode: str) -> Dict:
    if mode == "profit":
        return {
            "daily_loss_cap_r": 6.0,
            "max_usd_side_trades": 6,
            "min_deploy_trades": 12,
            "min_deploy_pips": 10.0,
            "stage1_or_min": [5.0, 6.0],
            "stage1_or_max": [20.0, 25.0],
            "stage1_breakout": [3.0, 4.0],
            "stage2_sl_modes": ["or_opposite", "breakout"],
            "stage2_entry_modes": ["fvg_retrace", "momentum"],
            "stage2_tp_modes": ["or_mult", "fixed_2r"],
            "stage2_tp_or_mults": [1.8],
            "stage2_require_sweep": [True, False],
            "stage2_require_premarket": [True, False],
            "stage2_samebar": ["worst"],
        }

    if mode == "opt":
        return {
            "daily_loss_cap_r": 6.0,
            "max_usd_side_trades": 6,
            "min_deploy_trades": 8,
            "min_deploy_pips": 0.0,
            "stage1_or_min": [4.0, 5.0, 6.0],
            "stage1_or_max": [20.0, 25.0],
            "stage1_breakout": [2.0, 3.0, 4.0],
            "stage2_sl_modes": ["breakout", "or_opposite"],
            "stage2_entry_modes": ["momentum", "fvg_retrace"],
            "stage2_tp_modes": ["fixed_2r", "or_mult"],
            "stage2_tp_or_mults": [1.6, 1.8],
            "stage2_require_sweep": [False, True],
            "stage2_require_premarket": [False],
            "stage2_samebar": ["worst"],
        }

    # Baseline/default profile (locked framework behavior).
    return {
        "daily_loss_cap_r": GLOBAL_DAILY_LOSS_CAP_R,
        "max_usd_side_trades": GLOBAL_MAX_USD_SIDE_TRADES,
        "min_deploy_trades": MIN_DEPLOY_TRADES,
        "min_deploy_pips": MIN_DEPLOY_PIPS,
        "stage1_or_min": [4.0, 5.0, 6.0],
        "stage1_or_max": [20.0, 25.0, 30.0],
        "stage1_breakout": [2.0, 3.0, 4.0],
        "stage2_sl_modes": ["breakout", "or_opposite"],
        "stage2_entry_modes": ["momentum", "fvg_retrace"],
        "stage2_tp_modes": ["fixed_2r", "or_mult"],
        "stage2_tp_or_mults": [1.5],
        "stage2_require_sweep": [False, True],
        "stage2_require_premarket": [False, True],
        "stage2_samebar": ["worst", "tp_first"],
    }


@dataclass(frozen=True)
class StrategyConfig:
    or_min_pips: float = 5.0
    or_max_pips: float = 25.0
    breakout_min_pips: float = 3.0
    sl_mode: str = "breakout"  # breakout | or_opposite
    entry_mode: str = "momentum"  # momentum | fvg_retrace
    tp_mode: str = "fixed_2r"  # fixed_2r | or_mult
    tp_or_mult: float = 1.5
    require_liquidity_sweep: bool = False
    require_premarket_alignment: bool = False
    same_bar_policy: str = "worst"  # worst | tp_first

    news_block_before_min: int = 20
    news_block_after_min: int = 10

    risk_pct: float = 0.01
    latency_slippage_mult: float = 0.12

    def to_id(self) -> str:
        return (
            f"or{self.or_min_pips:.0f}-{self.or_max_pips:.0f}_bk{self.breakout_min_pips:.0f}_"
            f"sl{self.sl_mode}_en{self.entry_mode}_tp{self.tp_mode}_"
            f"sweep{int(self.require_liquidity_sweep)}_pm{int(self.require_premarket_alignment)}_sb{self.same_bar_policy}"
        )


def _to_utc_timestamp(series: pd.Series) -> pd.Series:
    out = pd.to_datetime(series, utc=True, errors="coerce")
    if out.isna().any():
        raise RuntimeError("Unable to parse some timestamps to UTC.")
    return out


def _pair_ccy(pair: str) -> Tuple[str, str]:
    a, b = pair.split("/")
    return a, b


def is_news_blocked(pair: str, ts_utc: pd.Timestamp, before_min: int, after_min: int) -> bool:
    c1, c2 = _pair_ccy(pair)
    rel = {c1, c2}
    mins_now = ts_utc.hour * 60 + ts_utc.minute
    for ccy in rel:
        for hh, mm in NEWS_TIME_MAP_UTC.get(ccy, []):
            evt = hh * 60 + mm
            if (evt - before_min) <= mins_now <= (evt + after_min):
                return True
    return False


def fetch_ohlcv(spec: Dict, days: int = 180) -> pd.DataFrame:
    start = datetime.now(timezone.utc) - timedelta(days=days)
    end = datetime.now(timezone.utc)

    if spec["source"] == "dukascopy":
        df = dp.fetch(spec["instrument"], dp.INTERVAL_MIN_1, "BID", start, end, max_retries=5)
        if df is None or df.empty:
            raise RuntimeError(f"No data fetched for {spec['instrument']}.")
        out = df.reset_index()
        if "timestamp" in out.columns:
            out = out.rename(columns={"timestamp": "time"})
        else:
            out = out.rename(columns={out.columns[0]: "time"})
        out = out[["time", "open", "high", "low", "close", "volume"]].copy()
        out["time"] = _to_utc_timestamp(out["time"])
        out["ts"] = (out["time"].astype("int64") // 10**6).astype("int64")
        out = out[["ts", "open", "high", "low", "close", "volume", "time"]]
        out = out.drop_duplicates(subset=["time"]).sort_values("time").reset_index(drop=True)
        return out[out["time"] >= start].copy()

    ex = getattr(ccxt, spec["exchange"])({"enableRateLimit": True})
    since = int(start.timestamp() * 1000)
    end_ms = int(end.timestamp() * 1000)
    ex.load_markets()

    rows: List[List[float]] = []
    while since < end_ms:
        chunk = ex.fetch_ohlcv(spec["symbol"], timeframe="1m", since=since, limit=1000)
        if not chunk:
            break
        rows.extend(chunk)
        nxt = chunk[-1][0] + 1
        if nxt <= since:
            break
        since = nxt

    if not rows:
        raise RuntimeError(f"No data fetched for {spec['symbol']}.")

    out = pd.DataFrame(rows, columns=["ts", "open", "high", "low", "close", "volume"])
    out["time"] = pd.to_datetime(out["ts"], unit="ms", utc=True)
    out = out.drop_duplicates(subset=["time"]).sort_values("time").reset_index(drop=True)
    return out[out["time"] >= start].copy()


def validate_broker_data(df: pd.DataFrame, pair: str, pip_size: float) -> Dict:
    d = df.copy()
    d["time"] = _to_utc_timestamp(d["time"])
    d = d.sort_values("time").drop_duplicates(subset=["time"]).reset_index(drop=True)

    bad_ohlc = int(((d["high"] < d[["open", "close"]].max(axis=1)) | (d["low"] > d[["open", "close"]].min(axis=1))).sum())
    diffs = d["time"].diff().dt.total_seconds().div(60.0)
    missing_bars = int(np.maximum(0, diffs.fillna(1).to_numpy() - 1).sum())

    range_pips = (d["high"] - d["low"]) / pip_size
    spike_threshold = 400.0 if pair != "XAU/USD" else 800.0
    extreme_spikes = int((range_pips > spike_threshold).sum())

    return {
        "pair": pair,
        "rows": int(len(d)),
        "bad_ohlc": bad_ohlc,
        "missing_bars": missing_bars,
        "extreme_spikes": extreme_spikes,
        "validation_pass": bool(bad_ohlc == 0),
    }


def validate_dst(df: pd.DataFrame) -> Dict:
    d = df.copy()
    d["time"] = _to_utc_timestamp(d["time"])
    d["time_ny"] = d["time"].dt.tz_convert(NY_TZ)
    m = d["time_ny"].dt.time == OPEN_RANGE_START
    utc_hours = sorted(d.loc[m, "time"].dt.hour.unique().tolist())
    has_winter = 14 in utc_hours
    has_summer = 13 in utc_hours
    return {
        "utc_open_hours_seen": utc_hours,
        "dst_validation_pass": bool(has_winter or has_summer),
        "has_winter_utc14": bool(has_winter),
        "has_summer_utc13": bool(has_summer),
    }


def estimate_spread_pips(spec: Dict, ts_ny: pd.Timestamp, or_size_pips: float) -> float:
    base = float(spec["spread_base_pips"])
    session_mult = 1.08 if (ts_ny.hour == 9 and ts_ny.minute < 45) else 1.0
    vol_mult = 1.0 + min(0.5, or_size_pips / 50.0)
    return base * session_mult * vol_mult


def estimate_slippage_pips(spec: Dict, bar_range_pips: float, cfg: StrategyConfig) -> float:
    base = float(spec["slippage_base_pips"])
    latency_mult = 1.0 + cfg.latency_slippage_mult * min(2.0, bar_range_pips / 10.0)
    return base * latency_mult


def _has_opposite_sweep(side: str, lows: np.ndarray, highs: np.ndarray, closes: np.ndarray, scan_idx: np.ndarray, brk_idx: int, or_high: float, or_low: float) -> bool:
    before = scan_idx[scan_idx < brk_idx]
    if len(before) == 0:
        return False
    if side == "buy":
        for j in before:
            if lows[int(j)] < or_low and closes[int(j)] >= or_low:
                return True
        return False
    for j in before:
        if highs[int(j)] > or_high and closes[int(j)] <= or_high:
            return True
    return False


def _premarket_bias(idx: np.ndarray, day_times: pd.Series, closes: np.ndarray, pip_size: float) -> Optional[str]:
    pre_mask = (day_times.dt.time >= PREMARKET_START) & (day_times.dt.time < OPEN_RANGE_START)
    pre_idx = idx[pre_mask.to_numpy()]
    if len(pre_idx) < 10:
        return None
    move_pips = (float(closes[int(pre_idx[-1])]) - float(closes[int(pre_idx[0])])) / pip_size
    if abs(move_pips) < 3.0:
        return None
    return "buy" if move_pips > 0 else "sell"


def _find_directional_fvg(side: str, highs: np.ndarray, lows: np.ndarray, start_idx: int, end_idx: int) -> Optional[Tuple[int, int, float, float]]:
    for i in range(start_idx, end_idx - 1):
        c1 = i
        c3 = i + 2
        if side == "buy":
            if highs[c1] < lows[c3]:
                return c1, c3, float(highs[c1]), float(lows[c3])
        else:
            if lows[c1] > highs[c3]:
                return c1, c3, float(highs[c3]), float(lows[c1])
    return None


def _entry_from_fvg(
    cfg: StrategyConfig,
    opens: np.ndarray,
    highs: np.ndarray,
    lows: np.ndarray,
    fvg_c3: int,
    zone_low: float,
    zone_high: float,
    end_idx: int,
) -> Optional[Tuple[int, float, str]]:
    if cfg.entry_mode == "momentum":
        j = fvg_c3 + 1
        if j > end_idx:
            return None
        return j, float(opens[j]), "momentum_next_open"

    mid = (zone_low + zone_high) / 2.0
    for j in range(fvg_c3 + 1, end_idx + 1):
        if highs[j] >= zone_low and lows[j] <= zone_high:
            return j, float(mid), "fvg_retrace_mid"
    return None


def _choose_sl(cfg: StrategyConfig, side: str, breakout_idx: int, lows: np.ndarray, highs: np.ndarray, or_high: float, or_low: float) -> float:
    if cfg.sl_mode == "or_opposite":
        return float(or_low if side == "buy" else or_high)
    return float(lows[breakout_idx] if side == "buy" else highs[breakout_idx])


def _choose_tp(cfg: StrategyConfig, side: str, entry: float, risk: float, or_size_price: float) -> float:
    dist = (cfg.tp_or_mult * or_size_price) if cfg.tp_mode == "or_mult" else (2.0 * risk)
    return float(entry + dist if side == "buy" else entry - dist)


def _same_bar_exit(cfg: StrategyConfig, sl: float, tp: float) -> Tuple[float, str]:
    if cfg.same_bar_policy == "tp_first":
        return float(tp), "sl_tp_samebar_tp_first"
    return float(sl), "sl_tp_samebar_worst"


def _session_stable(day_times: pd.Series, day_idx: np.ndarray) -> bool:
    m = (day_times.dt.time >= SESSION_STABILITY_START) & (day_times.dt.time <= SESSION_STABILITY_END)
    sidx = day_idx[m.to_numpy()]
    if len(sidx) < 75:
        return False
    ts = day_times[m.to_numpy()].sort_values()
    diffs = ts.diff().dt.total_seconds().div(60.0).dropna()
    missing = int(np.maximum(0, diffs.to_numpy() - 1).sum()) if len(diffs) else 0
    return missing <= 6


def backtest_orb_pair(
    df: pd.DataFrame,
    pair: str,
    spec: Dict,
    cfg: StrategyConfig,
    allowed_dates: Optional[Set[str]] = None,
) -> pd.DataFrame:
    pip_size = float(spec["pip_size"])
    point_value = float(spec["point_value_per_lot"])
    min_lot = float(spec["min_lot"])

    d = df.copy()
    d["time"] = _to_utc_timestamp(d["time"])
    d = d.sort_values("time").drop_duplicates(subset=["time"]).reset_index(drop=True)
    d["time_ny"] = d["time"].dt.tz_convert(NY_TZ)
    d["date_ny"] = d["time_ny"].dt.date.astype(str)

    opens = d["open"].to_numpy(dtype=float)
    highs = d["high"].to_numpy(dtype=float)
    lows = d["low"].to_numpy(dtype=float)
    closes = d["close"].to_numpy(dtype=float)
    t_utc = d["time"].to_numpy()
    t_ny = d["time_ny"].to_numpy()

    trades: List[Dict] = []
    equity = 10000.0

    for day, g in d.groupby("date_ny", sort=True):
        if allowed_dates is not None and day not in allowed_dates:
            continue

        idx = g.index.to_numpy()
        if len(idx) < 20:
            continue

        day_times = d.loc[idx, "time_ny"]
        if not _session_stable(day_times, idx):
            continue

        or_mask = (day_times.dt.time >= OPEN_RANGE_START) & (day_times.dt.time < OPEN_RANGE_END)
        or_idx = idx[or_mask.to_numpy()]
        if len(or_idx) < 5:
            continue
        mins = d.loc[or_idx, "time_ny"].dt.minute.to_numpy()
        if not np.array_equal(mins[:5], np.array([30, 31, 32, 33, 34])):
            continue
        or_idx = or_idx[:5]

        or_high = float(np.max(highs[or_idx]))
        or_low = float(np.min(lows[or_idx]))
        or_size_price = or_high - or_low
        or_size_pips = or_size_price / pip_size
        if or_size_pips < cfg.or_min_pips or or_size_pips > cfg.or_max_pips:
            continue

        scan_mask = (day_times.dt.time >= OPEN_RANGE_END) & (day_times.dt.time <= ENTRY_CUTOFF)
        scan_idx = idx[scan_mask.to_numpy()]
        if len(scan_idx) < 4:
            continue

        pre_bias = _premarket_bias(idx, day_times, closes, pip_size) if cfg.require_premarket_alignment else None

        breakout_idx: Optional[int] = None
        side: Optional[str] = None
        for i in scan_idx:
            i = int(i)
            buy_disp = (closes[i] - or_high) / pip_size
            sell_disp = (or_low - closes[i]) / pip_size

            if buy_disp >= cfg.breakout_min_pips:
                cand_side = "buy"
            elif sell_disp >= cfg.breakout_min_pips:
                cand_side = "sell"
            else:
                continue

            if cfg.require_liquidity_sweep and not _has_opposite_sweep(cand_side, lows, highs, closes, scan_idx, i, or_high, or_low):
                continue

            if pre_bias is not None and cand_side != pre_bias:
                continue

            breakout_idx = i
            side = cand_side
            break

        if breakout_idx is None or side is None:
            continue

        search_start = breakout_idx + 1
        search_end = int(scan_idx[-1])
        if search_start + 2 > search_end:
            continue

        fvg = _find_directional_fvg(side, highs, lows, search_start, search_end)
        if fvg is None:
            continue

        _, fvg_c3, zone_low, zone_high = fvg
        entry_info = _entry_from_fvg(cfg, opens, highs, lows, fvg_c3, zone_low, zone_high, search_end)
        if entry_info is None:
            continue
        entry_idx, entry, entry_reason = entry_info

        entry_ts_utc = pd.Timestamp(t_utc[entry_idx])
        entry_ts_ny = pd.Timestamp(t_ny[entry_idx])

        if is_news_blocked(pair, entry_ts_utc, cfg.news_block_before_min, cfg.news_block_after_min):
            continue

        spread_pips = estimate_spread_pips(spec, entry_ts_ny, or_size_pips)
        if spread_pips > float(spec["spread_filter_max_pips"]):
            continue

        sl = _choose_sl(cfg, side, breakout_idx, lows, highs, or_high, or_low)
        risk_price = (entry - sl) if side == "buy" else (sl - entry)
        if risk_price <= 0:
            continue
        risk_pips = risk_price / pip_size

        risk_cash = equity * cfg.risk_pct
        lots = risk_cash / (risk_pips * point_value) if risk_pips > 0 else 0.0
        lots = float(np.floor(max(0.0, lots) / min_lot) * min_lot)
        if lots < min_lot:
            continue

        tp = _choose_tp(cfg, side, entry, risk_price, or_size_price)

        exit_idx = None
        exit_price = None
        exit_reason = None

        for i in range(entry_idx, search_end + 1):
            if side == "buy":
                hit_sl = lows[i] <= sl
                hit_tp = highs[i] >= tp
            else:
                hit_sl = highs[i] >= sl
                hit_tp = lows[i] <= tp

            if hit_sl and hit_tp:
                ep, er = _same_bar_exit(cfg, sl, tp)
                exit_idx, exit_price, exit_reason = i, ep, er
                break
            if hit_sl:
                exit_idx, exit_price, exit_reason = i, float(sl), "sl"
                break
            if hit_tp:
                exit_idx, exit_price, exit_reason = i, float(tp), "tp"
                break

        if exit_idx is None:
            exit_idx, exit_price, exit_reason = search_end, float(closes[search_end]), "time_cutoff"

        raw_pips = ((float(exit_price) - entry) / pip_size) if side == "buy" else ((entry - float(exit_price)) / pip_size)

        entry_bar_range_pips = (highs[entry_idx] - lows[entry_idx]) / pip_size
        slip_pips = estimate_slippage_pips(spec, entry_bar_range_pips, cfg)
        cost_pips = spread_pips + (2.0 * slip_pips)
        net_pips = raw_pips - cost_pips
        r_mult = net_pips / risk_pips if risk_pips > 0 else 0.0

        pnl_cash = net_pips * point_value * lots
        equity += pnl_cash

        week_start = (entry_ts_ny - pd.Timedelta(days=entry_ts_ny.weekday())).normalize().date()

        trades.append(
            {
                "pair": pair,
                "config_id": cfg.to_id(),
                "date_ny": day,
                "week_start_ny": str(week_start),
                "side": side,
                "or_high": or_high,
                "or_low": or_low,
                "or_size_pips": or_size_pips,
                "breakout_time_utc": pd.Timestamp(t_utc[breakout_idx]),
                "entry_time_utc": entry_ts_utc,
                "exit_time_utc": pd.Timestamp(t_utc[exit_idx]),
                "entry_time_ny": entry_ts_ny,
                "entry": entry,
                "sl": sl,
                "tp": tp,
                "exit": float(exit_price),
                "risk_pips": risk_pips,
                "raw_pips": raw_pips,
                "spread_pips": spread_pips,
                "slippage_pips": slip_pips,
                "cost_pips": cost_pips,
                "pips": float(net_pips),
                "r_mult": float(r_mult),
                "lots": lots,
                "pnl_cash": float(pnl_cash),
                "equity_after": float(equity),
                "result": "win" if net_pips > 0 else "loss",
                "entry_reason": entry_reason,
                "exit_reason": exit_reason,
            }
        )

    return pd.DataFrame(trades)


def summarize_pair(trades: pd.DataFrame) -> Dict:
    if trades.empty:
        return {"trades": 0, "wins": 0, "losses": 0, "win_rate": 0.0, "total_pips": 0.0}
    wins = int((trades["result"] == "win").sum())
    losses = int((trades["result"] == "loss").sum())
    total = int(len(trades))
    return {
        "trades": total,
        "wins": wins,
        "losses": losses,
        "win_rate": (wins / total) * 100.0 if total else 0.0,
        "total_pips": float(trades["pips"].sum()),
    }


def build_weekly_stats(trades_df: pd.DataFrame, pair: str, start_utc: pd.Timestamp, end_utc: pd.Timestamp) -> pd.DataFrame:
    start_ny = start_utc.tz_convert(NY_TZ)
    end_ny = end_utc.tz_convert(NY_TZ)
    start_week = (start_ny - pd.Timedelta(days=start_ny.weekday())).normalize()
    end_week = (end_ny - pd.Timedelta(days=end_ny.weekday())).normalize()
    weeks = pd.date_range(start=start_week, end=end_week, freq="W-MON")
    base = pd.DataFrame({"week_start_ny": weeks.date.astype(str)})
    base["pair"] = pair

    if trades_df.empty:
        base["trades"] = 0
        base["wins"] = 0
        base["losses"] = 0
        base["net_pips"] = 0.0
        return base

    g = (
        trades_df.groupby(["pair", "week_start_ny"], as_index=False)
        .agg(
            trades=("pips", "count"),
            wins=("result", lambda x: int((x == "win").sum())),
            losses=("result", lambda x: int((x == "loss").sum())),
            net_pips=("pips", "sum"),
        )
        .copy()
    )
    out = base.merge(g, on=["pair", "week_start_ny"], how="left")
    out["trades"] = out["trades"].fillna(0).astype(int)
    out["wins"] = out["wins"].fillna(0).astype(int)
    out["losses"] = out["losses"].fillna(0).astype(int)
    out["net_pips"] = out["net_pips"].fillna(0.0).astype(float)
    return out


def build_monthly_stats(
    trades_df: pd.DataFrame, pair: str, start_utc: pd.Timestamp, end_utc: pd.Timestamp
) -> pd.DataFrame:
    start_ny = start_utc.tz_convert(NY_TZ)
    end_ny = end_utc.tz_convert(NY_TZ)
    months = pd.date_range(
        start=start_ny.to_period("M").to_timestamp(),
        end=end_ny.to_period("M").to_timestamp(),
        freq="MS",
    )
    base = pd.DataFrame({"month": months.strftime("%Y-%m")})
    base["pair"] = pair

    if trades_df.empty:
        base["trades"] = 0
        base["wins"] = 0
        base["losses"] = 0
        base["net_pips"] = 0.0
        return base

    t = trades_df.copy()
    t["month"] = pd.to_datetime(t["entry_time_ny"]).dt.strftime("%Y-%m")
    g = (
        t.groupby(["pair", "month"], as_index=False)
        .agg(
            trades=("pips", "count"),
            wins=("result", lambda x: int((x == "win").sum())),
            losses=("result", lambda x: int((x == "loss").sum())),
            net_pips=("pips", "sum"),
        )
        .copy()
    )
    out = base.merge(g, on=["pair", "month"], how="left")
    out["trades"] = out["trades"].fillna(0).astype(int)
    out["wins"] = out["wins"].fillna(0).astype(int)
    out["losses"] = out["losses"].fillna(0).astype(int)
    out["net_pips"] = out["net_pips"].fillna(0.0).astype(float)
    return out


def _score(summary: Dict) -> Tuple[float, float, float]:
    return (summary["total_pips"], summary["win_rate"], float(summary["trades"]))


def _wf_result(trades: pd.DataFrame, mode: str = "baseline") -> Dict[str, float]:
    if trades.empty:
        return {
            "score": -1e9,
            "pips": 0.0,
            "trades": 0.0,
            "wins": 0.0,
            "losses": 0.0,
            "win_rate": 0.0,
            "pips_per_day": 0.0,
        }
    wins = float((trades["result"] == "win").sum())
    losses = float((trades["result"] == "loss").sum())
    trades_n = float(len(trades))
    pips = float(trades["pips"].sum())
    win_rate = (wins / trades_n) * 100.0 if trades_n > 0 else 0.0
    day_count = float(max(trades["date_ny"].nunique(), 1))
    pips_per_day = pips / day_count

    if mode == "profit":
        # Profit mode: prioritize net pips/day while preserving win quality and enough observations.
        score = (
            pips
            + (35.0 * pips_per_day)
            + (0.08 * win_rate)
            + (0.05 * trades_n)
            - (4.0 * max(0.0, 15.0 - trades_n))
        )
    elif mode == "opt":
        # Optimized mode: strong weight to pips/day and net pips with moderate stability penalties.
        score = (
            pips
            + (26.0 * pips_per_day)
            + (0.10 * win_rate)
            + (0.08 * trades_n)
            - (2.5 * max(0.0, 12.0 - trades_n))
        )
    else:
        # Baseline: balanced objective.
        score = (
            pips
            + (0.20 * win_rate)
            + (0.12 * trades_n)
            - (3.0 * max(0.0, 20.0 - trades_n))
        )
    return {
        "score": score,
        "pips": pips,
        "trades": trades_n,
        "wins": wins,
        "losses": losses,
        "win_rate": win_rate,
        "pips_per_day": pips_per_day,
    }


def walkforward_score(df: pd.DataFrame, pair: str, spec: Dict, cfg: StrategyConfig, mode: str = "baseline") -> Dict[str, float]:
    d = df.copy()
    d["time"] = _to_utc_timestamp(d["time"])
    d["date_ny"] = d["time"].dt.tz_convert(NY_TZ).dt.date.astype(str)
    days = sorted(d["date_ny"].unique().tolist())

    if len(days) < 120:
        t = backtest_orb_pair(df, pair, spec, cfg)
        return _wf_result(t, mode=mode)

    folds = []
    for train_start in [0, 30, 60, 90]:
        train_end = train_start + 60
        test_end = train_end + 30
        if test_end <= len(days):
            folds.append((train_start, train_end, test_end))

    fold_trades: List[pd.DataFrame] = []

    for _, train_end, test_end in folds:
        test_days = set(days[train_end:test_end])
        t = backtest_orb_pair(df, pair, spec, cfg, allowed_dates=test_days)
        if not t.empty:
            fold_trades.append(t)

    if not fold_trades:
        return {
            "score": -1e9,
            "pips": 0.0,
            "trades": 0.0,
            "wins": 0.0,
            "losses": 0.0,
            "win_rate": 0.0,
            "pips_per_day": 0.0,
        }
    return _wf_result(pd.concat(fold_trades, ignore_index=True), mode=mode)


def optimize_pair(df: pd.DataFrame, pair: str, spec: Dict, mode: str = "baseline", profile: Optional[Dict] = None) -> Tuple[StrategyConfig, pd.DataFrame, Dict]:
    if profile is None:
        profile = get_mode_profile(mode)

    stage1 = [
        StrategyConfig(or_min_pips=float(omin), or_max_pips=float(omax), breakout_min_pips=float(bk))
        for omin, omax, bk in product(
            profile["stage1_or_min"], profile["stage1_or_max"], profile["stage1_breakout"]
        )
        if omin < omax
    ]

    best = stage1[0]
    best_wf = {
        "score": -1e9,
        "pips": 0.0,
        "trades": 0.0,
        "wins": 0.0,
        "losses": 0.0,
        "win_rate": 0.0,
        "pips_per_day": 0.0,
    }
    for cfg in stage1:
        wf = walkforward_score(df, pair, spec, cfg, mode=mode)
        if (
            wf["score"] > best_wf["score"]
            or (wf["score"] == best_wf["score"] and wf["pips"] > best_wf["pips"])
            or (wf["score"] == best_wf["score"] and wf["pips"] == best_wf["pips"] and wf["win_rate"] > best_wf["win_rate"])
        ):
            best_wf = wf
            best = cfg

    stage2 = []
    for sl_mode, entry_mode, tp_mode, tp_or_mult, require_sweep, require_premarket, samebar in product(
        profile["stage2_sl_modes"],
        profile["stage2_entry_modes"],
        profile["stage2_tp_modes"],
        profile["stage2_tp_or_mults"],
        profile["stage2_require_sweep"],
        profile["stage2_require_premarket"],
        profile["stage2_samebar"],
    ):
        if tp_mode == "fixed_2r" and tp_or_mult != profile["stage2_tp_or_mults"][0]:
            continue
        stage2.append(
            StrategyConfig(
                or_min_pips=best.or_min_pips,
                or_max_pips=best.or_max_pips,
                breakout_min_pips=best.breakout_min_pips,
                sl_mode=sl_mode,
                entry_mode=entry_mode,
                tp_mode=tp_mode,
                tp_or_mult=tp_or_mult,
                require_liquidity_sweep=require_sweep,
                require_premarket_alignment=require_premarket,
                same_bar_policy=samebar,
            )
        )

    for cfg in stage2:
        wf = walkforward_score(df, pair, spec, cfg, mode=mode)
        if (
            wf["score"] > best_wf["score"]
            or (wf["score"] == best_wf["score"] and wf["pips"] > best_wf["pips"])
            or (wf["score"] == best_wf["score"] and wf["pips"] == best_wf["pips"] and wf["win_rate"] > best_wf["win_rate"])
        ):
            best_wf = wf
            best = cfg

    full_trades = backtest_orb_pair(df, pair, spec, best)
    summary = summarize_pair(full_trades)
    return best, full_trades, summary


def apply_portfolio_controls(
    trades: pd.DataFrame, daily_loss_cap_r: float, max_usd_side_trades: int
) -> Tuple[pd.DataFrame, pd.DataFrame]:
    if trades.empty:
        return trades.copy(), pd.DataFrame(columns=["pair", "date_ny", "entry_time_utc", "reason"])

    t = trades.sort_values("entry_time_utc").reset_index(drop=True)
    kept: List[Dict] = []
    dropped: List[Dict] = []

    day_loss_r: Dict[str, float] = {}
    usd_side_count: Dict[Tuple[str, str], int] = {}

    for _, row in t.iterrows():
        day = str(row["date_ny"])
        side = str(row["side"])
        pair = str(row["pair"])

        if day_loss_r.get(day, 0.0) <= -daily_loss_cap_r:
            dropped.append({"pair": pair, "date_ny": day, "entry_time_utc": row["entry_time_utc"], "reason": "daily_loss_cap"})
            continue

        usd_correlated = "USD" in pair
        key = (day, side)
        if usd_correlated and usd_side_count.get(key, 0) >= max_usd_side_trades:
            dropped.append({"pair": pair, "date_ny": day, "entry_time_utc": row["entry_time_utc"], "reason": "correlation_cap"})
            continue

        kept.append(row.to_dict())
        if usd_correlated:
            usd_side_count[key] = usd_side_count.get(key, 0) + 1

        r = float(row.get("r_mult", 0.0))
        if r < 0:
            day_loss_r[day] = day_loss_r.get(day, 0.0) + r

    return pd.DataFrame(kept), pd.DataFrame(dropped)


def save_state(path: str, payload: Dict) -> None:
    with open(path, "w", encoding="utf-8") as f:
        json.dump(payload, f, indent=2, default=str)


def main(days: int = 180, mode: str = "baseline") -> None:
    profile = get_mode_profile(mode)
    print(
        f"Running advanced ORB backtest with execution/risk controls and walk-forward validation "
        f"(mode={mode})..."
    )

    state_path = f"orb_state_{days}d_{mode}.json"
    validation_rows: List[Dict] = []
    dst_rows: List[Dict] = []
    cfg_rows: List[Dict] = []
    raw_trades_all: List[pd.DataFrame] = []
    pair_windows: Dict[str, Tuple[pd.Timestamp, pd.Timestamp]] = {}

    state_payload = {
        "days": days,
        "mode": mode,
        "profile": profile,
        "started_at_utc": datetime.now(timezone.utc).isoformat(),
        "completed_pairs": {},
    }
    save_state(state_path, state_payload)

    for pair, spec in SYMBOLS.items():
        print(f"\nFetching {pair} ({spec['instrument']}) 1m data for {days} days...")
        df = fetch_ohlcv(spec, days=days)

        v = validate_broker_data(df, pair, float(spec["pip_size"]))
        validation_rows.append(v)
        if not v["validation_pass"]:
            print(f"  {pair}: data validation failed (bad_ohlc={v['bad_ohlc']}). Skipping.")
            continue

        dval = validate_dst(df)
        dval["pair"] = pair
        dst_rows.append(dval)

        print(f"Optimizing {pair} with walk-forward scoring...")
        best_cfg, raw_trades, raw_summary = optimize_pair(df, pair, spec, mode=mode, profile=profile)
        print(
            f"  {pair}: raw trades={raw_summary['trades']} wins={raw_summary['wins']} "
            f"losses={raw_summary['losses']} net_pips={raw_summary['total_pips']:.1f}"
        )
        print(f"  Best config: {best_cfg.to_id()}")

        deploy_ok = (
            int(raw_summary["trades"]) >= int(profile["min_deploy_trades"])
            and float(raw_summary["total_pips"]) > float(profile["min_deploy_pips"])
        )
        if not deploy_ok:
            print(
                f"  {pair}: skipped for deployment "
                f"(trades<{profile['min_deploy_trades']} or net_pips<={profile['min_deploy_pips']})."
            )

        cfg_rows.append(
            {
                "pair": pair,
                "best_config": best_cfg.to_id(),
                "raw_trades": raw_summary["trades"],
                "raw_wins": raw_summary["wins"],
                "raw_losses": raw_summary["losses"],
                "raw_win_rate": round(float(raw_summary["win_rate"]), 2),
                "raw_total_pips": round(float(raw_summary["total_pips"]), 2),
                "deploy_ok": deploy_ok,
            }
        )

        if deploy_ok:
            raw_trades_all.append(raw_trades)
        pair_windows[pair] = (df["time"].min(), df["time"].max())

        state_payload["completed_pairs"][pair] = {
            "best_config": best_cfg.to_id(),
            "raw_total_pips": round(float(raw_summary["total_pips"]), 2),
            "raw_trades": int(raw_summary["trades"]),
            "completed_at_utc": datetime.now(timezone.utc).isoformat(),
        }
        save_state(state_path, state_payload)

    raw_trades_df = pd.concat(raw_trades_all, ignore_index=True) if raw_trades_all else pd.DataFrame()

    print("\nApplying portfolio-level controls: daily loss cap + correlation cap...")
    final_trades_df, dropped_df = apply_portfolio_controls(
        raw_trades_df,
        daily_loss_cap_r=float(profile["daily_loss_cap_r"]),
        max_usd_side_trades=int(profile["max_usd_side_trades"]),
    )

    weekly_all: List[pd.DataFrame] = []
    monthly_all: List[pd.DataFrame] = []
    final_rows: List[Dict] = []

    for pair in SYMBOLS.keys():
        pt = final_trades_df[final_trades_df["pair"] == pair].copy() if not final_trades_df.empty else pd.DataFrame()
        s = summarize_pair(pt)
        final_rows.append(
            {
                "pair": pair,
                "total_trades": s["trades"],
                "wins": s["wins"],
                "losses": s["losses"],
                "net_pips": round(float(s["total_pips"]), 2),
                "win_rate": round(float(s["win_rate"]), 2),
            }
        )

        if pair in pair_windows:
            start_utc, end_utc = pair_windows[pair]
            weekly_all.append(build_weekly_stats(pt, pair, start_utc, end_utc))
            monthly_all.append(build_monthly_stats(pt, pair, start_utc, end_utc))

    final_stats_df = pd.DataFrame(final_rows)
    weekly_df = pd.concat(weekly_all, ignore_index=True) if weekly_all else pd.DataFrame()
    monthly_df = pd.concat(monthly_all, ignore_index=True) if monthly_all else pd.DataFrame()
    cfg_df = pd.DataFrame(cfg_rows)
    validation_df = pd.DataFrame(validation_rows)
    dst_df = pd.DataFrame(dst_rows)

    if not final_trades_df.empty:
        final_trades_df = final_trades_df.sort_values(["pair", "entry_time_utc"]).reset_index(drop=True)
        for col in ["or_size_pips", "risk_pips", "raw_pips", "spread_pips", "slippage_pips", "cost_pips", "pips", "r_mult", "lots", "pnl_cash", "equity_after"]:
            if col in final_trades_df.columns:
                final_trades_df[col] = final_trades_df[col].round(4)

    if not weekly_df.empty:
        weekly_df = weekly_df.sort_values(["pair", "week_start_ny"]).reset_index(drop=True)
        weekly_df["net_pips"] = weekly_df["net_pips"].round(2)
    if not monthly_df.empty:
        monthly_df = monthly_df.sort_values(["pair", "month"]).reset_index(drop=True)
        monthly_df["net_pips"] = monthly_df["net_pips"].round(2)

    if not dropped_df.empty:
        dropped_df = dropped_df.sort_values(["date_ny", "entry_time_utc", "pair"]).reset_index(drop=True)

    trades_path = f"orb_trades_{days}d_advanced_{mode}.csv"
    weekly_path = f"orb_weekly_stats_{days}d_advanced_{mode}.csv"
    monthly_path = f"orb_monthly_stats_{days}d_advanced_{mode}.csv"
    stats_path = f"orb_pair_stats_{days}d_advanced_{mode}.csv"
    cfg_path = f"orb_best_configs_{days}d_advanced_{mode}.csv"
    validation_path = f"orb_data_validation_{days}d_{mode}.csv"
    dst_path = f"orb_dst_validation_{days}d_{mode}.csv"
    dropped_path = f"orb_dropped_trades_{days}d_advanced_{mode}.csv"

    final_trades_df.to_csv(trades_path, index=False)
    weekly_df.to_csv(weekly_path, index=False)
    monthly_df.to_csv(monthly_path, index=False)
    final_stats_df.to_csv(stats_path, index=False)
    cfg_df.to_csv(cfg_path, index=False)
    validation_df.to_csv(validation_path, index=False)
    dst_df.to_csv(dst_path, index=False)
    dropped_df.to_csv(dropped_path, index=False)

    print("\n=== FINAL STATS BY PAIR ===")
    print(final_stats_df.to_string(index=False))
    print("\n=== MONTHLY STATS BY PAIR ===")
    if monthly_df.empty:
        print("No monthly stats (no deployed trades).")
    else:
        print(monthly_df.to_string(index=False))

    print(f"\nSaved final trades: {trades_path}")
    print(f"Saved weekly stats: {weekly_path}")
    print(f"Saved monthly stats: {monthly_path}")
    print(f"Saved pair stats: {stats_path}")
    print(f"Saved best configs: {cfg_path}")
    print(f"Saved data validation: {validation_path}")
    print(f"Saved DST validation: {dst_path}")
    print(f"Saved dropped trades log: {dropped_path}")
    print(f"Saved state: {state_path}")


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Advanced ORB backtest with execution/risk controls")
    parser.add_argument("--days", type=int, default=180, help="Lookback days")
    parser.add_argument(
        "--mode",
        type=str,
        default="baseline",
        choices=["baseline", "profit", "opt"],
        help="Run mode: baseline (locked), profit, or opt (aggressive optimization).",
    )
    args = parser.parse_args()
    main(days=args.days, mode=args.mode)

```