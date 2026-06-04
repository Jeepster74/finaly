# Market Data Interface — FinAlly

## Purpose

This document describes the unified market data interface used by the FinAlly backend. All downstream code (SSE streaming, portfolio valuation, trade execution) is decoupled from the data source. The same interface is implemented by both the GBM simulator and the Massive API client.

---

## Architecture

```
┌───────────────────────────────────────────────────────┐
│  FastAPI Application                                  │
│                                                       │
│  create_market_data_source(cache)  ← factory          │
│        │                                              │
│        ├── MASSIVE_API_KEY set? → MassiveDataSource   │
│        └── otherwise            → SimulatorDataSource │
│                                                       │
│  Both write to: PriceCache (thread-safe, in-memory)  │
│                                                       │
│  SSE /api/stream/prices  ← reads PriceCache           │
│  GET /api/portfolio      ← reads PriceCache           │
│  POST /api/portfolio/trade ← reads PriceCache         │
└───────────────────────────────────────────────────────┘
```

The factory pattern means zero conditional logic in application code. Sources are selected once at startup; everything downstream sees only `PriceCache`.

---

## Module Layout

```
backend/app/market/
├── __init__.py          # Public re-exports
├── models.py            # PriceUpdate dataclass
├── cache.py             # PriceCache (thread-safe in-memory store)
├── interface.py         # MarketDataSource abstract base class
├── factory.py           # create_market_data_source() factory
├── simulator.py         # GBMSimulator + SimulatorDataSource
├── massive_client.py    # MassiveDataSource (Massive REST API)
├── seed_prices.py       # Starting prices + per-ticker GBM parameters
└── stream.py            # FastAPI SSE router (reads PriceCache)
```

---

## Public Imports

```python
from app.market import (
    PriceCache,
    PriceUpdate,
    MarketDataSource,
    create_market_data_source,
    create_stream_router,
)
```

---

## Core Types

### `PriceUpdate`

Immutable frozen dataclass. The atomic unit of market data in FinAlly.

```python
@dataclass(frozen=True, slots=True)
class PriceUpdate:
    ticker: str
    price: float
    previous_price: float
    timestamp: float          # Unix seconds

    # Computed properties (no storage overhead)
    change: float             # price - previous_price, rounded to 4dp
    change_percent: float     # % change, rounded to 4dp
    direction: str            # "up" | "down" | "flat"

    def to_dict(self) -> dict: ...  # JSON-safe dict for SSE/API responses
```

**`to_dict()` output:**
```json
{
  "ticker": "AAPL",
  "price": 190.50,
  "previous_price": 190.25,
  "timestamp": 1707580800.0,
  "change": 0.25,
  "change_percent": 0.1314,
  "direction": "up"
}
```

---

### `PriceCache`

Thread-safe in-memory store. One writer (the active data source), many readers.

```python
cache = PriceCache()

# Write
update = cache.update(ticker="AAPL", price=190.50)
update = cache.update(ticker="AAPL", price=191.00, timestamp=1707580800.0)

# Read
update: PriceUpdate | None = cache.get("AAPL")
price: float | None = cache.get_price("AAPL")
all_prices: dict[str, PriceUpdate] = cache.get_all()

# Remove
cache.remove("AAPL")

# SSE change detection (monotonically incrementing integer)
version: int = cache.version
```

**`version` property:** Increments on every `update()` call. The SSE generator uses this to detect changes without polling the full dict on every loop tick.

---

### `MarketDataSource` (Abstract Interface)

```python
class MarketDataSource(ABC):
    async def start(self, tickers: list[str]) -> None: ...
    async def stop(self) -> None: ...
    async def add_ticker(self, ticker: str) -> None: ...
    async def remove_ticker(self, ticker: str) -> None: ...
    def get_tickers(self) -> list[str]: ...
```

**Lifecycle contract:**

| Step | Method | Notes |
|------|--------|-------|
| Startup | `await source.start(tickers)` | Launches background task, seeds cache immediately |
| User adds ticker | `await source.add_ticker("TSLA")` | Cache populated on next poll cycle |
| User removes ticker | `await source.remove_ticker("TSLA")` | Evicted from cache immediately |
| Shutdown | `await source.stop()` | Cancels background task, idempotent |

---

## Implementations

### `SimulatorDataSource`

Backed by `GBMSimulator`. Runs an asyncio background task calling `GBMSimulator.step()` every 500ms.

```python
from app.market.simulator import SimulatorDataSource

source = SimulatorDataSource(
    price_cache=cache,
    update_interval=0.5,      # seconds between steps
    event_probability=0.001,  # ~0.1% shock chance per tick per ticker
)
await source.start(["AAPL", "GOOGL", "MSFT"])
```

No external dependencies. Works offline. Deterministic seed prices.

---

### `MassiveDataSource`

Backed by the Massive REST API. Runs an asyncio background task that calls `client.get_snapshot_all()` in a thread (SDK is synchronous) every `poll_interval` seconds.

```python
from app.market.massive_client import MassiveDataSource

source = MassiveDataSource(
    api_key="YOUR_MASSIVE_API_KEY",
    price_cache=cache,
    poll_interval=15.0,   # 15s = safe for free tier (5 req/min)
)
await source.start(["AAPL", "GOOGL", "MSFT"])
```

