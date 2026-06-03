# CLAUDE.md — Halal AI Trading Agent

## Project overview

Production-grade, Shariah-compliant US equities trading agent. Runs daily at 08:30 ET, screens a pre-curated halal S&P 500 universe, runs three parallel AI analyst agents, synthesises a conviction signal, enforces hard-coded risk rules, and gates every live order through Telegram approval before submitting a bracket trade via Alpaca.

**Stack:** Python 3.11+ · LangGraph · OpenRouter · Alpaca Markets · SQLite/SQLAlchemy · APScheduler · Telegram Bot API · vectorbt

---

## Repository layout

```
halal_trading_agent/
├── config/
│   ├── settings.py          # Pydantic BaseSettings — all config from .env
│   └── models.py            # OpenRouter model IDs — swap models here ONLY
├── db/
│   ├── base.py              # SQLAlchemy engine + session factory
│   └── models.py            # ORM: 6 tables (positions, trade_history, shariah_cache,
│                            #   purification_log, signal_audit, risk_events)
├── tools/                   # Pure Python data-fetching — NO LLM calls
│   ├── yfinance_tools.py    # OHLCV, fundamentals, earnings, news
│   ├── edgar_tools.py       # 10-K/10-Q/8-K, XBRL, SIC codes
│   ├── zoya_tools.py        # Shariah screening + purification rate
│   ├── newsapi_tools.py     # Headlines via NewsAPI
│   ├── alpaca_tools.py      # Account info, position sync, PDT count
│   └── indicators.py        # pandas-ta: RSI, MACD, BBands, ATR, OBV
├── agents/
│   ├── state.py             # LangGraph AgentState TypedDict
│   ├── universe_scanner.py  # Deterministic liquidity filter (no LLM)
│   ├── shariah_gate.py      # AAOIFI two-stage screen — hard gate (no LLM)
│   ├── fundamental_analyst.py  # LLM: SEC filings + ratios → score 1–5
│   ├── technical_analyst.py    # LLM: pre-computed indicators → score 1–5
│   ├── news_sentiment.py       # LLM: NewsAPI + 8-K → sentiment score
│   ├── signal_synthesiser.py   # LLM: weighted synthesis → action + conviction
│   ├── risk_manager.py      # Deterministic — NO LLM, pure Python
│   ├── hitl_gate.py         # Telegram approval gate (async)
│   ├── execution_agent.py   # Alpaca bracket order submission
│   ├── state_store.py       # SQLite read/write helpers
│   └── notification_agent.py  # LLM: daily briefs, purification reminders, reflection
├── graph/
│   └── trading_graph.py     # LangGraph StateGraph — all nodes + edges
├── scheduler/
│   └── daily_scheduler.py   # APScheduler: pre-market, post-market, weekly jobs
├── backtester/
│   └── backtest.py          # vectorbt 2yr out-of-sample validation
├── scripts/
│   ├── build_universe.py    # One-shot: generate data/halal_universe.csv
│   ├── seed_db.py           # One-shot: initialise all 6 SQLite tables
│   ├── dry_run.py           # Single-ticker research pipeline (no orders)
│   ├── test_shariah_gate.py # Validate gate on 50 fixture tickers
│   └── live_gate_audit.py   # Pre-live checklist — all must pass before PAPER_MODE=false
├── tests/
│   ├── conftest.py
│   ├── test_shariah_gate.py
│   ├── test_risk_manager.py          # must achieve 100% branch coverage
│   ├── test_signal_synthesiser.py
│   ├── test_execution_agent.py
│   └── test_graph_integration.py
└── data/
    └── halal_universe.csv   # Pre-curated halal-eligible S&P 500 subset
```

---

## Common commands

