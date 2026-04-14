# ╔══════════════════════════════════════════════════════════════════════════════╗
# ║                  🧠📈 STONKMANCER — AUTONOMOUS STONK SORCERY 📈🧠           ║
# ╚══════════════════════════════════════════════════════════════════════════════╝

```text
   ███████╗████████╗ ██████╗ ███╗   ██╗██╗  ██╗███╗   ███╗ █████╗ ███╗   ██╗ ██████╗███████╗██████╗
   ██╔════╝╚══██╔══╝██╔═══██╗████╗  ██║██║ ██╔╝████╗ ████║██╔══██╗████╗  ██║██╔════╝██╔════╝██╔══██╗
   ███████╗   ██║   ██║   ██║██╔██╗ ██║█████╔╝ ██╔████╔██║███████║██╔██╗ ██║██║     █████╗  ██████╔╝
   ╚════██║   ██║   ██║   ██║██║╚██╗██║██╔═██╗ ██║╚██╔╝██║██╔══██║██║╚██╗██║██║     ██╔══╝  ██╔══██╗
   ███████║   ██║   ╚██████╔╝██║ ╚████║██║  ██╗██║ ╚═╝ ██║██║  ██║██║ ╚████║╚██████╗███████╗██║  ██║
   ╚══════╝   ╚═╝    ╚═════╝ ╚═╝  ╚═══╝╚═╝  ╚═╝╚═╝     ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝ ╚═════╝╚══════╝╚═╝  ╚═╝
```

> **STONKMANCER** is a fully automated, VPS-native, AI-assisted paper-trading machine.
> It hunts signals, scrapes Capitol Trades, parses disclosures, ranks setups, paper-trades through Alpaca, manages positions, and logs the whole saga like a caffeinated quant goblin. 🤖💸

---

## ⚡ What This Is

This is **not**:
- a desktop toy
- a chatbot pretending to trade
- a “click run and pray” prompt pile
- a bot that dies when your laptop goes to sleep

This **is**:
- a headless Ubuntu VPS trading machine
- AI + scripts + Playwright + Alpaca + cron/systemd + logs
- fully automated **paper trading** with real engineering discipline
- a modular repo meant to evolve from meme-energy experiment → serious autonomous system

---

## 🧠 Core Premise

STONKMANCER runs **without babysitting** in paper mode.

It should:
- 🏛️ watch politician trades
- 🕷️ scrape Capitol Trades with Playwright
- 🧹 normalize messy disclosures into machine-readable records
- 🧠 use AI to parse, score, rank, and enrich signals
- 📈 blend those with technical filters and momentum logic
- 🛡️ reject bad ideas through deterministic policy gates
- ⚙️ place Alpaca paper trades automatically
- 🔁 manage open positions automatically
- 🧾 persist state, emit alerts, and recover after restart

Paper mode first. Goblin mode forever. 👹

---

## 🏗️ System Shape