**Poll interval guidance:**

| Plan | Interval | Rationale |
|------|----------|-----------|
| Free/Developer | 15s | 5 req/min limit, 15s leaves buffer |
| Starter+ | 5–10s | Unlimited calls, delay is data lag |
| Advanced/Business | 2–5s | Real-time data, higher throughput |

**Timestamp handling:** Massive returns `last_trade.timestamp` in Unix milliseconds. `MassiveDataSource` divides by 1000 before storing in `PriceCache` (which expects Unix seconds).

**Thread safety:** The Massive SDK's `RESTClient` is synchronous. All calls run via `asyncio.to_thread()` to avoid blocking the FastAPI event loop.

**Error behavior:** API errors (401, 429, network failures) are caught, logged at ERROR level, and swallowed — the poll loop retries on the next interval. The cache retains stale-but-valid prices rather than going empty on transient failures.

---

## Factory

```python
from app.market.factory import create_market_data_source

# Returns MassiveDataSource if MASSIVE_API_KEY is set and non-empty,
# otherwise SimulatorDataSource.
source = create_market_data_source(price_cache)
```

```python
# factory.py — full implementation
import os
from .cache import PriceCache
from .interface import MarketDataSource
from .massive_client import MassiveDataSource
from .simulator import SimulatorDataSource

def create_market_data_source(price_cache: PriceCache) -> MarketDataSource:
    api_key = os.environ.get("MASSIVE_API_KEY", "").strip()
    if api_key:
        return MassiveDataSource(api_key=api_key, price_cache=price_cache)
    return SimulatorDataSource(price_cache=price_cache)
```

---

## SSE Streaming Router

```python
from app.market import create_stream_router

# Endpoint: GET /api/stream/prices  (text/event-stream)
router = create_stream_router(price_cache)
app.include_router(router)
```

The SSE generator sends all prices every 500ms when the cache `version` has changed since the last send. Event format:

```
retry: 1000

data: {"AAPL": {"ticker": "AAPL", "price": 190.50, ...}, "GOOGL": {...}, ...}

data: {"AAPL": {"ticker": "AAPL", "price": 190.75, ...}, "GOOGL": {...}, ...}
```

Client-side (JavaScript):
```javascript
const es = new EventSource("/api/stream/prices");
es.onmessage = (event) => {
  const prices = JSON.parse(event.data);
  // prices["AAPL"].price, prices["AAPL"].direction, etc.
};
```

---

## Application Startup / Shutdown (FastAPI lifespan)

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.market import PriceCache, create_market_data_source, create_stream_router
from app.db import get_watchlist_tickers  # your DB helper

price_cache = PriceCache()

@asynccontextmanager
async def lifespan(app: FastAPI):
    tickers = await get_watchlist_tickers(user_id="default")
    source = create_market_data_source(price_cache)
    await source.start(tickers)
    app.state.market_source = source
    yield
    await source.stop()

app = FastAPI(lifespan=lifespan)
app.include_router(create_stream_router(price_cache))
```

---

## Watchlist API Integration

When the user adds or removes a ticker via the REST API, the route handler must also update the live market source:

```python
@router.post("/api/watchlist")
async def add_ticker(body: AddTickerRequest, request: Request):
    ticker = body.ticker.upper().strip()
    # 1. Persist to DB
    await db_add_watchlist_ticker(user_id="default", ticker=ticker)
    # 2. Register with live data source
    source: MarketDataSource = request.app.state.market_source
    await source.add_ticker(ticker)
    return {"ticker": ticker}

@router.delete("/api/watchlist/{ticker}")
async def remove_ticker(ticker: str, request: Request):
    ticker = ticker.upper()
    await db_remove_watchlist_ticker(user_id="default", ticker=ticker)
    source: MarketDataSource = request.app.state.market_source
    await source.remove_ticker(ticker)
    return {"ticker": ticker}
```

---

## Default Tickers

Seeded at startup from `app/market/seed_prices.py`:

```python
SEED_PRICES = {
    "AAPL": 190.00, "GOOGL": 175.00, "MSFT": 420.00,
    "AMZN": 185.00, "TSLA": 250.00, "NVDA": 800.00,
    "META": 500.00, "JPM": 195.00,  "V":    280.00,
    "NFLX": 600.00,
}
```

For dynamically added tickers not in `SEED_PRICES`, the simulator generates a random starting price between $50–$300.

---

## Adding a New Data Source

To add a third provider (e.g., Alpaca, Yahoo Finance), implement `MarketDataSource`:

```python
from app.market.interface import MarketDataSource
from app.market.cache import PriceCache

class AlpacaDataSource(MarketDataSource):
    def __init__(self, api_key: str, cache: PriceCache) -> None: ...
    async def start(self, tickers: list[str]) -> None: ...
    async def stop(self) -> None: ...
    async def add_ticker(self, ticker: str) -> None: ...
    async def remove_ticker(self, ticker: str) -> None: ...
    def get_tickers(self) -> list[str]: ...
```

Update `factory.py` to select it via an environment variable. No other code changes required.
