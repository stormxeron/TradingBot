# Kraken Dynamic Grid Trading Bot (Python)

A Python grid trading engine for Kraken spot markets. It places buy and sell limit orders around the current price, sizes the grid with ATR-based volatility, and keeps its state on disk so it can recover after a crash or restart.

> **Disclaimer:** Personal project for learning and experimentation. Not financial advice. Trading can lose money. Test with small amounts first.

## Features

- **Dynamic grid:** places N buy and N sell limit orders around the price, with spacing based on the Average True Range (ATR) of recent OHLC candles.
- **Volatility-aware spacing:** classifies the market as low or high volatility and adjusts the profit gap, with a configurable minimum profit gap.
- **Trend bias:** uses a moving average to detect short-term trend and can weight the grid towards one side.
- **Re-centering:** moves the grid when price drifts a set number of ATRs from the centre.
- **Position and profit tracking:** tracks managed orders, fills, accumulated profit, and fees, with `Decimal` arithmetic for precision.
- **Crash-safe state:** saves managed orders and bot state to JSON files and restores them on startup.
- **Optional upgrade modules** (`upgrades/`): momentum analysis, capital efficiency, virtual leverage, and a safety monitor with emergency shutdown. They are switched on in the config.
- **Logging and error handling:** activity and errors go to a log file, API calls are wrapped for retry and rate-limit safety, and the bot can cancel orders on a fatal error.

## How it works

1. `Bot.py` sets up the initial grid from your available balance and saves the placed orders.
2. `DynamicGrid_engine.py` runs the monitoring loop, which every `CHECK_INTERVAL_SECONDS` checks for fills, replaces filled orders, and recalculates spacing.
3. State is written after changes, so a restart reconciles the saved orders with Kraken.
4. `utils.py` holds the helpers: Kraken API calls, ATR and moving average, precision handling, and logging.

## Project structure

| File | Purpose |
|---|---|
| `Bot.py` | Initial grid placement |
| `DynamicGrid_engine.py` | Main monitoring and order management loop |
| `utils.py` | Kraken helpers and indicators |
| `state_loaders.py` | JSON state load and save, including Decimal handling |
| `upgrades/` | Optional strategy and safety modules |
| `Portfolio_Tracker.py`, `Profit_calculator.py`, `Performance_attribute_analyzer.py` | Portfolio value, profit, and performance reporting |
| `kraken_order_check.py`, `cleanup_script.py` | Order reconciliation and cleanup tools |
| `ETH/` | Separate configuration and copy of the bot for an ETH pair |
| `test_*.py`, `KrakenTest.py` | Test and diagnostic scripts |

## Setup

1. Python [version] and a Kraken account.
2. Install dependencies:

```bash
pip install python-kraken-sdk requests
```

3. Create `config.py` from `config.example.py` and add your own Kraken API key and secret. `config.py` is in `.gitignore`. Never commit keys.
4. Create the API key with the minimum permissions the bot needs, and **withdrawals disabled**.

## Configuration

Key settings in `config.py`:

| Setting | Meaning |
|---|---|
| `TRADING_PAIR` | Kraken pair to trade |
| `NUM_GRID_LEVELS` | Buy and sell orders on each side |
| `MIN_PROFIT_GAP_PERCENT` | Minimum gap between orders |
| `ATR_WINDOW`, `ATR_INTERVAL_MINUTES`, `ATR_MULTIPLIER` | Volatility-based spacing |
| `TREND_FILTER_MA_WINDOW`, `GRID_ASYMMETRY_BIAS` | Trend filter and grid bias |
| `TRAILING_ATR_THRESHOLD`, `MIN_RECENTER_PERCENT` | Re-centering triggers |
| `BUDGET_UTILIZATION_CAP` | Share of balance used for the grid |
| `ESTIMATED_FEE_RATE` | Fee reserve |
| `CHECK_INTERVAL_SECONDS` | How often to check for fills |
| `ENABLE_UPGRADES` and related flags | Turn upgrade modules on or off |

## Usage

```bash
python Bot.py                    # place the initial grid
python DynamicGrid_engine.py     # run the monitoring loop
```

## Limitations

- Single exchange (Kraken), one pair per instance.
- [Not backtested on historical data. Remove this line if you have.]
- Grid strategies can lose money in strong trends. Exchange outages and rate limits can delay orders.

## Tech

Python, Kraken API (python-kraken-sdk), Decimal arithmetic, JSON state persistence