```text
┌───────────────────────────────────────────────────────────────────────────────┐
│                               SIGNAL UNIVERSE                                │
│    Capitol Trades │ price action │ trend │ volatility │ market context      │
└──────────────────────────────┬────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                         COLLECTION + NORMALIZATION                           │
│      Playwright collectors -> text blocks -> schemas -> deduped records      │
└──────────────────────────────┬────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                         AI ENRICHMENT / SCORING                              │
│   disclosure parsing • confidence • ranking • summarization • classification │
└──────────────────────────────┬────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                             RISK / POLICY GATE                               │
│       max size • exposure • cooldowns • stale signal reject • no-trade       │
└──────────────────────────────┬────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                              EXECUTION ENGINE                                │
│        Alpaca paper orders • retries • reconciliation • position sync        │
└──────────────────────────────┬────────────────────────────────────────────────┘
                               │
                               ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│                           VPS OPS / OBSERVABILITY                            │
│         systemd • cron • logs • healthchecks • alerts • persistence          │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔥 The Secret Sauce

### 1) 🏛️ Politician Trade Engine
The first alpha lane is politician/public disclosure flow.

Planned path:
- scrape **Capitol Trades** on schedule
- preserve raw extraction artifacts for debugging
- normalize politician, issuer, ticker, side, amount range, published date, traded date
- dedupe records by stable hash
- score freshness, confidence, and relevance
- turn them into candidate trade intents

This is not treated like magical zero-latency alpha.
It is treated like a delayed but potentially useful event signal that gets blended with other filters.

### 2) 🕷️ Playwright Collector
Capitol Trades is JavaScript-heavy, so the bot uses a real browser automation collector instead of pretending `requests.get()` is enough.

Collector goals:
- headless Chromium on Ubuntu VPS
- resilient selectors/extraction
- timeout + retry handling
- content-drift diagnostics
- save minimal raw capture for audits/debugging

### 3) 🧠 AI Parsing & Signal Scoring
AI is part of the machine.
AI is **not** the entire machine.

AI can:
- parse messy disclosure text into strict JSON
- summarize what actually happened
- score ambiguity/confidence
- rank multiple candidate trades
- enrich signal context

AI cannot:
- bypass policy gates
- send blind orders straight to the broker
- hide its reasoning artifacts from logs

The shape is:

```text
raw source -> normalized record -> AI enrichment -> deterministic validation -> execution
```

### 4) 📈 Technical Signal Stack
Politician data is one lane, not the only lane.

Planned strategy modules:
- trailing stops
- ladder buys / scale-ins
- pullback entries
- breakout logic
- momentum ranking
- trend confirmation
- volatility filters
- regime filters

### 5) ⚙️ Full Autopilot Execution
In paper mode, STONKMANCER is built to:
- wake itself
- scan itself
- decide itself
- trade itself
- manage positions itself
- log itself
- survive reboots itself

That means:
- no manual confirmations in paper mode
- no desktop dependency
- no interactive chat required on the critical path

---

## 🧪 Runtime Model

### Fast lane
For active management and market-aware behavior:
- long-running worker/service
- broker sync
- position manager
- alert loop

### Scheduled lane
For scans and housekeeping:
- Capitol Trades scans
- ranking jobs
- watchlist refresh
- cleanup and health checks

Recommended split:
- **systemd services** for long-running workers
- **systemd timers** and/or **cron** for periodic jobs

---

## 🛠️ Planned Stack

### Runtime
- **Python 3.11+**
- **Ubuntu VPS**
- **Alpaca paper trading API**
- **Playwright**
- **SQLite / PostgreSQL**
- **systemd + cron**

### AI / agent layer
- **Gemini CLI**
- **Codex CLI**
- **OpenClaw agents**
- **Gemini API via `google-genai`**

### Quality tooling
- `ruff`
- `black`
- `pytest`
- `mypy`
- `pydantic`

---

## 📂 Repo Layout

```text
stonkmancer-ai/
├── app/
│   ├── ai/
│   ├── core/
│   ├── data/
│   │   ├── market_data/
│   │   ├── alt_data/
│   │   ├── news/
│   │   └── politicians/
│   ├── execution/
│   ├── jobs/
│   ├── portfolio/
│   ├── risk/
│   ├── services/
│   ├── signals/
│   └── utils/
├── docs/
├── infra/
│   ├── cron/
│   ├── docker/
│   └── systemd/
├── logs/
├── tests/
├── AGENTS.md
├── LOG.md
└── README.md
```

---

## 🪄 Phase Plan

### Phase 0 — Summon the Skeleton
- scaffold repo
- define config system
- add linting, formatting, typing, tests
- create runtime logging and `LOG.md`
- create broker abstraction

### Phase 1 — Alpaca Plumbing
- connect Alpaca paper account
- fetch account, assets, bars, positions
- submit/cancel paper orders
- reconcile broker state

### Phase 2 — Capitol Trades Pipeline
- Playwright collector
- raw extraction storage
- normalization schemas
- dedupe logic
- AI JSON extraction / confidence scoring

### Phase 3 — Signal Fusion
- politician signal scoring
- first technical signal
- signal ranking and merge
- deterministic policy gate

### Phase 4 — Autonomous VPS Loop
- systemd services
- timers / cron jobs
- health checks
- alerts
- restart-safe persistence

### Phase 5 — Goblin Refinement
- better ranking
- richer telemetry
- improved parser robustness
- dashboards
- more signal lanes

---

## 🧷 Design Laws

- Every trade intent must be logged.
- Every scheduled job must be idempotent.
- Every AI output must be schema-validated.
- Every secret must come from environment variables.
- Every major work session must update `LOG.md`.
- Every meaningful code change should have tests.
- No giant god-scripts.
- No manual desktop dependency.
- No silent failures. Ever.

---

## 📜 Agent Contract

All coding agents must follow [`AGENTS.md`](./AGENTS.md).

Especially:
- write high-quality code
- use industry-standard practices
- keep architecture modular
- append all substantial work to `LOG.md`
- document assumptions
- do not bypass validation just to “make it work”
- do not ship brittle scraping spaghetti into core strategy logic

---

## 🚧 Status

Current status:
- ✅ repo identity locked
- ✅ autonomous paper-trading direction locked
- ✅ Capitol Trades + AI parsing architecture locked
- ⏳ implementation scaffolding next

---

## 🧙 Final Word

STONKMANCER is what happens when you take:
- YouTube trader chaos
- AI agent energy
- politician trade gossip
- VPS automation
- actual software engineering

…and fuse it into a headless market goblin that never sleeps.

**Paper mode first. Logs always. No mercy for flaky scripts.** ⚔️📈
