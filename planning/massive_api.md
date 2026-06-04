# Massive API Reference (formerly Polygon.io)

## Overview

Massive (https://massive.com) is the rebranded Polygon.io. The Python SDK package is `massive` and the import namespace is `massive`. The REST client, models, and enums are wire-compatible with the original Polygon Python client.

**Base URL:** `https://api.massive.com`

**Authentication:** API key passed as `apiKey` query parameter or via the SDK constructor.

---

## Installation

```bash
pip install -U massive
```

Requires Python ≥ 3.9.

---

## Authentication

```python
from massive import RESTClient

client = RESTClient(api_key="YOUR_MASSIVE_API_KEY")
```

Enable debug mode to inspect requests/responses during development:

```python
client = RESTClient(api_key="YOUR_MASSIVE_API_KEY", trace=True, verbose=True)
```

---

## Rate Limits by Plan

| Plan | Requests/min | Real-time data | Recommended poll interval |
|------|-------------|----------------|--------------------------|
| Free/Developer | 5 | 15-minute delay | 60s |
| Starter | unlimited | 15-minute delay | 15s |
| Advanced | unlimited | Real-time | 2–5s |
| Business | unlimited | Real-time + FMV | 2–5s |

The free tier cap of 5 req/min means one request every 12s minimum. Use 15s intervals to stay safe.

---

## Core Endpoints Used by FinAlly

### 1. Full Market Snapshot (primary polling endpoint)

**`GET /v2/snapshot/locale/us/markets/stocks/tickers`**

Retrieves a snapshot for a comma-separated list of tickers in a single call. This is the most efficient endpoint for polling multiple tickers — one call covers the entire watchlist.

**Query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tickers` | string | No | Comma-separated ticker list (e.g., `AAPL,GOOGL,MSFT`). Omit for entire market. |
| `include_otc` | boolean | No | Include OTC securities (default: false) |

**Python SDK:**

```python
from massive import RESTClient
from massive.rest.models import SnapshotMarketType

client = RESTClient(api_key="YOUR_KEY")

# Fetch snapshots for specific tickers
snapshots = client.get_snapshot_all(
    market_type=SnapshotMarketType.STOCKS,
    tickers=["AAPL", "GOOGL", "MSFT"],
)

for snap in snapshots:
    print(snap.ticker)                          # "AAPL"
    print(snap.last_trade.price)                # 190.50
    print(snap.last_trade.timestamp)            # Unix ms: 1707580800000
    print(snap.todays_change)                   # 2.34
    print(snap.todays_change_perc)              # 1.25
    print(snap.day.open, snap.day.close)        # Day OHLCV
    print(snap.last_quote.bid_price)            # Best bid
    print(snap.last_quote.ask_price)            # Best ask
```

**Response schema (per ticker object):**

| Field | Type | Description |
|-------|------|-------------|
| `ticker` | string | Exchange symbol (e.g., `"AAPL"`) |
| `last_trade.price` | float | Last trade price |
| `last_trade.timestamp` | int | Unix milliseconds |
| `last_trade.size` | float | Shares in last trade |
| `last_quote.bid_price` | float | Current best bid |
| `last_quote.ask_price` | float | Current best ask |
| `last_quote.bid_size` | float | Shares at bid |
| `last_quote.ask_size` | float | Shares at ask |
| `day.open` | float | Opening price |
| `day.high` | float | Day high |
| `day.low` | float | Day low |
| `day.close` | float | Most recent close (intraday) |
| `day.volume` | float | Shares traded today |
| `day.vwap` | float | Volume-weighted average price |
| `prev_day.close` | float | Previous session close |
| `todays_change` | float | Price change vs. prev close |
| `todays_change_perc` | float | % change vs. prev close |
| `updated` | int | Epoch nanoseconds of last update |
| `fmv` | float | Fair market value (Business plan only) |

---

### 2. Last Trade (single ticker)

**`GET /v2/last/trade/{stockTicker}`**

```python
trade = client.get_last_trade(ticker="AAPL")
print(trade.price)      # Last trade price
print(trade.size)       # Shares
print(trade.timestamp)  # Unix nanoseconds
```

Use this for a one-off price check. For streaming multiple tickers, use the snapshot endpoint.

---

### 3. Last Quote (single ticker)

**`GET /v2/last/nbbo/{stockTicker}`**

```python
quote = client.get_last_quote(ticker="AAPL")
print(quote.bid_price)   # Best bid
print(quote.ask_price)   # Best ask
print(quote.bid_size)    # Bid size
print(quote.ask_size)    # Ask size
```

---

### 4. Historical Quotes (time-range)

**`GET /v3/quotes/{stockTicker}`**

```python
quotes = client.list_quotes(ticker="AAPL", timestamp="2024-01-15", limit=1000)
for q in quotes:
    print(q.bid_price, q.ask_price, q.participant_timestamp)
```

**Query parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `timestamp` | string | YYYY-MM-DD or nanosecond Unix timestamp |
| `timestamp.gte/gt/lte/lt` | string | Range filtering |
| `limit` | int | Max records (default 1000, max 50 000) |
| `order` | string | `"asc"` or `"desc"` |
| `sort` | string | Field to sort by |

---

### 5. Aggregate Bars (OHLCV)

**`GET /v2/aggs/ticker/{stocksTicker}/range/{multiplier}/{timespan}/{from}/{to}`**

```python
aggs = []
for bar in client.list_aggs(
    ticker="AAPL",
    multiplier=1,
    timespan="minute",
    from_="2024-01-15",
    to="2024-01-15",
    limit=50000,
):
    aggs.append(bar)
    # bar.open, bar.high, bar.low, bar.close, bar.volume, bar.timestamp

print(f"Fetched {len(aggs)} bars")
```

Valid `timespan` values: `"second"`, `"minute"`, `"hour"`, `"day"`, `"week"`, `"month"`, `"quarter"`, `"year"`.

---

### 6. Ticker Search / Reference Data

**`GET /v3/reference/tickers`**

```python
results = client.list_tickers(
    market="stocks",
    active=True,
    search="Apple",
    limit=10,
)
for t in results:
    print(t.ticker, t.name, t.market, t.locale)
```

---

## Pagination

The SDK auto-paginates by default — iterating a list call fetches all pages:

```python
# Auto-paginated: fetches all pages until exhausted
all_quotes = list(client.list_quotes(ticker="AAPL", timestamp="2024-01-15"))

# Disable pagination to limit to one page
first_page = client.list_quotes(ticker="AAPL", timestamp="2024-01-15", pagination=False)
```

---

## Error Handling Patterns

The SDK raises standard exceptions. For production polling, wrap in try/except and log structured errors:

```python
import logging
import time

logger = logging.getLogger(__name__)

def fetch_snapshots_with_retry(client, tickers: list[str], retries: int = 3) -> list:
    for attempt in range(retries):
        try:
            return client.get_snapshot_all(
                market_type=SnapshotMarketType.STOCKS,
                tickers=tickers,
            )
        except Exception as e:
            wait = 2 ** attempt  # Exponential backoff: 1s, 2s, 4s
            logger.warning(
                "Massive API error (attempt %d/%d): %s — retrying in %ds",
                attempt + 1,
                retries,
                e,
                wait,
            )
            if attempt < retries - 1:
                time.sleep(wait)
    raise RuntimeError(f"Massive API failed after {retries} attempts")
```

**Common HTTP status codes from the API:**

| Code | Meaning | Action |
|------|---------|--------|
| 200 | OK | Process response |
| 401 | Invalid API key | Check `MASSIVE_API_KEY` env var |
| 403 | Endpoint not in plan | Upgrade plan or use alternative endpoint |
| 429 | Rate limit exceeded | Increase poll interval, add backoff |
| 500 | Server error | Retry with exponential backoff |

---

## Async Usage Pattern

The Massive SDK is synchronous. In an async FastAPI application, run it in a thread to avoid blocking the event loop:

```python
import asyncio
from massive import RESTClient
from massive.rest.models import SnapshotMarketType

client = RESTClient(api_key="YOUR_KEY")

async def fetch_prices_async(tickers: list[str]) -> list:
    def _sync_call():
        return client.get_snapshot_all(
            market_type=SnapshotMarketType.STOCKS,
            tickers=tickers,
        )
    return await asyncio.to_thread(_sync_call)
```

---

## Environment Variable

```bash
# .env
MASSIVE_API_KEY=your_api_key_here
```

```python
import os
api_key = os.environ.get("MASSIVE_API_KEY", "")
if not api_key:
    raise EnvironmentError("MASSIVE_API_KEY not set")
```

---

## Relevant SDK Imports

```python
from massive import RESTClient
from massive.rest.models import SnapshotMarketType

# SnapshotMarketType enum values:
# SnapshotMarketType.STOCKS
# SnapshotMarketType.CRYPTO
# SnapshotMarketType.FX
# SnapshotMarketType.OPTIONS
```
