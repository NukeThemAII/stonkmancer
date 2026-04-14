# AGENTS.md

# STONKMANCER 🤖📈

Operational contract for Codex CLI, Gemini CLI, OpenClaw, and any other coding agent working in this repository.

This repository builds **STONKMANCER**, a **fully automated AI-assisted paper-trading bot** running on a **24/7 Ubuntu VPS** using the **Alpaca paper trading API**.

The system is allowed to place **paper trades autonomously**. Manual confirmation is **not required** in paper mode.

The goal is not a desktop demo. The goal is a headless, restart-safe, production-style automation stack that:
- ingests signals on schedule
- scrapes and parses politician trade disclosures
- combines them with technical/contextual signals
- scores opportunities with AI where useful
- validates intents through deterministic policy gates
- places paper trades automatically
- manages positions automatically
- logs everything automatically
- survives restarts automatically

---

## 0. Prime Directive

Build the system like a serious trading service, even if the runtime is a fun YOLO paper-trading sandbox.

That means:
- high-quality code
- clean architecture
- explicit interfaces
- reproducible environments
- strong typing
- deterministic execution where possible
- aggressive logging and observability
- safe handling of secrets
- idempotent jobs
- zero silent failures

Optimize in this order:
1. correctness
2. reliability
3. maintainability
4. operator visibility
5. speed only after the first four are satisfied

---

## 1. Repository Identity

- **Bot name:** STONKMANCER
- **Repo name:** `stonkmancer-ai`
- **Primary runtime:** Python 3.11+
- **Primary deployment target:** Ubuntu VPS running 24/7
- **Primary execution environment:** Alpaca paper trading
- **Primary data source for politician signals:** Capitol Trades via browser automation adapter
- **Agent tooling available on VPS:** Codex CLI, Gemini CLI, OpenClaw agents

---

## 2. Non-Negotiable Engineering Rules

### Code quality
Agents must always use industry-standard practices.

Required:
- Python with type hints throughout
- `ruff` for linting
- `black` for formatting
- `pytest` for tests
- `mypy` for static typing
- `pydantic` for settings and schema validation where helpful
- structured logging
- docstrings on public modules, classes, and functions
- no giant scripts unless explicitly requested

Preferred:
- `uv` for environment and dependency management
- `httpx` for HTTP integrations outside official SDKs
- `sqlalchemy` + `alembic` if database complexity grows
- `tenacity` or equivalent for retry/backoff
- `asyncio` only when it materially improves architecture
- dependency injection for broker/data providers where practical

### Work hygiene
Agents must:
- make incremental changes
- keep commits logically scoped
- avoid dead code
- avoid commented-out junk
- avoid magic numbers
- avoid duplicated business logic
- avoid hidden global state
- write or update tests with every meaningful logic change
- update documentation when behavior changes

### Logging discipline
Agents must always log work in `LOG.md`.

For every substantial work session, append:
- date/time (UTC)
- agent/tool name
- files changed
- summary of changes
- risks / follow-ups
- known issues

Also maintain runtime logs in `/logs/` for the app itself.

---

## 3. Product Mode: Full Autopilot

This project is explicitly designed for **fully autonomous operation** in **paper trading mode**.

The bot should be able to:
- wake itself on schedule via `cron`, `systemd`, and/or long-running services
- fetch market and alternative data
- scrape Capitol Trades and other public sources
- normalize noisy raw disclosure data into machine-readable records
- use AI to parse, summarize, rank, and enrich candidate signals
- generate trade intents
- validate intents through deterministic risk/policy gates
- place paper orders automatically
- monitor fills and position state automatically
- adjust stops/exits automatically
- close or rotate positions automatically
- emit alerts automatically
- recover from restart automatically

### Operating principle
AI may participate in:
- signal generation
- summarization
- ranking
- classification
- anomaly detection
- raw-text-to-JSON parsing
- politician trade interpretation
- lightweight market-context enrichment

But the execution path must still be:
**observable, testable, auditable, and policy-constrained**.

In practice:
- collectors fetch raw data
- parsers normalize it
- AI enriches or scores it
- deterministic validators approve/reject it
- the execution engine places the order
- every step is logged

This is still “fully automated.” It is not “unbounded black-box chaos.”

---

## 4. Scope of the System

Initial target scope:
- U.S. stocks and ETFs
- Alpaca paper trading account
- VPS deployment only
- fully automated scheduled operation
- Capitol Trades-driven politician signal ingestion
- price-action / momentum / trailing logic
- portfolio caps and policy/risk filters
- AI-assisted scoring/parsing
- MCP sidecars only where they add clear value

Deferred until base system is stable:
- options wheel automation
- live trading
- multi-broker routing
- mobile app
- advanced portfolio optimization
- non-U.S. assets

---

## 5. System Pipeline

Preferred pipeline:

```text
Collectors -> Normalizers -> AI Enrichment/Scoring -> Policy Gate -> Execution -> Monitoring -> Telemetry
```

