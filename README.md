# Autonomous Traders — Multi-Agent Trading Simulator

A production-shaped, multi-agent autonomous trading simulator built with the **OpenAI Agents SDK** and **Model Context Protocols (MCPs)**. Four independent AI trader agents continuously research the market, make investment decisions, and execute trades — each following a distinct strategy inspired by legendary investors.

---

## Overview

This project demonstrates how modern AI agents can be composed into complex, autonomous systems using **Model Context Protocols (MCPs)** — a standardized protocol for connecting LLMs to external tools, data sources, and services.

Each trader agent is powered by a large language model and equipped with:
- A **Researcher sub-agent** that searches the web and maintains a persistent knowledge graph
- **Market data tools** for real-time and end-of-day stock prices via Polygon.io
- **Portfolio management tools** to buy, sell, and track holdings
- **Push notification tools** to report trade summaries

All four traders run **in parallel**, every N minutes, on a continuous loop.

---

## Architecture

```
trading_floor.py  (scheduler — runs every N minutes)
│
└── asyncio.gather() → 4 Traders run in parallel
        │
        ├── Warren (Value Investing)
        ├── George (Macro Trading)
        ├── Ray    (Systematic / Risk Parity)
        └── Cathie (Disruptive Tech / Crypto ETFs)
                │
                ├── Trader Agent (LLM)
                │       ├── MCP: accounts_server   → buy/sell shares, check balance
                │       ├── MCP: market_server     → lookup stock prices (Polygon.io)
                │       └── MCP: push_server       → send push notifications
                │
                └── Researcher Tool (nested Agent)
                        ├── MCP: mcp-server-fetch  → headless web browsing
                        ├── MCP: brave-search      → web search
                        └── MCP: mcp-memory-libsql → persistent knowledge graph (per trader)
```

---

## The Four Traders

| Trader | Inspiration | Strategy |
|--------|-------------|----------|
| **Warren** | Warren Buffett | Value investing — high-quality companies below intrinsic value, long-term hold |
| **George** | George Soros | Aggressive macro trading — contrarian bets on large-scale geopolitical mispricings |
| **Ray** | Ray Dalio | Systematic risk parity — diversified across asset classes, macroeconomic focus |
| **Cathie** | Cathie Wood | Disruptive innovation — crypto ETFs, high-volatility, high-growth sectors |

Each trader starts with **$10,000** and alternates between two modes every cycle:
- **Trade mode**: Research new opportunities and execute new positions
- **Rebalance mode**: Review and adjust existing holdings

---

## MCP Servers

### Custom (Local)
| Server | File | Exposes |
|--------|------|---------|
| Accounts | `accounts_server.py` | `get_balance`, `get_holdings`, `buy_shares`, `sell_shares`, `change_strategy` |
| Market | `market_server.py` | `lookup_share_price` (via Polygon.io, with daily cache) |
| Push | `push_server.py` | `push` (Pushover notifications) |

### Public (via uvx / npx)
| Server | Purpose |
|--------|---------|
| `mcp-server-fetch` | Headless web browsing |
| `@modelcontextprotocol/server-brave-search` | Web search via Brave Search API |
| `mcp-memory-libsql` | Persistent knowledge graph (per trader, SQLite-backed) |

---

## Tech Stack

