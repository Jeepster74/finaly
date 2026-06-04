# Market Simulator — Design & Implementation

## Purpose

The simulator generates realistic-looking stock price movements without requiring an API key or network access. It is the default market data source for FinAlly. Prices evolve via Geometric Brownian Motion (GBM) with correlated tickers, realistic seed prices, and occasional random "event" shocks to keep the demo engaging.

---

## Why GBM?

Geometric Brownian Motion is the standard model behind the Black-Scholes options formula. It produces:

- **Log-normal** price distributions (prices can never go negative)
- **Multiplicative** returns (percentage moves are constant in expectation, not dollar moves)
- **Continuous compounding** (matches real market microstructure at short timescales)

The discrete-time GBM recurrence used here:

```
S(t+dt) = S(t) × exp((μ - σ²/2) × dt + σ × √dt × Z)
```

| Symbol | Name | Description |
|--------|------|-------------|
| `S(t)` | Current price | Price at tick t |
| `μ` (mu) | Drift | Annualized expected return (e.g., 0.05 = 5%/year) |
| `σ` (sigma) | Volatility | Annualized standard deviation of returns |
| `dt` | Time step | 0.5s as fraction of a trading year (~8.48×10⁻⁸) |
| `Z` | Normal draw | Standard normal random variable (correlated across tickers) |

With `dt` this small, each tick produces sub-cent moves that accumulate naturally over a session — no manual scaling needed.

---

## Time Step Calibration

```python
TRADING_SECONDS_PER_YEAR = 252 * 6.5 * 3600  # = 5,896,800 seconds
DEFAULT_DT = 0.5 / TRADING_SECONDS_PER_YEAR   # = 8.48e-8
```