Rules:
- every stage must have explicit input/output models
- every trade candidate must have a traceable provenance trail
- every order must link back to a source signal bundle
- jobs must be replayable from persisted state where practical

---

## 6. Core Strategy Modules

Implement strategy modules as isolated components with clean interfaces.

### A. Politician signal engine
This is a first-class signal source.

Primary early implementation:
- `CapitolTradesCollector` using **Playwright**
- `CapitolTradesNormalizer` for structured record extraction
- `PoliticianSignalScorer` for ranking and intent generation

Responsibilities:
- collect disclosure records from Capitol Trades
- preserve raw page text / extracted blocks / metadata for audit
- normalize politician name, issuer, ticker, side, date, amount range, filing/publication dates
- map records into internal disclosure schemas
- classify buy/sell strength and freshness
- generate machine-readable trade intents

Important:
- delayed disclosures must be modeled as delayed signals, not instant edge
- data quality must be tracked explicitly
- raw source artifacts should be persisted for debugging
- collector/parser/scorer must be replaceable independently

### B. Technical / price-action engine
Support event-driven or scheduled strategies such as:
- trailing stop logic
- laddered buying logic
- breakout / pullback logic
- regime filters
- volatility filters
- trend confirmation
- momentum ranking

### C. AI enrichment engine
Use AI to:
- parse messy disclosure text into strict JSON
- infer missing structured fields conservatively
- classify confidence and ambiguity
- rank conflicting candidates
- summarize why a signal is interesting

Mandatory rules:
- prompts must be versioned
- outputs must be schema-validated
- model/provider must be logged
- malformed AI output must fail closed
- AI must not bypass the policy gate

### D. Portfolio / risk engine
Must validate all trade intents before execution.

Examples:
- max position size
- max symbol exposure
- max daily turnover
- max concurrent positions
- max daily loss in paper mode
- duplicate order prevention
- cooldown windows
- stale-signal rejection
- no-trade windows
- market-hours constraints
- concentration limits
- reject trades with unresolved parser ambiguity

### E. Execution engine
Responsible for:
- idempotent order submission
- retries with backoff
- order status reconciliation
- bracket/exit handling where applicable
- partial fill handling
- position sync with broker state
- linking each order to its originating signal bundle

### F. Scheduler / orchestrator
Use one or more of:
- `systemd` services for long-running workers
- `systemd` timers for restart-safe scheduled automation
- `cron` for simple coarse jobs where appropriate
- dedicated process loops for active market monitoring

Avoid fragile desktop-only scheduling.

---

## 7. Data Source Rules

### Capitol Trades collection standard
Capitol Trades is the preferred initial public signal source.

The site is JavaScript-heavy, so the default collector should use **Playwright** rather than naive `requests` HTML fetching.

Collector expectations:
- run headless on Ubuntu VPS
- support retries and timeouts
- support DOM/content drift detection
- emit structured extraction diagnostics
- store minimal raw capture artifacts for debugging
- deduplicate records by stable content hash

Do not weld site selectors directly into strategy code.
Keep all site-specific extraction logic inside adapters under `app/data/politicians/`.

### Official/public source fallback
Where useful, design the adapter layer so Capitol Trades can be supplemented or replaced by official disclosure sources later.

### Market data
Use broker/market-data adapters rather than reaching directly into strategy code.

---

## 8. Recommended Dependencies

Core early dependencies should include:
- `alpaca-py`
- `playwright`
- `google-genai` for Gemini integration
- `pydantic`
- `httpx`
- `tenacity`
- `sqlalchemy` or `sqlite3` depending on stage
- `pytest`
- `mypy`
- `ruff`
- `black`

Notes:
- prefer `alpaca-py` over legacy Alpaca Python clients
- prefer `google-genai` over deprecated older Gemini Python packages
- if another LLM provider is added, keep the LLM client behind a provider abstraction

---

## 9. Tooling Expectations for Agents

### Codex CLI
Use for:
- implementation
- refactoring
- test generation
- bug fixing
- repo-wide cleanup
- interface tightening
- infra scaffolding

### Gemini CLI
Use for:
- alternative design review
- second-opinion architecture critique
- disclosure parsing prompt iteration
- data-source research support
- parser/scoring prompt evaluation

### OpenClaw agents
Use where they materially help with:
- automation workflows
- structured multi-step changes
- repetitive maintenance tasks

### MCP usage
MCP sidecars are allowed for:
- research support
- operator tooling
- development acceleration
- non-critical enrichment

Do not require interactive MCP access on the critical execution path.
The autonomous trading loop must keep functioning without a human chatting at it.

### Rule
Do not outsource judgment blindly to other agents.
All generated output must be reviewed for:
- correctness
- security
- coherence with repo architecture
- consistency with AGENTS.md

---

## 10. Broker & Data Abstraction Rules

### Broker integration
The broker layer must be abstracted.

Even if Alpaca is the only active implementation today, define a broker interface so the app is not welded to one provider.

The Alpaca implementation should support:
- account fetch
- asset lookup
- order submit/cancel/replace
- order status lookup
- positions
- clock/calendar
- historical bars
- streaming updates if used

