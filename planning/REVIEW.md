# FinAlly — Project State Review

**Date:** 2026-05-27
**Reviewer:** Claude Code (claude-sonnet-4-6)
**Scope:** Full project review against planning/PLAN.md. Market data subsystem reviewed in depth; remainder of planned system assessed against spec for completion gaps.

---

## Executive Summary

The project is approximately 15% complete. The market data subsystem (`backend/app/market/`) is production-ready and well-executed. Everything else described in the plan — the FastAPI application shell, database layer, portfolio API, watchlist API, chat/LLM integration, frontend, Docker infrastructure, scripts, and E2E tests — does not exist yet in the repository. The planning documentation is accurate and coherent. The plan itself is sound and actionable.

---

## Completion Status vs. Plan

| Plan Section | Status | Notes |
|---|---|---|
| Market data (§6) | Complete | 8 modules, 73 tests, fully reviewed |
| Database schema (§7) | Not started | No `backend/db/` directory, no SQLite init code |
| API endpoints (§8) | Not started | No FastAPI app entry point exists |
| LLM integration (§9) | Not started | litellm is in pyproject.toml but unused |
| Frontend (§10) | Not started | No `frontend/` directory |
| Docker / Dockerfile (§11) | Not started | No Dockerfile, no docker-compose.yml |
| Start/stop scripts (§11) | Not started | No `scripts/` directory |
| E2E tests (§12) | Not started | No `test/` directory |
| `db/` volume mount dir | Not started | No `db/.gitkeep` as specified |
| `.env.example` | Not started | Only `.env` (gitignored) exists |

---

## Critical Findings

### CRIT-1: No Runnable Application Exists

There is no FastAPI application entry point anywhere in `backend/`. The `backend/app/__init__.py` is a one-line docstring. There is no `main.py`, no `app.py`, no route registration, no lifespan handler to start/stop the market data source, and no static file serving. The system as currently built cannot be started.

### CRIT-2: No Dockerfile

The plan specifies a multi-stage Docker build as the primary deployment mechanism and the student experience entry point ("user runs a single Docker command"). No Dockerfile exists. The project cannot be containerized.

### CRIT-3: Database Layer Entirely Absent

The plan specifies a SQLite database with six tables and lazy initialization logic. The `backend/db/` directory does not exist. Without this, none of the portfolio, watchlist, chat history, or user profile state can be persisted. The market data subsystem writes to an in-memory cache that is entirely disconnected from any persistence layer.

---

## High Severity Findings

### HIGH-1: Market Data Source Not Wired to Application Lifecycle

The `MarketDataSource` interface has a well-defined lifecycle: `start(tickers)` on startup, `stop()` on shutdown. No FastAPI lifespan handler exists to call these. When the backend is eventually created, the integration point is clear (use `@asynccontextmanager` lifespan with `create_market_data_source` and `source.start(watchlist_tickers)`), but this connection is not yet made. Until it is, the SSE endpoint serves no data.

### HIGH-2: SSE Endpoint Not Integrated into Any Router

`create_stream_router(price_cache)` returns a FastAPI `APIRouter`. No application shell exists to call this factory and include the resulting router. The SSE streaming endpoint at `GET /api/stream/prices` is not reachable.

### HIGH-3: `.env.example` Missing; Actual `.env` Potentially Committed

The plan specifies that `.env` is gitignored and `.env.example` is committed. Only `.env` is present. There is no `.env.example`. If the `.env` file containing the actual `OPENROUTER_API_KEY` was staged before the gitignore was established, it may be in git history. This should be verified.

### HIGH-4: `litellm` Dependency Declared but No Integration Code

`pyproject.toml` lists `litellm>=1.86.1` as a production dependency. No LLM integration code exists. This is expected given project state, but it means the dependency lock file will include litellm's large transitive closure in the production image without any corresponding functionality.

---

## Medium Severity Findings

### MED-1: Module-Level Router Object in `stream.py` is a Latent Footgun

`stream.py` creates a module-level `router = APIRouter(...)` at line 17, then `create_stream_router()` registers a route on that shared instance. If `create_stream_router()` is called more than once (e.g., in test setup), the `/prices` route will be registered twice on the same router object. This is identified in the archive review (`MARKET_DATA_REVIEW.md §3.6`) and carried forward as unresolved. The fix is to create the router inside the factory function, not at module level.