```bash
# One-time setup
python scripts/seed_db.py               # create all 6 SQLite tables
python scripts/build_universe.py        # generate data/halal_universe.csv

# Validate Shariah gate (real API calls — needs .env)
python scripts/test_shariah_gate.py     # 25 compliant + 25 non-compliant fixtures

# Test the full research pipeline on a single ticker (no orders)
python scripts/dry_run.py AAPL

# Unit + integration tests
pytest tests/test_shariah_gate.py -v
pytest tests/test_risk_manager.py -v    # 100% branch coverage required
pytest tests/test_signal_synthesiser.py -v
pytest tests/test_execution_agent.py -v
pytest tests/test_graph_integration.py -v

# Compile the LangGraph (smoke test)
python -c "from graph.trading_graph import build_graph; g = build_graph(); print('OK')"

# Start scheduler (paper mode, blocks)
python -m scheduler.daily_scheduler

# Pre-live audit (must all pass before setting PAPER_MODE=false)
python scripts/live_gate_audit.py

# Backtest (2yr window)
python backtester/backtest.py
```

---

## The six ironclad rules

These are enforced in code, not documentation. Never violate them.

| # | Rule |
|---|------|
| I | **Shariah gate runs before any LLM call.** Non-compliant tickers are hard-rejected in `shariah_gate.py` — no LLM tokens spent. |
| II | **LLM never executes risk logic.** All position sizing, loss caps, and drawdown limits are pure Python in `risk_manager.py`. No prompt may ask an LLM to calculate position size. |
| III | **HITL gate on every live order.** `hitl_gate.py` must verify `settings.PAPER_MODE is False` before bypassing the Telegram approval step. |
| IV | **Every LLM number is grounded by a tool call.** Agent prompts explicitly instruct models never to recall prices, ratios, or dates from training memory. |
| V | **Circuit breaker always armed.** `risk_manager.py` checks daily P&L and portfolio drawdown before every order, not just on startup. |
| VI | **Backtest → paper → live.** The scheduler raises `RuntimeError` if `PAPER_MODE=False` and `PAPER_DAYS_TRADED < 60`. |

---

## Pipeline flow

```
Universe Scanner  (deterministic — no LLM)
       ↓
Shariah Gate      (deterministic — Zoya API + EDGAR XBRL)
       ↓ PASS           FAIL → END (no LLM called)
┌────────────────────────────────────┐
│  Parallel LangGraph nodes          │
│  Fundamental  Technical  News/Sent │
│  (Sonnet)     (Flash)    (Flash)   │
└────────────┬───────────────────────┘
             ↓  AgentState shared dict
    Signal Synthesiser  (Sonnet)
             ↓
    Risk Manager        (deterministic Python)
             ↓ APPROVED        BLOCKED_* → END
    HITL Gate           (Telegram — async)
             ↓ ✅               ❌/timeout → END
    Execution Agent     (Alpaca bracket order)
             ↓
   SQLite state store + Notification Agent (Telegram)
```

---

## LLM agent pattern

Every LLM agent must follow this exact pattern:

```python
def run_agent(state: AgentState, db_session) -> AgentState:
    # 1. Fetch all data via tool calls (no LLM memory)
    data = fetch_all_data(state["ticker"])
    # 2. Build structured context string from fetched data only
    context = build_context_string(data)
    # 3. Call LLM via get_llm("agent_name")
    llm = get_llm("agent_name")
    response = llm.invoke(build_prompt(context))
    # 4. Parse + validate JSON with pydantic (retry once on failure)
    result = parse_and_validate(response, retry_llm=llm, retry_count=1)
    # 5. Write to state and signal_audit table
    state["agent_signal"] = result
    write_audit(state, db_session)
    return state
```

**On two consecutive JSON parse failures:** return the conservative default (score=1 / action=HOLD) and log the error — never raise.

---

## Key implementation details

### LLM routing (`config/models.py`)

Change model assignments here only — no agent code changes required:

```python
MODELS = {
    "fundamental":   "anthropic/claude-sonnet-4-5",
    "technical":     "google/gemini-2.0-flash",
    "news":          "google/gemini-2.0-flash",
    "signal":        "anthropic/claude-sonnet-4-5",
    "notification":  "google/gemini-2.0-flash",
}
```

All calls route through OpenRouter (`https://openrouter.ai/api/v1`) using `langchain_openai.ChatOpenAI` with `openai_api_base` override.

### Risk constants (`config/settings.py`)