This maps a 500ms wall-clock tick to its proportion of a trading year, so `σ = 0.22` (AAPL's historical annual volatility) naturally produces moves of the right scale without any fudge factors.

---

## Correlation Model

Real stocks move together — tech stocks especially. The simulator captures this via a Cholesky decomposition of a correlation matrix.

### Correlation Groups

| Group | Tickers | Intra-group ρ |
|-------|---------|---------------|
| Tech | AAPL, GOOGL, MSFT, AMZN, META, NVDA, NFLX | 0.60 |
| Finance | JPM, V | 0.50 |
| Cross-sector / unknown | any pair across groups | 0.30 |
| TSLA (special) | TSLA with anything | 0.30 |

TSLA is in the tech group but intentionally gets low correlation — it trades on its own narrative.

### Cholesky Decomposition

```python
# Build the n×n correlation matrix
corr = np.eye(n)
for i in range(n):
    for j in range(i + 1, n):
        rho = pairwise_correlation(tickers[i], tickers[j])
        corr[i, j] = corr[j, i] = rho

# Decompose: corr = L @ L.T
L = np.linalg.cholesky(corr)

# At each tick: transform independent draws into correlated ones
z_independent = np.random.standard_normal(n)
z_correlated  = L @ z_independent
```

The Cholesky matrix `L` is rebuilt whenever tickers are added or removed — O(n²) but n < 50, so it's fast enough.

### Why Cholesky?

If we applied GBM independently per ticker, they'd be uncorrelated and the simulation would look unrealistic (AAPL up 1%, GOOGL down 0.8%, MSFT down 0.5% — all over the place simultaneously). With Cholesky, all tech stocks share ~60% of their random draw, producing the co-movement visible in real markets.

---

## Random Event Shocks

```python
event_probability: float = 0.001  # per tick per ticker
```

At each tick, each ticker has a 0.1% chance of a sudden 2–5% shock (up or down):

```python
if random.random() < self._event_prob:
    shock_magnitude = random.uniform(0.02, 0.05)
    shock_sign = random.choice([-1, 1])
    self._prices[ticker] *= 1 + shock_magnitude * shock_sign
```

With 10 tickers at 2 ticks/second, expect roughly one event every 50 seconds on average — frequent enough to keep the UI lively, rare enough to not dominate the trend.

---

## Per-Ticker Parameters

Defined in `backend/app/market/seed_prices.py`:

| Ticker | Seed Price | σ (volatility) | μ (drift) | Notes |
|--------|-----------|----------------|-----------|-------|
| AAPL | $190 | 0.22 | 0.05 | Stable large-cap |
| GOOGL | $175 | 0.25 | 0.05 | |
| MSFT | $420 | 0.20 | 0.05 | Lowest vol in tech |
| AMZN | $185 | 0.28 | 0.05 | |
| TSLA | $250 | 0.50 | 0.03 | Highest vol, lower drift |
| NVDA | $800 | 0.40 | 0.08 | High vol, strong drift |
| META | $500 | 0.30 | 0.05 | |
| JPM | $195 | 0.18 | 0.04 | Low vol (bank) |
| V | $280 | 0.17 | 0.04 | Lowest vol overall |
| NFLX | $600 | 0.35 | 0.05 | |

Dynamically added tickers (not in the table) get default parameters: `σ=0.25, μ=0.05` and a random seed price between $50–$300.

---

## Code Structure

### `GBMSimulator` (pure math, no async)

Lives in `backend/app/market/simulator.py`. Owns price state and the step function.

```python
class GBMSimulator:
    TRADING_SECONDS_PER_YEAR = 252 * 6.5 * 3600
    DEFAULT_DT = 0.5 / TRADING_SECONDS_PER_YEAR

    def __init__(self, tickers: list[str], dt: float = DEFAULT_DT,
                 event_probability: float = 0.001) -> None:
        # _tickers: list[str]            — ordered ticker list
        # _prices: dict[str, float]      — current price per ticker
        # _params: dict[str, dict]       — sigma/mu per ticker
        # _cholesky: np.ndarray | None   — Cholesky factor of correlation matrix

    def step(self) -> dict[str, float]:
        """Advance all tickers by one dt. Returns {ticker: new_price}.
        This is the hot path — called every 500ms."""

    def add_ticker(self, ticker: str) -> None:
        """Add ticker, rebuild Cholesky."""

    def remove_ticker(self, ticker: str) -> None:
        """Remove ticker, rebuild Cholesky."""

    def get_price(self, ticker: str) -> float | None: ...
    def get_tickers(self) -> list[str]: ...
```

`step()` flow:
1. Draw `n` independent standard normal values via `np.random.standard_normal(n)`
2. Multiply by `L` (Cholesky) to get correlated draws
3. For each ticker: apply GBM formula, optionally apply random shock
4. Return `{ticker: rounded_price}` dict

### `SimulatorDataSource` (async adapter)

Wraps `GBMSimulator` in an asyncio background task and writes to `PriceCache`.

```python
class SimulatorDataSource(MarketDataSource):
    def __init__(self, price_cache: PriceCache,
                 update_interval: float = 0.5,
                 event_probability: float = 0.001) -> None:
        # _cache: PriceCache
        # _interval: float
        # _sim: GBMSimulator | None
        # _task: asyncio.Task | None

    async def start(self, tickers: list[str]) -> None:
        # 1. Create GBMSimulator with tickers
        # 2. Seed PriceCache immediately (so SSE has data from tick 0)
        # 3. Launch _run_loop() as asyncio.Task

    async def stop(self) -> None:
        # Cancel and await the background task (idempotent)

    async def add_ticker(self, ticker: str) -> None:
        # Forward to GBMSimulator.add_ticker()
        # Immediately seed cache with initial price

    async def remove_ticker(self, ticker: str) -> None:
        # Forward to GBMSimulator.remove_ticker()
        # Evict from PriceCache

    async def _run_loop(self) -> None:
        while True:
            prices = self._sim.step()
            for ticker, price in prices.items():
                self._cache.update(ticker=ticker, price=price)
            await asyncio.sleep(self._interval)
```

---

## Startup Sequence

```
SimulatorDataSource.start(["AAPL", "GOOGL", ...])
  │
  ├── GBMSimulator.__init__(tickers)
  │     ├── _add_ticker_internal() for each ticker (sets seed price + params)
  │     └── _rebuild_cholesky()   (builds L from correlation matrix)
  │
  ├── For each ticker: cache.update(ticker, seed_price)
  │     → PriceCache now has initial prices; SSE can serve immediately
  │
  └── asyncio.create_task(_run_loop())
        └── every 500ms:
              GBMSimulator.step() → dict[str, float]
              for each price: cache.update(ticker, price)
```

---

## Adding a Ticker at Runtime

```
await source.add_ticker("PYPL")
  │
  ├── GBMSimulator.add_ticker("PYPL")
  │     ├── Appends to _tickers list
  │     ├── Seeds _prices["PYPL"] = random(50, 300)
  │     ├── Sets _params["PYPL"] = DEFAULT_PARAMS
  │     └── _rebuild_cholesky()  ← n increased by 1
  │
  └── cache.update("PYPL", seed_price)
        → Ticker available in SSE stream immediately
```

---

## Testing

Tests live in `backend/tests/market/`:

```bash
cd backend
uv run --extra dev pytest tests/market/test_simulator.py -v
uv run --extra dev pytest tests/market/test_simulator_source.py -v
```

Key test assertions:

```python
# GBM prices are always positive
sim = GBMSimulator(["AAPL"])
for _ in range(1000):
    prices = sim.step()
    assert prices["AAPL"] > 0

# Correlation: tech stocks should move in same direction more than 50% of ticks
sim = GBMSimulator(["AAPL", "MSFT"])
same_direction = sum(
    1 for _ in range(10000)
    if (sim.step()["AAPL"] > sim._prices["AAPL"]) ==
       (sim.step()["MSFT"] > sim._prices["MSFT"])
)
assert same_direction / 10000 > 0.5

# Add/remove ticker without crashing
sim.add_ticker("PYPL")
assert "PYPL" in sim.get_tickers()
sim.remove_ticker("PYPL")
assert "PYPL" not in sim.get_tickers()
```

---

## Demo

The simulator ships with a terminal dashboard demo:

```bash
cd backend
uv run market_data_demo.py
```

Displays a live Rich table of all 10 default tickers with real-time price updates, change percentages, and directional indicators — useful for verifying simulator behavior before wiring up the full frontend.

---

## Configuration Reference

| Parameter | Default | Set via | Description |
|-----------|---------|---------|-------------|
| `update_interval` | `0.5` | Constructor | Seconds between GBM steps |
| `event_probability` | `0.001` | Constructor | Per-tick shock probability (0.0–1.0) |
| `dt` | `~8.48e-8` | `GBMSimulator` | Time step as fraction of trading year |
| Seed prices | See table | `seed_prices.py` | Starting price per known ticker |
| Ticker params | See table | `seed_prices.py` | Per-ticker `sigma` and `mu` |
| Default params | `σ=0.25, μ=0.05` | `seed_prices.py` | Used for unknown/new tickers |