### Data ingestion
Alternative data sources must use adapters.
Never hardwire a third-party site directly into core strategy logic.

Each adapter should expose:
- fetch
- normalize
- validate
- cache/persist if needed
- error classification
- provenance metadata

---

## 11. Runtime & Ops Standards

### Mandatory runtime behaviors
- environment-variable based config
- separate config for local vs VPS
- separate config for paper vs future live
- health checks
- startup validation
- graceful shutdown
- restart-safe job behavior
- lock files or distributed locks for mutually exclusive jobs
- log rotation
- metrics where practical
- alerts on repeated failure
- persisted bot state

### Scheduling standards
Every scheduled job must be:
- idempotent
- timestamp-aware
- safe to rerun
- protected against overlap
- explicit about market-hours behavior
- explicit about paper-mode behavior

Preferred scheduling split:
- `systemd` services for long-running workers and stream consumers
- `systemd` timers or `cron` for periodic scans and housekeeping

### Persistence
Use a proper persistent store for bot state.
Preferred options:
- SQLite for early local development
- PostgreSQL on VPS for persistent multi-job operation

Never rely only on in-memory state for autonomous job coordination.

---

## 12. Testing Standards

Agents must add tests for:
- disclosure extraction/parsing
- politician disclosure normalization
- signal scoring
- AI-output schema validation
- risk validation
- order intent validation
- scheduler overlap protection
- retry behavior
- serialization/deserialization
- config parsing
- content-hash deduplication

Test categories should include:
- unit tests
- integration tests
- parser golden-file tests
- paper-trading smoke tests
- regression tests for previously fixed bugs

When changing behavior:
- update existing tests
- add new tests where appropriate
- document edge cases in code or docs

---

## 13. AI Usage Standards Inside the Product

AI is allowed inside the product, but must be used deliberately.

Good uses:
- summarize disclosure text
- map narrative text into structured trade candidates
- classify market/news context
- rank multiple candidate trades
- detect anomalies in logs or strategy output
- normalize semi-structured scraped content into JSON

Bad uses:
- raw prompt in, immediate blind market order out
- hidden prompts with no traceability
- non-versioned prompts driving core capital decisions
- silent model/provider changes without documentation

If AI influences a trade decision, log:
- model/provider used
- prompt version
- input summary/hash
- output summary/hash
- confidence/score if available
- downstream validator decision

All AI outputs must be validated against explicit schemas before use.

---

## 14. Security & Secrets

Never hardcode secrets.

Use:
- `.env` locally
- environment variables or secret manager on VPS
- `.env.example` for documentation only

Must never commit:
- API keys
- broker secrets
- session tokens
- personal credentials

Agents must also:
- redact secrets from logs
- avoid echoing secrets in terminal output
- validate required env vars on startup
- separate paper credentials from any future live credentials

---

## 15. Definition of Done

A task is not done unless most of the following are true:
- code builds/runs
- tests pass
- lint passes
- types pass
- docs updated if relevant
- `LOG.md` updated
- no obvious dead code introduced
- no secrets leaked
- no unexplained architecture drift
- new behavior is observable in logs/metrics if applicable

---

## 16. First Build Priorities

Agents should prioritize work in this order:

1. repo scaffolding
2. config management
3. persistence layer
4. Alpaca paper broker adapter
5. job framework and scheduler assets
6. Capitol Trades Playwright collector
7. disclosure normalization pipeline
8. AI parser/scoring layer
9. risk engine
10. execution engine
11. position manager and telemetry
12. Docker + systemd + cron deployment assets
13. VPS hardening and operational docs

---

## 17. Required Housekeeping Files

Agents should maintain or create these early:
- `README.md`
- `LOG.md`
- `.env.example`
- `.gitignore`
- `pyproject.toml`
- `Makefile`
- `docker-compose.yml` or equivalent
- `infra/systemd/`
- `infra/cron/`
- `tests/`

Useful additions:
- `ARCHITECTURE.md`
- `OPERATIONS.md`
- `DECISIONS.md`
- `PROMPTS.md`
- `SCHEMAS.md`

---

## 18. Forbidden Shortcuts

Agents must not:
- dump everything into one file
- mix broker calls directly into strategy logic
- bypass logging
- bypass validation to “just make it work”
- rely on manual desktop clicking as part of runtime
- leave scheduling behavior undocumented
- ship untyped spaghetti code
- silently change schema or behavior without updating docs/tests
- use deprecated SDKs when an official supported SDK exists

---

## 19. Session-End Protocol

At the end of every meaningful work session, the agent must:
1. summarize what changed
2. list what remains
3. update `LOG.md`
4. note risks / assumptions
5. leave the repo in a runnable or clearly explainable state

---

## 20. Default Philosophy

STONKMANCER should feel like:
- a quant side-project with startup energy
- a bot-first product
- a clean operator experience
- an autonomous paper-trading machine
- a serious codebase, not a hackathon mess

Build it sharp. Build it modular. Build it like it might go live later.