| Constant | Default | Description |
|----------|---------|-------------|
| `MAX_SINGLE_NAME_PCT` | 0.05 | Max 5% of equity in any ticker |
| `MAX_SECTOR_PCT` | 0.20 | Max 20% of equity in any sector |
| `DAILY_LOSS_CAP_PCT` | 0.02 | Halt new orders if day P&L ≤ −2% |
| `MAX_DRAWDOWN_PCT` | 0.08 | Kill-switch at −8% from peak |
| `RISK_PER_TRADE_PCT` | 0.02 | 2% of equity at risk per trade |
| `MIN_CONVICTION` | 4 | Minimum score (1–5) for BUY/SELL |
| `HITL_TIMEOUT_SECONDS` | 900 | 15-minute Telegram timeout |

**These constants must never appear in any LLM prompt.**

### Shariah gate logic (`agents/shariah_gate.py`)

Two-stage AAOIFI screen — primary source is Zoya API (cached 90 days in `shariah_cache`):

- **Stage 1 (business activity):** SIC code not in `PROHIBITED_SIC_PREFIXES`; non-permissible revenue < 5% of total.
- **Stage 2 (financial ratios):** Interest-bearing debt / market cap < 30%; interest-bearing assets / market cap < 30%.

Fallback chain: Zoya API → EDGAR manual screen → conservative default `NON_COMPLIANT` (never approve when compliance cannot be confirmed).

### Risk manager outcomes (`agents/risk_manager.py`)

All checks run in order; first failure returns a block:

```
BLOCKED_CONVICTION → BLOCKED_SINGLE_NAME → BLOCKED_SECTOR →
BLOCKED_DAILY_LOSS → KILL_SWITCH_DRAWDOWN → BLOCKED_PDT →
BLOCKED_RR → BLOCKED_MIN_SIZE → APPROVED
```

Position sizing formula (only computed on APPROVED):
```
qty = floor((equity × RISK_PER_TRADE_PCT) / abs(entry − stop_loss))
```

### AgentState keys

```python
class AgentState(TypedDict):
    ticker: str
    run_date: str                   # "YYYY-MM-DD"
    shariah_status: Optional[str]   # "COMPLIANT" | "NON_COMPLIANT"
    purification_rate: Optional[float]
    fundamental_signal: Optional[dict]
    technical_signal: Optional[dict]
    sentiment_signal: Optional[dict]
    signal: Optional[dict]          # {action, conviction, size_hint, entry, stop, target, rationale, risks}
    risk_outcome: Optional[str]     # "APPROVED" | "BLOCKED_*"
    approved_order: Optional[dict]  # {ticker, side, qty, entry, stop, target}
    hitl_outcome: Optional[str]     # "APPROVED" | "REJECTED" | "TIMEOUT" | "PAPER_AUTO"
    fill: Optional[dict]            # {order_id, fill_price, fill_qty, timestamp}
    error: Optional[str]
```

### Database tables (SQLite via SQLAlchemy 2.0)

| Table | Purpose |
|-------|---------|
| `positions` | Open positions synced with Alpaca |
| `trade_history` | All closed trades with full signal snapshot |
| `shariah_cache` | Zoya/EDGAR results cached 90 days |
| `purification_log` | Dividend purification obligations |
| `signal_audit` | Full agent outputs + risk/HITL outcomes per run |
| `risk_events` | All blocks, kill-switch events, execution errors |

---

## Coding conventions

- **Type hints everywhere** — Python 3.11+, no bare `Any` except explicit exceptions.
- **Dataclasses for tool return types** — never return raw yfinance/requests objects.
- **Pydantic for LLM output validation** — validate before trusting any model JSON.
- **tenacity for all external API calls** — `stop_after_attempt(3)`, `wait_exponential(min=2, max=10)`.
- **structlog for all logging** — structured key-value pairs; configure to mask keys containing `api_key`, `secret`, `token`, `password`.
- **EDGAR rate limit** — `time.sleep(0.12)` between requests (10 req/s). Include `User-Agent: halal-trading-agent contact@yourdomain.com` header (SEC requirement).
- **No comments explaining what code does** — only add a comment when the WHY is non-obvious.