### MED-2: SSE Stream Has No Named Event Type

The SSE events emitted by `_generate_events` use the bare `data:` line format without an `event:` type field. The plan says "each SSE event contains ticker, price, previous price, timestamp, and change direction" — the data structure is correct — but without a named event type (e.g., `event: price_update`), the frontend `EventSource` must use the generic `message` event listener. This works but is less explicit. If additional event types are ever added to the same stream (e.g., a `connected` heartbeat), distinguishing them becomes impossible without adding event types from the start.

### MED-3: Watchlist State Drives Both SSE and Market Source, but No Coordination Mechanism Planned

The plan specifies that the SSE stream pushes prices for "all tickers known to the system" and that the watchlist is the user-facing way to manage tickers. The `MarketDataSource` interface has `add_ticker` / `remove_ticker`. But the plan does not specify which layer is responsible for keeping the market source's active ticker set in sync with the database watchlist on startup. The backend will need to query the watchlist table at application startup and call `source.start(watchlist_tickers)` with the persisted tickers, not just the hardcoded seed list. This coordination point is implicit and should be made explicit.

### MED-4: `change_percent` in SSE Payload is Tick-to-Tick, Not Daily

The plan's frontend section specifies a "daily change %" in the watchlist panel. The `PriceUpdate.change_percent` property computes the percentage change from the previous tick (500ms ago), not from the day's open. For the simulator this is not meaningful as a "daily" figure. The plan does not specify how daily change would be tracked (it would require storing a session-open price per ticker), but the frontend spec and the data model are misaligned on this point.

### MED-5: Portfolio Snapshot Background Task Interval Inconsistency

Section 7 of the plan states portfolio snapshots are "recorded every 30 seconds by a background task." Section 11's Docker description does not mention this background task in the CMD or lifespan. This is a minor planning inconsistency — the snapshot task will need to be started alongside the market data source in the same lifespan handler, but it is not mentioned there.

---

## Low Severity Findings

### LOW-1: `version` Property Reads Without Lock

`PriceCache.version` (cache.py line 66) reads `self._version` without acquiring `self._lock`. On CPython this is safe due to the GIL, but it is inconsistent with the rest of the class. The archive review (`MARKET_DATA_REVIEW.md §3.4`) identified this and it was not resolved.

### LOW-2: `DEFAULT_CORR` Constant is Defined but Unused

`seed_prices.py` previously had a `DEFAULT_CORR = 0.3` constant that was removed in the post-review cleanup, per `MARKET_DATA_SUMMARY.md §Code Review & Fixes Applied item 5`. The current `seed_prices.py` only has `CROSS_GROUP_CORR`. Confirmed resolved — no issue remaining.

### LOW-3: No `.gitkeep` in `db/` Directory

The plan specifies `db/.gitkeep` to ensure the volume mount target directory is committed. This directory does not exist in the repository. Docker volume mounting to a nonexistent path is implementation-defined and may fail silently on some container runtimes.

### LOW-4: Test Coverage for SSE Streaming is 31%

`stream.py` has no dedicated tests. The `_generate_events` async generator is the primary consumer of `PriceCache` and the most important path for the frontend integration. Testing it requires an ASGI test client (`httpx.AsyncClient` with `transport=ASGITransport`) but this is straightforward. The archive review identified this gap and it was carried forward unresolved.

### LOW-5: No Concurrent Write Test for `PriceCache`