- **[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)** — Agent orchestration and tracing
- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io)** — Tool/resource connectivity
- **[FastMCP](https://github.com/jlowin/fastmcp)** — MCP server framework
- **[Gradio](https://gradio.app)** — Real-time monitoring dashboard
- **[Plotly](https://plotly.com)** — Portfolio value charts
- **[Polygon.io](https://polygon.io)** — Stock market data API
- **[Pydantic](https://docs.pydantic.dev)** — Data validation and account modeling
- **SQLite** — Persistence for accounts, logs, and market cache
- **[uv](https://docs.astral.sh/uv/)** — Python package manager

---

## Project Structure

```
autonomous-traders/
├── trading_floor.py      # Main scheduler — runs all 4 traders in parallel
├── traders.py            # Trader class — agent creation, MCP lifecycle, execution
├── accounts.py           # Account Pydantic model (balance, holdings, P&L, transactions)
├── accounts_server.py    # MCP server: portfolio management tools
├── accounts_client.py    # MCP client helper (reads account/strategy resources)
├── market.py             # Polygon.io integration with daily price caching
├── market_server.py      # MCP server: stock price lookup tool
├── push_server.py        # MCP server: Pushover push notification tool
├── mcp_params.py         # Centralized MCP server configuration
├── templates.py          # Agent system prompts and user message templates
├── reset.py              # Initialize all 4 trader accounts with strategies
├── tracers.py            # Custom SDK trace processor → logs to database
├── database.py           # SQLite: accounts, activity logs, market cache
├── app.py                # Gradio dashboard — real-time monitoring UI
├── util.py               # CSS, JS, and color config for the UI
├── memory/               # Per-trader knowledge graph databases (auto-created)
├── pyproject.toml        # uv project config and dependencies
└── .env.example          # Environment variable template
```

---

## Prerequisites

- **Python 3.12+**
- **[uv](https://docs.astral.sh/uv/getting-started/installation/)** — package manager
- **Node.js + npx** — required for Brave Search and Memory MCP servers
- **API Keys** (see Configuration below)

---

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/autonomous-traders.git
cd autonomous-traders

# 2. Install dependencies
uv sync

# 3. Copy environment template and fill in your keys
cp .env.example .env
```

---

## Configuration

Edit `.env` with your API keys:

```env
# Required
OPENAI_API_KEY=your_openai_api_key

# Market Data — https://polygon.io (free tier gives end-of-day prices)
POLYGON_API_KEY=your_polygon_api_key
POLYGON_PLAN=free          # free | paid | realtime

# Web Search — https://brave.com/search/api (free tier available)
BRAVE_API_KEY=your_brave_api_key

# Push Notifications — https://pushover.net (optional)
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_app_token

# Scheduler settings
RUN_EVERY_N_MINUTES=60
RUN_EVEN_WHEN_MARKET_IS_CLOSED=false

# Multi-model mode — runs each trader on a different LLM (optional)
USE_MANY_MODELS=false
DEEPSEEK_API_KEY=your_deepseek_key
GOOGLE_API_KEY=your_google_key
GROK_API_KEY=your_grok_key
```

---

## Running the Project

**Step 1 — Initialize trader accounts**
```bash
uv run reset.py
```

**Step 2 — Start the trading floor** (Terminal 1)
```bash
uv run trading_floor.py
```

**Step 3 — Launch the dashboard** (Terminal 2)
```bash
uv run app.py
```

Then open **http://localhost:7860** in your browser.

> **Note:** The trading floor only runs when the US stock market is open. To test at any time, set `RUN_EVEN_WHEN_MARKET_IS_CLOSED=true` in `.env`.

---

## Dashboard

The Gradio dashboard displays a live view of all four traders simultaneously:

- **Portfolio value** with real-time P&L (green/red indicator)
- **Performance chart** — portfolio value over time (Plotly)
- **Activity log** — color-coded agent events, updated every 0.5 seconds
- **Holdings table** — current stock positions
- **Transactions table** — full buy/sell history with rationale

### Activity Log Color Coding

| Color | Event Type |
|-------|-----------|
| Blue-white | Trace session start/end |
| Cyan | Agent decisions |
| Green | Tool/function calls |
| Yellow | LLM generation |
| Magenta | LLM response |
| Red | Account operations (buy/sell) |

---

## How It Works — End to End

```
1. Scheduler (trading_floor.py)
   └── Every N minutes, checks if market is open
       └── Runs all 4 traders in parallel via asyncio.gather()

2. Each Trader (traders.py)
   └── Creates agent with MCP servers + Researcher tool
       └── Sends prompt: "research opportunities and execute trades"

3. Trader Agent (LLM)
   ├── Calls Researcher tool → "find news on tech stocks"
   │       └── Researcher searches web, updates knowledge graph
   │           └── Returns: "Apple earnings beat estimates..."
   ├── Calls lookup_share_price("AAPL") → $220.44
   ├── Calls buy_shares("Warren", "AAPL", 5, "Strong fundamentals...")
   │       └── Account deducted, transaction recorded, DB updated
   └── Calls push("Bought 5 AAPL at $220. Portfolio: $9,800")

4. Tracer (tracers.py)
   └── Hooks into every span/trace → writes colored logs to SQLite

5. Dashboard (app.py)
   └── Reads DB every 0.5–120s → updates UI in real time
```

---

## Multi-Model Support

When `USE_MANY_MODELS=true`, each trader runs on a different LLM:

| Trader | Model |
|--------|-------|
| Warren | GPT-4.1 Mini |
| George | DeepSeek V3 |
| Ray | Gemini 2.5 Flash |
| Cathie | Grok 3 Mini |

The `get_model()` function in `traders.py` routes to the appropriate provider via OpenAI-compatible APIs, making the system fully **provider-agnostic**.

---

## Key Design Decisions

**Why MCPs?**
MCPs decouple tool logic from agent logic. Each server can be developed, tested, and replaced independently — the agents don't care how a tool is implemented, only what it does.

**Why nested agents?**
The Researcher is a full agent (not just a function) because research is a multi-step, iterative process — it may do several web searches, check a knowledge graph, and synthesize results. A simple function call can't do that.

**Why SQLite?**
Simplicity and zero infrastructure. The DB serves three independent consumers (trading loop, tracer, UI) without any shared state issues, since all writes go through `database.py`.

**Why async?**
Four traders running sequentially would be 4x slower. `asyncio.gather()` runs all four in parallel, and `AsyncExitStack` handles the MCP server lifecycle cleanly.

---

## License

MIT License — see [LICENSE](LICENSE) for details.
