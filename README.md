# trading-lab

A research and learning repository for exploring concepts, data, and models related to trading, approached from a software engineering perspective. The goal is not to build a system that generates automatic profits without validation, but to develop a rigorous process: understand markets, measure whether an idea has a real statistical edge before risking capital, and document the entire process, including what doesn't work, which is often as valuable as what does.

## Repository principles

1. **Everything is tested with data before trading real money.** No strategy moves to demo or live without a backtest that includes realistic costs and out-of-sample validation.
2. **The goal is positive expectancy over the long run, not guaranteed daily profits.** A strategy that appears to win consistently is often hiding tail risk (rare but catastrophic drawdowns).
3. **Reproducibility.** Every experiment must be re-runnable: versioned or downloadable data, explicit parameters, fixed seeds where applicable.
4. **Documenting negative results.** A folder of discarded strategies, with the rationale for discarding them, is as important as the ones that work.
5. **Learning capital, not investment capital.** During phases 1-3, no real money is used beyond the defined learning budget (USD 100-200).

---

## Progressive roadmap

### Phase 0 — Market fundamentals (no code)

Goal: establish the basic vocabulary and mechanics before implementing any tooling.

- [ ] Core concepts: spread, pip, lot, leverage, margin, swap.
- [ ] Order types: market, limit, stop, stop-loss, take-profit, trailing stop.
- [ ] Market sessions (London/NY/Asia) and their relevance to trade timing.
- [ ] Risk management: position sizing, % risk per trade, drawdown, risk/reward ratio (R-multiple).
- [ ] Resources: XTB Academy, TradingView (basic level), Investopedia ("Trading for Beginners").

**Exit criterion:** ability to read a chart and describe what happened in precise terms, without resorting to subjective interpretations.

---

### Phase 1 — Data: sourcing and cleaning market data

Goal: build a reproducible, self-owned historical data pipeline.