### Error handling rules

| Component | On failure |
|-----------|-----------|
| Tool functions | Raise `DataUnavailableError(ticker, reason)` |
| LLM agents | `LLMParseError` → retry once → conservative default (score=1 / HOLD) |
| Graph nodes | Catch all exceptions → set `state["error"]` → route to `state_store_writer → END` |
| Risk manager | Never raises — always returns `APPROVED` or a `BLOCKED_*` outcome |
| Execution agent | Never retries order submission — log + alert immediately on failure |

---

## Development phases

### Phase 1 — Research pipeline (no orders)

Build: `db/` → `tools/` → `agents/state.py` → `agents/universe_scanner.py` → `agents/shariah_gate.py` → three analyst agents → `agents/signal_synthesiser.py` → `graph/trading_graph.py`

**Done when:** `python scripts/dry_run.py AAPL` produces valid signal JSON with `action`, `conviction`, `entry`, `stop`, `target` — and no LLM is called for any Shariah-rejected ticker.

### Phase 2 — Risk + paper execution

Build: `tools/alpaca_tools.py` → `agents/risk_manager.py` → `agents/hitl_gate.py` → `agents/execution_agent.py` → `agents/state_store.py` → `backtester/backtest.py` → `scheduler/daily_scheduler.py`

**Done when:** Scheduler runs 5 consecutive trading days without exceptions; at least 3 paper trades are in `trade_history`; backtest Sharpe > 1.0 on out-of-sample period.

### Phase 3 — Live execution

No new code. Complete `agents/notification_agent.py`, run `scripts/live_gate_audit.py` (all 10 criteria must pass), then set `PAPER_MODE=false`.

---

## Testing requirements

### `tests/test_risk_manager.py` — 100% branch coverage required

Must test all 9 outcomes: `BLOCKED_CONVICTION`, `BLOCKED_SINGLE_NAME`, `BLOCKED_SECTOR`, `BLOCKED_DAILY_LOSS`, `KILL_SWITCH_DRAWDOWN`, `BLOCKED_PDT`, `BLOCKED_RR`, `BLOCKED_MIN_SIZE`, `APPROVED` (with correct qty formula).

### `tests/test_shariah_gate.py`

Must test: Zoya COMPLIANT, Zoya NON_COMPLIANT, Zoya NOT_COVERED → EDGAR fallback, EDGAR failure → NON_COMPLIANT default, cache hit (no API call), cache expired (API re-called), prohibited SIC code, revenue > 5% impure.

### `tests/test_graph_integration.py`

Must test: full graph for compliant ticker reaches execution; non-compliant ticker terminates at shariah_gate; risk block terminates before HITL; HITL rejection terminates before execution.

---

## Security

- `.env` must be in `.gitignore` before the first commit — never commit secrets.
- All API keys are loaded exclusively via `config/settings.py` (Pydantic BaseSettings).
- Telegram bot validates every incoming message against `TELEGRAM_CHAT_ID` — rejects all others.
- Alpaca live and paper keys stored in separate files (`.env.paper`, `.env.live`).
- SQLite `.db` files excluded from version control.
- `kill_switch_active` flag in DB requires manual reset after `KILL_SWITCH_DRAWDOWN`.

---

## Environment variables (`.env`)

```dotenv
OPENROUTER_API_KEY=sk-or-v1-...
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
ALPACA_API_KEY=PKXXXXXXXXXX
ALPACA_SECRET_KEY=xxxxxxxxxxxxxxxx
PAPER_MODE=true                    # never set false until live gate criteria met
ZOYA_API_KEY=your_zoya_sandbox_key
NEWSAPI_KEY=your_newsapi_key
TELEGRAM_BOT_TOKEN=xxxxxxxxxx:XXXXXXXXXXXXXXXXXX
TELEGRAM_CHAT_ID=your_personal_chat_id
DATABASE_URL=sqlite:///./halal_agent.db
MAX_POSITIONS=10
HITL_TIMEOUT_SECONDS=900
PAPER_DAYS_TRADED=0                # auto-incremented by scheduler — do not edit manually
```
