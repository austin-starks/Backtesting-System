# Backtesting-System

An event-driven backtesting and forward-testing engine for stock and options trading strategies, written in Python.

You describe a strategy as a set of buying and selling **conditions**, attach it to a **portfolio**, and the engine replays the market day by day (at the open and at the close), placing trades whenever your conditions are met. Options pricing comes from historical contract data, so a strategy that trades calls, puts and debit spreads is simulated against real option prices instead of an approximation.

## Features

- **Strategy-as-configuration.** A strategy is a `HoldingsStrategy` with a name, a list of tickers, an asset type, allocation rules and a set of conditions. Several strategies can run against the same portfolio at once.
- **Composable conditions.** Buying and selling rules are small `Condition` classes with an `is_true(date, time)` method, so new signals are easy to add.
  - `IsLowForPeriod` and `IsHighForPeriod`: the price is at a low or high for a rolling window, with an optional standard-deviation band
  - `NegaEndIsUpNPercent`: the losing leg of a position is up a target percentage
  - `HasPosaEndThatsBooming`: the winning leg of a position has run past a target gain
  - Forward testing adds `IsUpNPercent`, `IsDownNPercent` and `HasMoreBuyToOpen`
- **Options and spreads.** Buy single calls or puts, or open debit spreads, choosing strikes relative to the current price (`strikes_above`), the spread width and the expiration (weekly, monthly or two-monthly). Expired contracts are liquidated automatically.
- **Realistic portfolio accounting.** Starting cash, per-trade fees, buying power, maximum allocation per ticker, buying and selling cooldowns, and an optional rule to only sell at a profit.
- **Market calendar aware.** Trading days skip weekends and US market holidays.
- **Results you can see.** Portfolio value is recorded at every step and plotted when the backtest finishes, and every run writes a detailed log.
- **Forward testing.** The same condition model runs on live daily data in `forwardtesting/`, so a strategy can be paper-traded after it is backtested.

## How it works

```
for each trading day between start_date and end_date:
    for time in [Open, Close]:
        update the portfolio value
        for each strategy:
            if its buying conditions are met  -> buy  (stocks, options or spreads)
            if its selling conditions are met -> sell
plot the portfolio history and log a final snapshot
```

- `BacktestingState` owns the clock, the portfolio and the active strategies.
- `Portfolio` handles position sizing, buying power, fees, option expiration and liquidation.
- `Holdings` tracks each position and fetches its price history, caching every download to CSV so repeated runs are fast.

## Example

```python
portfolio = State.Portfolio(initial_cash=10000, trading_fees=5.00)
state = State.BacktestingState(["NVDA"], portfolio, start, State.Resolution.Daily)

# Buy call debit spreads when NVDA is at a 5-week low
calls = State.HoldingsStrategy(
    "Going long at lows", ["NVDA"], assets=State.Assets.Options,
    buying_allocation=3, maximum_allocation_per_stock=0.25,
    start_with_spreads=True, expiration_length=State.OptionLength.Monthly)
calls.set_buying_conditions(Conditions.IsLowForPeriod(portfolio, sd=0, week_length=5))
state.add_strategy(calls)

backtest(["NVDA"], "2020-01-01", "2020-07-01", State.Resolution.Daily, "all", state)
```

`Backtesting.py` ships with a three-strategy example on NVDA: call spreads at lows, put spreads at highs, and a rule that takes profit on the losing leg once it recovers.

## Getting started

Requires Python 3.7+.

```bash
git clone https://github.com/austin-starks/Backtesting-System.git
cd Backtesting-System
pip install pandas pandas-datareader matplotlib requests pytz holidays

# Historical option prices come from the Tradier API
export TRADIER_API_KEY="Bearer <your sandbox token>"

cd backtesting
mkdir -p logs price_data/daily price_data/options
python Backtesting.py
```

Daily stock prices are downloaded automatically and cached in `price_data/daily/`. Option price histories are cached in `price_data/options/`. Hourly Bitcoin data for crypto backtests is available from [CryptoDataDownload](https://www.cryptodatadownload.com).

## Project structure

```
Backtesting-System/
├── backtesting/
│   ├── Backtesting.py     # the backtest loop and example strategies
│   ├── State.py           # BacktestingState, Portfolio, Holdings, HoldingsStrategy, Time
│   ├── Conditions.py      # buying and selling conditions
│   ├── Helper.py          # logging helpers
│   └── tradier.py         # Tradier options data example
├── forwardtesting/
│   ├── Forwardtesting.py  # runs strategies on live daily data
│   ├── Conditions.py
│   └── State.py
└── Analysis/
    └── daily_returns.py   # daily returns of a portfolio against SPY
```

## Roadmap

- Intraday (hourly and minute) resolution for stocks and options
- Strategy optimization over condition parameters
- Credit spreads and multi-leg options strategies
- Live order execution through a brokerage API

## Disclaimer

This project is for research and education. Backtested results do not guarantee future performance, and nothing here is financial advice.