The lock correctness in `PriceCache` is validated by inspection, not by test. A stress test writing from multiple threads simultaneously would provide empirical confidence, particularly given the planned interaction between the asyncio simulator loop (writing via the cache's thread-safe API) and any future synchronous code paths.

### LOW-6: `pyproject.toml` Missing `python-dotenv` Dependency

The plan states the backend reads `.env` from the project root. No `.env` loading mechanism is present in the codebase yet, but when the FastAPI app is created it will need `python-dotenv` (or equivalent) to load the `.env` file on startup. This is not in `pyproject.toml`. The plan specifies docker `--env-file` as an alternative, which would not require python-dotenv in the container, but local development without Docker would need it.

---

## Plan Quality Assessment

The plan is well-written and sufficiently detailed to guide implementation agents. Specific observations:

**Strengths:**
- The architecture diagram (§3) is accurate and matches the market data implementation that was built.
- The database schema (§7) is explicit and includes future-proofing decisions (user_id defaulting to "default") that are clearly explained.
- The API surface (§8) is fully specified with method, path, and payload shapes.
- The LLM structured output schema (§9) is concrete and actionable.
- The Docker deployment model (§11) is specific enough to implement without ambiguity.
- The environment variable behavior (§5) is fully specified including edge cases (empty string, absent key).

**Gaps and ambiguities requiring clarification before implementation:**

1. **`GET /api/portfolio` response shape is not fully specified.** The description says "current positions, cash balance, total value, unrealized P&L" but no JSON schema is provided. The trade endpoint's request body `{ticker, quantity, side}` is specified; the response body is not.

2. **`GET /api/watchlist` response shape is not specified.** The description says "current watchlist tickers with latest prices" but the JSON structure is not defined. The frontend will need to know whether this returns an array of objects or a map.

3. **`POST /api/chat` response shape matches the LLM structured output schema** (§9) but this is not made explicit in §8. The connection between the chat endpoint's response and the LLM schema should be stated directly in §8 to avoid the backend agent and frontend agent implementing inconsistent contracts.

4. **Daily change % data source is unspecified.** The frontend spec (§10) asks for daily change % in the watchlist panel. The data model has no concept of a session-open price. Either the spec should be changed to "change from last tick" (which is what the current model provides) or a session-open price tracking mechanism needs to be added to the plan.

5. **Watchlist startup hydration is not specified.** The plan does not explicitly state that on application startup, the backend must load the persisted watchlist from SQLite and pass those tickers to `source.start()`. This is implied but not stated. An implementing agent could reasonably start the simulator with only the hardcoded seed tickers and never consult the database watchlist.

6. **LLM mock response content is not defined.** The plan says `LLM_MOCK=true` returns "deterministic mock responses" but does not define what those responses are. The E2E test plan includes "AI chat (mocked): send a message, receive a response, trade execution appears inline" — for this to work, the mock must return a response with a `trades` array. Without a specified mock response schema, the backend agent and E2E test agent will need to coordinate.

7. **Chat message history truncation is not specified.** The plan says the backend loads "recent conversation history" but does not specify how many messages to include, or what happens when the history grows large (context window limits).

---

## Summary Table

| ID | Severity | Area | One-Line Description |
|---|---|---|---|
| CRIT-1 | Critical | Backend | No FastAPI application entry point exists |
| CRIT-2 | Critical | Docker | No Dockerfile; project cannot be containerized |
| CRIT-3 | Critical | Database | Database layer entirely absent |
| HIGH-1 | High | Backend | Market data source not wired to application lifecycle |
| HIGH-2 | High | Backend | SSE router factory not connected to any app |
| HIGH-3 | High | Security | `.env.example` missing; `.env` may be in git history |
| HIGH-4 | High | Backend | litellm declared but no integration code exists |
| MED-1 | Medium | Market Data | Module-level router in stream.py allows double-registration |
| MED-2 | Medium | SSE | No named event type field; limits extensibility |
| MED-3 | Medium | Plan | Watchlist-to-market-source startup hydration unspecified |
| MED-4 | Medium | Plan | Daily change % frontend spec vs tick-to-tick data model mismatch |
| MED-5 | Medium | Plan | Portfolio snapshot background task not mentioned in lifespan |
| LOW-1 | Low | Market Data | `version` property reads without lock |
| LOW-2 | Low | Plan | `/api/portfolio` and `/api/watchlist` response shapes unspecified |
| LOW-3 | Low | Docker | `db/.gitkeep` missing; volume mount target directory absent |
| LOW-4 | Low | Tests | SSE streaming has no integration tests (31% coverage) |
| LOW-5 | Low | Tests | No concurrent write stress test for PriceCache |
| LOW-6 | Low | Backend | `python-dotenv` not in pyproject.toml for local dev |