- [ ] Working environment: Docker container with Jupyter Lab + Python 3.11 (`docker compose up jupyter`), no dependencies installed on the host machine.
- [ ] Download OHLCV (open/high/low/close/volume) using [`yfinance`](https://github.com/ranaroussi/yfinance) for stocks/ETFs (e.g., SPY, QQQ) and forex pairs.
- [ ] For crypto/forex with finer granularity: [`ccxt`](https://github.com/ccxt/ccxt) (exchanges) or export historical data from MetaTrader/XTB.
- [ ] Storage in Parquet format, one file per symbol/timeframe.
- [ ] Data quality notebook: detect gaps, splits, missing data, timezone issues.

**Key technologies:** `pandas`, `pyarrow`/Parquet, `yfinance`, `ccxt`.

**Exit criterion:** a script or notebook that downloads and stores clean data for at least 2 instruments (e.g., EUR/USD and SPY) with 5-10 years of history.

---

### Phase 2 — Indicators and patterns

Goal: implement and visualize classic indicators, and measure whether candlestick patterns have predictive value.

- [ ] Technical indicators: moving averages (SMA/EMA), RSI, MACD, Bollinger Bands, ATR (for volatility/thresholds). Library: [`pandas-ta`](https://github.com/twopirllc/pandas-ta) or `TA-Lib`.
- [ ] Custom implementation of candlestick pattern detection (engulfing, hammer, doji, etc.), rather than relying solely on black-box libraries.
- [ ] Statistical analysis: for each detected pattern, compute the distribution of returns over the following N candles versus a random baseline, to determine whether there is signal or noise.
- [ ] Visualization of candlesticks and indicators with `mplfinance` or `plotly`.

**Key technologies:** `pandas-ta` / `TA-Lib`, `mplfinance`, `plotly`, `scipy.stats` for significance testing.

**Exit criterion:** a notebook that, given a candlestick pattern and an instrument, reports whether there is a statistically significant difference in subsequent returns versus chance.

---

### Phase 3 — Rigorous backtesting

Goal: turn an idea into an executable entry/exit rule and evaluate its performance honestly.

- [ ] Backtesting framework: [`vectorbt`](https://github.com/polakowo/vectorbt) (vectorized, efficient for exploring many combinations) or [`backtrader`](https://github.com/mementum/backtrader) (event-driven, closer to a real execution engine).
- [ ] Mandatory inclusion of realistic commission, spread, and slippage, based on actual broker conditions (XTB).
- [ ] Required metrics per strategy: win rate, expectancy (average R), max drawdown, Sharpe/Sortino ratio, number of trades (for statistical significance).
- [ ] **Walk-forward / out-of-sample validation**: split data into train (e.g., 2015-2022) and test (2023-2025). Optimize parameters only on train, validate on test without further adjustments.
- [ ] `experiments/` folder with one notebook or script per evaluated strategy, including discarded ones and the reasoning behind discarding them.

**Key technologies:** `vectorbt` or `backtrader`, `quantstats` for performance reports.

**Exit criterion:** 3 to 5 evaluated strategies with complete metrics and out-of-sample validation, documented (including the discarded ones).

---

### Phase 4 — Paper trading / demo account

Goal: run a validated strategy under simulated real-time conditions.

- [ ] Connect to an XTB demo account (via API if available) or simulate with live data from `yfinance`/`ccxt` via polling.
- [ ] Implement an execution loop: read data → evaluate signal → log simulated order → record everything.
- [ ] Logging/journal system: Django app (`Trade` model) backed by MariaDB, both running via `docker compose`.
- [ ] Monitoring dashboard based on Django views/admin over the journal data.

**Key technologies:** broker API (if applicable), `Django` + `MariaDB`, Docker containers.

**Exit criterion:** system running on a demo account for at least 4-8 weeks with automatic journaling, comparing live results against backtest projections.

---

### Phase 5 — Minimal real capital (USD 100-200)

Goal: validate the system with real money and real-world frictions (execution, latency, psychological factors).

- [ ] Progression conditional on Phase 4 results being consistent with the backtest.
- [ ] Same logging system as Phase 4, applied to real trades.
- [ ] Monthly review: compare real metrics against the backtest; any significant divergence should be treated as a signal, not expected variance.
- [ ] 3-month checkpoint: decide whether to scale (modestly), hold steady, or return to Phase 3 to iterate.

---

## Repository structure

```
trading-lab/
├── README.md
├── docker/
│   ├── docker-compose.yml      # jupyter + mariadb (+ django app in later phases)
│   ├── Dockerfile.jupyter      # image with pandas/vectorbt/etc.
│   └── Dockerfile.django       # journal/dashboard (phase 4+)
├── data/                        # downloaded data (or .gitignore + download script)
│   └── raw/, processed/
├── notebooks/                    # exploration, phases 0-2
│   ├── 01_fundamentals.ipynb
│   ├── 02_data_pipeline.ipynb
│   └── 03_candlestick_patterns.ipynb
├── src/
│   ├── data/                     # download and cleaning
│   ├── indicators/               # custom indicators
│   └── strategies/               # entry/exit logic
├── experiments/                   # one notebook/script per evaluated strategy
│   ├── 001_sma_crossover/
│   ├── 002_rsi_meanrev/
│   └── 003_engulfing_pattern/    # includes discarded strategies
├── journal/                        # Django app with trading journal models
├── docs/
│   ├── glossary.md
│   └── resources.md
└── requirements.txt
```

### Environment (`docker/`)

The entire environment runs in containers:

- **`jupyter` service**: image with Python, pandas, yfinance, pandas-ta, vectorbt/backtrader, and mplfinance. Mounts `notebooks/`, `src/`, and `experiments/` as volumes.
- **`db` service**: MariaDB for storing downloaded OHLCV data and the trading journal.
- **`app` service** (from Phase 4 onward): Django project for the journal and monitoring dashboard, connected to MariaDB.

`docker compose up` brings up the full environment without requiring any additional local installation beyond Docker.

---

## Technology stack

| Category | Tool | Rationale |
|---|---|---|
| Environment | Docker + docker compose | Reproducible, isolated environment |
| Historical data | `yfinance`, `ccxt` | Free coverage of stocks/ETFs/forex/crypto |
| Data handling | `pandas`, `pyarrow` | Standard for tabular analysis and efficient storage |
| Indicators | `pandas-ta` / `TA-Lib` | Industry standard |
| Visualization | `mplfinance`, `plotly` | Candlestick charts and indicators |
| Backtesting | `vectorbt`, `backtrader` | Vectorized vs. event-driven evaluation |
| Statistics | `scipy.stats`, `quantstats` | Significance testing and performance reports |
| Database | MariaDB | Storage for OHLCV data and journal |
| Journal / dashboard | Django + MariaDB | Trade logging and monitoring |

---

## Reference resources

- XTB Academy — market fundamentals.
- TradingView — charts and paper trading simulator.
- Investopedia — concepts and glossary.
- Marshall, Young & Rose (2006) — study on the efficacy of candlestick patterns, a reference for this repository's statistical validation approach.
- `vectorbt` and `backtrader` documentation.

---

## Disclaimer

This repository contains research and learning material. It does not constitute financial advice. Backtest results on historical data do not guarantee future results; the goal is to develop a quantitative validation process, not a guaranteed-return formula.
