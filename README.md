# Halal AI Trading Agent

> A production-grade, Shariah-compliant US equities trading agent — built for solo developers who want AI-assisted investing without compromising their values or their risk discipline.

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![LangGraph](https://img.shields.io/badge/orchestration-LangGraph-green.svg)](https://github.com/langchain-ai/langgraph)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter-purple.svg)](https://openrouter.ai/)
[![Alpaca](https://img.shields.io/badge/broker-Alpaca-yellow.svg)](https://alpaca.markets/)
[![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

---

## What it does

This agent runs every trading day at 08:30 ET. It screens a pre-curated halal-eligible S&P 500 universe, runs three parallel AI analyst agents (fundamental, technical, news/sentiment), synthesises a conviction signal, enforces hard-coded risk rules, and gates every live order through your personal Telegram approval before submitting a bracket trade via Alpaca.

Everything that could go wrong with automated trading is addressed by one of two guardrails: a **deterministic Shariah filter** that runs before any LLM is called, and a **deterministic risk engine** that runs after every LLM signal — with a human approval step between risk validation and order submission.

---

## Key features

- **Shariah gate (AAOIFI)** — two-stage deterministic screen (sector activity + financial ratios) via Zoya API and SEC EDGAR. Non-compliant tickers are hard-rejected before any LLM API call. Results cached 90 days in SQLite.
- **Multi-agent LLM analysis** — three agents run in parallel via LangGraph: fundamental analyst (SEC filings + ratios), technical analyst (pandas-ta indicators → LLM interpretation), news & sentiment (NewsAPI + EDGAR 8-K). Every number is fetched via tool calls — models never recall prices from training memory.
- **Interchangeable LLMs via OpenRouter** — swap Claude Sonnet, Gemini Flash, DeepSeek-R1, or Llama 3 per agent by changing one string in `config/models.py`. No agent logic changes required.
- **Signal synthesiser** — weighted consensus (fundamentals 40%, technicals 35%, sentiment 25%). Issues BUY/SELL only at conviction ≥ 4/5; defaults to HOLD.
- **Deterministic risk engine** — pure Python, no LLM: 5% single-name cap, 20% sector cap, 2% daily loss halt, 8% drawdown kill-switch, PDT rule enforcement, 1.5× minimum R:R, Kelly-lite position sizing.
- **Human-in-the-loop gate** — every live order sent to your Telegram for ✅/❌ approval. 15-minute timeout auto-cancels. Paper mode skips this step automatically.
- **Bracket order execution** — Alpaca entry + stop-loss + take-profit submitted atomically. Identical code path for paper and live (one boolean flag).
- **Dividend purification tracker** — calculates your AAOIFI donation obligation on every dividend received and sends a Telegram reminder.
- **Full audit trail** — six SQLite tables covering every agent output, every risk decision, every trade, and every Shariah screening result.
- **Weekly reflection agent** — Sunday evening LLM analysis of closed trades: win rate, avg R:R by analyst, systematic biases, suggested weight adjustments.

---

## Pipeline

```
Universe Scanner        yfinance liquidity filter → 50–150 candidates/day
       ↓
Shariah Gate            Zoya API + EDGAR — FAIL → rejected (no LLM called)
       ↓ PASS
┌──────────────────────────────────────────────┐
│  Parallel LangGraph nodes                    │
│  Fundamental  │  Technical  │  News/Sentiment │
│  (Sonnet)     │  (Flash)    │  (Flash)        │
└──────────────────────┬───────────────────────┘
                       ↓  (AgentState shared dict)
              Signal Synthesiser        (Sonnet)
                       ↓
              Risk Manager              pure Python — BREACH → blocked
                       ↓ APPROVED
              HITL Gate                 Telegram — ❌/timeout → cancelled
                       ↓ ✅
              Execution Agent           Alpaca bracket order
                       ↓
     ┌─────────────────┴──────────────────┐
     ↓                                    ↓
Portfolio State Store              Notification Agent
(SQLite)                           (Telegram digest)
```

---

## The six ironclad rules

These are enforced in code, not just documentation.

| # | Rule |
|---|------|
| I | **Shariah gate is first, always.** Non-compliant tickers never reach the LLM layer. |
| II | **LLM never touches risk logic.** Position sizing, stops, and drawdown limits are pure Python only. |
| III | **HITL gate on every live order.** Human approval is mandatory until 60 days of paper trading are validated. |
| IV | **Every LLM number is grounded by a tool call.** Models are explicitly instructed never to recall prices or ratios from training memory. |
| V | **Circuit breaker always armed.** Daily loss > 2% or drawdown > 8% halts all new orders and requires manual reset. |
| VI | **Backtest → paper → live.** Live mode raises `RuntimeError` if fewer than 60 paper trading days are logged. |

---

## Tech stack

| Layer | Choice | Notes |
|-------|--------|-------|
| Orchestration | LangGraph | Stateful agent graph, checkpointing, parallel branches |
| LLM routing | OpenRouter | One endpoint, 100+ models, pay-per-token |
| Reasoning agents | Claude Sonnet 4.5 | Fundamental analysis, signal synthesis |
| Volume agents | Gemini Flash 2.0 | Technical, news, notification (cheapest capable model) |
| Shariah data | Zoya GraphQL API | AAOIFI, 40k+ securities, free sandbox |
| Market data | yfinance + SEC EDGAR REST | Free, no API key required |
| News | NewsAPI free tier | 100 req/day — sufficient for daily sweep |
| Broker | Alpaca Markets | Commission-free, paper + live, bracket orders |
| State store | SQLite + SQLAlchemy | Zero infra, local, full audit trail |
| Notifications | Telegram Bot API | Free push, HITL approval replies |
| Scheduler | APScheduler | Daily 08:30 ET pre-market cron |
| Backtesting | vectorbt | 2yr out-of-sample validation before paper trading |

---

## Quickstart

### 1. Clone and install

```bash
git clone https://github.com/your-username/halal-trading-agent.git
cd halal-trading-agent
pip install poetry
poetry install
```

### 2. Configure environment

```bash
cp .env.example .env
# Edit .env with your API keys (see Configuration section below)
```

### 3. Initialise the database

```bash
python scripts/seed_db.py
```

### 4. Build the halal universe

```bash
python scripts/build_universe.py
# Generates data/halal_universe.csv (~180–220 S&P 500 tickers passing initial SIC filter)
```

### 5. Validate the Shariah gate

```bash
python scripts/test_shariah_gate.py
# Runs against 50 known-compliant + known-non-compliant fixture tickers
# Must pass 100% before proceeding
```

### 6. Run a dry-run signal on one ticker

```bash
python scripts/dry_run.py AAPL
# Runs the full research pipeline (no order submission)
# Prints signal JSON: { action, conviction, entry, stop, target, rationale }
```

### 7. Start the daily scheduler (paper mode)

```bash
python -m scheduler.daily_scheduler
# Runs pre-market at 08:30 ET Mon–Fri
# PAPER_MODE=true by default — no real money
```

---

## Configuration

Copy `.env.example` to `.env` and fill in your keys:

```dotenv
# LLM — get from openrouter.ai
OPENROUTER_API_KEY=sk-or-v1-...

# Broker — get from alpaca.markets
ALPACA_API_KEY=PKXXXXXXXXXX
ALPACA_SECRET_KEY=xxxxxxxxxxxxxxxx
PAPER_MODE=true                   # keep true until live gate criteria are met

# Shariah — get from developer.zoya.finance
ZOYA_API_KEY=your_zoya_sandbox_key

# News — get from newsapi.org
NEWSAPI_KEY=your_newsapi_key

# Telegram — create bot via @BotFather, get chat ID via @userinfobot
TELEGRAM_BOT_TOKEN=xxxxxxxxxx:XXXXXXXXXXXXXXXXXX
TELEGRAM_CHAT_ID=your_personal_chat_id

# App defaults (safe to leave as-is for paper trading)
DATABASE_URL=sqlite:///./halal_agent.db
MAX_POSITIONS=10
HITL_TIMEOUT_SECONDS=900
```

### Switching LLM models

Edit `config/models.py` only — no agent code changes:

```python
MODELS = {
    "fundamental":   "anthropic/claude-sonnet-4-5",   # best reasoning
    "technical":     "google/gemini-2.0-flash",        # cheap + fast
    "news":          "google/gemini-2.0-flash",        # high volume
    "signal":        "anthropic/claude-sonnet-4-5",   # most critical call
    "notification":  "google/gemini-2.0-flash",        # cheap drafting
}
```

Available alternatives per agent are listed in `ALTERNATIVES` in the same file. All route through OpenRouter.

### Risk constants

All risk limits live in `config/settings.py`. They are never passed to any LLM prompt.

| Constant | Default | Description |
|----------|---------|-------------|
| `MAX_SINGLE_NAME_PCT` | 0.05 | Max 5% of equity in any one ticker |
| `MAX_SECTOR_PCT` | 0.20 | Max 20% of equity in any one sector |
| `DAILY_LOSS_CAP_PCT` | 0.02 | Halt all new orders if day P&L ≤ −2% |
| `MAX_DRAWDOWN_PCT` | 0.08 | Kill-switch at −8% from peak equity |
| `RISK_PER_TRADE_PCT` | 0.02 | 2% of equity at risk per trade (Kelly-lite) |
| `MIN_CONVICTION` | 4 | Minimum signal score (1–5) for BUY/SELL |

---

## Repository structure

```
halal_trading_agent/
├── config/
│   ├── settings.py          # Pydantic BaseSettings — all config from .env
│   └── models.py            # OpenRouter model IDs — swap models here only
├── db/
│   ├── base.py              # SQLAlchemy engine + session factory
│   └── models.py            # ORM: positions, trade_history, shariah_cache,
│                            #       purification_log, signal_audit, risk_events
├── tools/                   # Pure Python data-fetching (no LLM)
│   ├── yfinance_tools.py    # OHLCV, fundamentals, earnings
│   ├── edgar_tools.py       # 10-K, 10-Q, 8-K, XBRL, SIC codes
│   ├── zoya_tools.py        # Shariah screening + purification rate
│   ├── newsapi_tools.py     # Headlines via NewsAPI
│   ├── alpaca_tools.py      # Account info, position sync, PDT count
│   └── indicators.py        # pandas-ta: RSI, MACD, BBands, ATR, OBV
├── agents/
│   ├── state.py             # LangGraph AgentState TypedDict
│   ├── universe_scanner.py  # Deterministic liquidity filter
│   ├── shariah_gate.py      # AAOIFI two-stage screen (hard gate)
│   ├── fundamental_analyst.py
│   ├── technical_analyst.py
│   ├── news_sentiment.py
│   ├── signal_synthesiser.py
│   ├── risk_manager.py      # Deterministic — no LLM
│   ├── hitl_gate.py         # Telegram approval gate
│   ├── execution_agent.py   # Alpaca bracket orders
│   ├── state_store.py       # SQLite read/write helpers
│   └── notification_agent.py
├── graph/
│   └── trading_graph.py     # LangGraph StateGraph — all nodes + edges
├── scheduler/
│   └── daily_scheduler.py   # APScheduler: pre-market, post-market, weekly
├── backtester/
│   └── backtest.py          # vectorbt 2yr out-of-sample validation
├── scripts/
│   ├── build_universe.py    # Generate halal_universe.csv (run once)
│   ├── seed_db.py           # Initialise SQLite tables (run once)
│   ├── dry_run.py           # Single-ticker research pipeline test
│   ├── test_shariah_gate.py # Validate gate on 50 fixture tickers
│   └── live_gate_audit.py   # Pre-live checklist (all must pass before going live)
├── tests/
│   ├── test_shariah_gate.py
│   ├── test_risk_manager.py
│   ├── test_signal_synthesiser.py
│   ├── test_execution_agent.py
│   └── test_graph_integration.py
└── data/
    └── halal_universe.csv   # Pre-curated halal-eligible S&P 500 subset
```

---

## Shariah compliance methodology

The Shariah gate implements **AAOIFI Shariah Standard No. 21** — the strictest of the major methodologies.

**Stage 1 — Business activity**
- SIC code must not map to a prohibited category (banking, insurance, alcohol, gambling, tobacco, adult entertainment, conventional weapons)
- Non-permissible revenue / total revenue must be < 5%

**Stage 2 — Financial ratios** (denominator = current market cap)
- Interest-bearing debt / market cap < 30%
- Interest-bearing assets (cash in riba-bearing accounts) / market cap < 30%

**Purification** — for compliant holdings that have minor impure income:
```
purification_amount = dividend_received × (non_permissible_income / total_income)
```
This amount must be donated to charity. The agent logs every obligation in `purification_log` and sends a Telegram reminder on each dividend event.

Primary data source: Zoya API (free sandbox). Fallback: manual EDGAR two-stage screen. If both fail: conservative default = NON_COMPLIANT.

> This is a technical implementation of a published methodology. It is not a fatwa or religious ruling. Consult a qualified Islamic finance scholar for personal guidance.

---

## Running the test suite

```bash
# Unit tests
pytest tests/test_shariah_gate.py -v
pytest tests/test_risk_manager.py -v        # must achieve 100% branch coverage
pytest tests/test_signal_synthesiser.py -v

# Integration test (full graph with mocked LLM + Alpaca)
pytest tests/test_graph_integration.py -v

# Real-API Shariah gate validation (uses Zoya + EDGAR)
python scripts/test_shariah_gate.py
# Expected: 25/25 compliant pass, 25/25 non-compliant rejected
```

---

## Road to live trading

The three-phase rollout is enforced in code — you cannot skip phases.

```
Phase 1 (Weeks 1–4)     Research pipeline
                         Universe scanner + Shariah gate + 3 parallel analysts
                         + signal synthesiser. Dry-run only, no orders.

Phase 2 (Weeks 5–10)    Risk + paper execution
                         Risk manager + Alpaca paper + SQLite state + backtester
                         + scheduler. Run ≥ 30 paper trading days.

Phase 3 (Month 3+)      Live execution
                         All Phase 2 gate criteria must pass.
                         Start with capital you can afford to lose entirely.
```

Before switching `PAPER_MODE=false`, run the live gate audit:

```bash
python scripts/live_gate_audit.py
```

All ten criteria must show ✓:

| # | Criterion |
|---|-----------|
| 1 | 2yr backtest Sharpe > 1.0 vs SPY (out-of-sample last 6 months) |
| 2 | ≥ 60 paper trading days logged |
| 3 | Paper P&L within 15% of backtest baseline |
| 4 | Shariah gate 100% accurate on 50-ticker fixture set |
| 5 | Circuit breaker tested — at least 1 `BLOCKED_DAILY_LOSS` in `risk_events` |
| 6 | Kill-switch tested — at least 1 `KILL_SWITCH_DRAWDOWN` fired and manually reset |
| 7 | HITL gate confirmed — at least 5 paper approval cycles in `signal_audit` |
| 8 | `kill_switch_active = False` (system not currently halted) |
| 9 | All 5 Telegram notification types confirmed working |
| 10 | Starting capital ≤ amount you can afford to lose entirely |

---

## Estimated running cost

| Phase | Monthly cost | Notes |
|-------|-------------|-------|
| Paper trading (free stack) | ~$0–5 | LLM API calls only |
| Live — 50-stock universe | ~$20–45 | Claude Sonnet + Gemini Flash via OpenRouter |
| Live + Zoya Pro | ~$30–55 | Adds DJIM/MSCI methodology switching ($9/mo) |
| Live + intraday data | ~$80–120 | Alpha Vantage premium tier ($50+/mo) |

---

## Frequently asked questions

**Why is the Shariah gate before the LLM layer, not after?**
Approving a non-compliant ticker is a values failure; missing a trade is just a financial cost. The gate must be the first thing that runs — before any money is spent on LLM tokens and before any signal creates a decision bias.

**Can I use this without OpenRouter?**
Yes. The LLM factory in `agents/agent_factory.py` uses `langchain_openai.ChatOpenAI` with a configurable `openai_api_base`. Point it at the Anthropic API or Google AI Studio directly by changing the base URL and key. OpenRouter is the default because it lets you swap models without re-deploying.

**What happens if Zoya's API is down?**
The Shariah gate falls back to a manual two-stage EDGAR screen. If EDGAR also fails, the conservative default is NON_COMPLIANT — the ticker is rejected. The system never approves a ticker when compliance cannot be confirmed.

**Why SQLite and not PostgreSQL?**
This is a solo-developer, single-machine system. SQLite is zero-infra, fully auditable with any SQLite viewer, and trivially backed up. If you need multi-machine access, swap the `DATABASE_URL` to a PostgreSQL connection string — SQLAlchemy handles both.

**What is the PDT rule and why does the agent enforce it?**
Pattern Day Trader (PDT) rules prevent accounts under $25,000 from making more than 3 day trades in any rolling 5-day window. Alpaca enforces this on their side, but the risk manager checks it proactively so orders are blocked before submission rather than rejected after.

---

## Security checklist

- [ ] `.env` is in `.gitignore` — verify before first commit
- [ ] No API keys in any Python source file — all via `config/settings.py`
- [ ] `structlog` configured to mask keys containing `api_key`, `secret`, `token`, `password`
- [ ] EDGAR requests include required `User-Agent` header (`halal-trading-agent contact@yourdomain.com`)
- [ ] Telegram bot validates every incoming message against `TELEGRAM_CHAT_ID` — rejects all others
- [ ] Alpaca live and paper keys stored in separate `.env` files (`.env.paper`, `.env.live`)
- [ ] SQLite database file excluded from version control
- [ ] No LLM prompt contains account balances, API keys, or personal information
- [ ] `kill_switch_active` flag requires manual DB reset after a drawdown kill-switch event

---

## Disclaimer

This project is for **educational and informational purposes only**. It is not financial advice, investment advice, or a religious ruling. Past performance of any backtest or paper trading result does not indicate future results. Automated trading carries significant risk of loss — never trade with capital you cannot afford to lose entirely. Consult a qualified financial advisor and an Islamic finance scholar before making any investment decisions.

---

## License

MIT — see [LICENSE](LICENSE) for details.
