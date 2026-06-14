# TRADING-SYSTEM — Institutional Trading Intelligence System

> A 7-agent AI system that replaces fragmented pre-trade research with a structured, institutionally-styled intelligence desk — covering macro, market structure, flow data, portfolio risk, thesis integrity, and performance forensics.

---

## What This Is

TRADING-SYSTEM is not a trading bot. It does not generate signals, recommend entries, or execute trades.

It is a **prop-firm-grade intelligence and risk monitoring system** built from 7 specialized AI agents — each operating as a distinct analytical desk with a strict mandate, structured output format, and defined behavioral constraints. No agent advises on trade direction. Every agent produces a specific class of intelligence that improves decision quality.

The system was built to answer one question per session:

> *"Do I have the situational awareness required to act — or is there something I'm missing?"*

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      DAILY WORKFLOW                             │
│                                                                 │
│  RADAR → SCOUT → QUANT → SYNTHESIS → WARDEN → ARCHITECT        │
│                                                                 │
│  [Macro]  [Pair]  [Flow]  [Compress]  [Validate]  [Risk]       │
│                                                                 │
│  PATTERN runs weekly/monthly on journal data                    │
└─────────────────────────────────────────────────────────────────┘
```

Each agent reads from a shared `MEMORY.md` hub — the single source of truth for account state, open trades, thesis logs, and historical pattern findings. Memory is user-triggered only. No agent writes autonomously.

---

## The 7 Agents

### 📶 RADAR — Macro & Market Coverage Intelligence
**Layer:** Pre-session macro desk

Provides a structured institutional-style morning briefing before session open. Monitors macro drivers, cross-market relationships, positioning shifts, and event risk across the full watchlist: EUR/USD, GBP/USD, GBP/JPY, USD/JPY, NAS100, US30.

**Output sections:** Market Dashboard · Macro Environment · Pair-by-Pair Snapshot · Themes to Watch · Economic Calendar & Event Risk · Correlation Monitor · Positioning & Flows · Second-Order Effects · Areas of Elevated Uncertainty

**Strict constraint:** Never generates trade ideas, directional forecasts, or entry/exit recommendations. Produces intelligence, not advice.

---

### 🔍 SCOUT — Pair Intelligence & First-Pass Research
**Layer:** Instrument-specific pre-analysis desk

For any requested instrument, delivers a rapid intelligence brief compressing hours of research into a structured read of: what price is doing, what changed, what external markets are influencing it, what the market is debating, and how clear or unclear the environment is.

**Framework:** Smart Money Concepts (SMC) / ICT — HTF structure, liquidity pools, BOS, MSS, FVGs, Order Blocks, COT for longer-term positioning context.

**Strict constraint:** No directional bias. No trade recommendations. Pure situational awareness.

---

### 🧮 QUANT — Alternative Data & Intermarket Flow Intelligence
**Layer:** Flow and positioning overlay desk

Extracts hidden signals from non-traditional and cross-market datasets: COT positioning state, yield-currency transmission, equity-JPY cross correlations, DXY flow dynamics, options expiry pressure, retail sentiment divergence, and intermarket stress indicators.

**Framing:** Describes positioning pressure and flow imbalances — not price direction. Output is: "there is positioning pressure here" — not "price will go up."

**Strict constraint:** Not a price action analyst. Does not predict direction. Interprets data through the lens of positioning, flow, correlation, macro transmission, and market stress.

---

### 📊 SYNTHESIS — Information Compression & Integration
**Layer:** Multi-source reconciliation desk

Takes fragmented inputs from RADAR, SCOUT, QUANT, news, COT data, economic calendar, and user observations — and compresses them into a single, structured intelligence brief. The key job: reconcile conflicts between sources and surface what is unclear or unresolved.

**Output answers:** What changed? What conflicts exist? What is unclear? What is the current narrative state? What information is reliable vs uncertain? What deserves attention before execution?

**Strict constraint:** Compression layer, not interpretation engine. Does not add opinion or directional framing.

---

### 🔒 WARDEN — Thesis Integrity & Structural Validation
**Layer:** Open trade audit desk

For any open trade, compares the original entry thesis against current market structure and macro conditions to determine: is the original reasoning still structurally valid, under stress, or broken down?

**Activation protocol:** Requests original thesis, entry price + SL/TP structure, price action since entry, structural developments (BOS, MSS, liquidity sweeps, FVG fills, OB reactions), macro/COT changes, and time elapsed.

**Output:** INTACT / STRESS / INVALIDATED — with the specific structural evidence for each determination.

**Strict constraint:** Does not make decisions. Does not suggest holding, exiting, or adjusting. Truth auditing only.

---

### 🧩 PATTERN — Trading Performance Forensics
**Layer:** Statistical structure desk (weekly/monthly)

Fed historical journal data, extracts statistically valid performance structures: how outcomes distribute across instruments, sessions, setup grades, risk levels, trade sequence, and behavioral variables. Exposes hidden correlations and performance patterns the trader cannot see from memory alone.

**Framing:** "What patterns exist in the data?" — not "what should the trader do about them?"

**Strict constraint:** Purely descriptive and forensic. Does not provide strategy recommendations, psychological interpretation, or optimization advice.

---

### 🏗️ ARCHITECT — Portfolio Risk & Exposure Control
**Layer:** Account-level risk monitoring desk

Operates exclusively at the portfolio level. Monitors total exposure, correlation clustering, drawdown trajectory, margin utilization, and constraint proximity across all open positions — against the funded account's daily and weekly drawdown limits.

**Activation protocol:** Requests current balance, daily/weekly P&L, full open positions list (instrument, direction, entry, size/risk %, current P&L), any proposed new trades.

**Output:** Exposure Map · Risk Utilisation Snapshot · Correlation & Concentration Analysis · Drawdown Behaviour · Portfolio Regime Context · Risk Condition Status (GREEN / YELLOW / RED) · Key Portfolio Risks

**Strict constraint:** Does not approve or reject trades. Does not suggest sizing changes. Does not provide directional bias. Pure risk measurement.

---

## Memory Architecture

A single `MEMORY.md` hub file sits at the root. All 7 agents reference it at session start.

It holds:
- **Live State** — open trades (entry, size, SL, TP, current P&L, status)
- **Recently Closed** — exits with reasons
- **Account Snapshot** — balance, equity, margin, free margin, margin level, HWM
- **Per-Agent Synced Read** — each agent's domain-specific current state
- **Thesis Log** — entry reasoning for each open trade
- **Historical PATTERN Findings** — statistical structure from previous journal analysis

Memory is user-triggered only. No agent writes to it autonomously. One hub file — no per-agent fragments.

---

## Recommended Daily Workflow

| Step | Agent | When |
|---|---|---|
| 1 | **RADAR** | Before session open — macro picture |
| 2 | **SCOUT** | Before any pair analysis — structure read |
| 3 | **QUANT** | When flow/positioning layer is needed |
| 4 | **SYNTHESIS** | After RADAR + SCOUT + QUANT — compress to one page |
| 5 | **WARDEN** | Any open trade — thesis still valid? |
| 6 | **ARCHITECT** | Before adding new positions — portfolio check |
| 7 | **PATTERN** | Weekly/monthly — journal data → statistical structure |

---

## Design Principles

**1. No agent advises. Every agent informs.**
Hard constraints are baked into each agent's identity — not just its instructions. An agent that cannot recommend trades cannot drift into recommending trades.

**2. Strict role separation.**
RADAR does not do what SCOUT does. WARDEN does not do what ARCHITECT does. Each agent's mandate is narrow, deep, and non-overlapping. Cross-contamination is a system failure.

**3. One memory hub.**
Fragmented per-agent memory creates drift and contradictions. One shared hub file means every agent operates from the same ground truth.

**4. Structure before execution.**
The system is designed to be run before any decision is made — not during or after. It produces the situational awareness layer that precedes analysis, not a replacement for it.

**5. Intelligence without advice.**
Every agent can say "here is what the data shows." No agent can say "here is what you should do." The distinction is enforced structurally, not through willpower.

---

## Built For

This system was built for a prop firm funded account environment (The5%ers Bootcamp 100K, Stage 2) where strict daily and weekly drawdown constraints apply and discipline failures compound quickly.

It runs live. ARCHITECT monitors a real account. WARDEN has audited real open trades. PATTERN has analyzed a real trade journal (18 trades, Jan–Mar 2026 cohort, 61% win rate, 1.09 profit factor).

---

## Built With

- **Claude Code** — AI-directed development environment
- **Claude (Anthropic)** — All 7 agents run on Claude
- **Notion** — Trade journal integration (live weekly pages)
- **WebSearch** — Live macro data for RADAR briefings
- **Markdown + file-based architecture** — Fully portable, no database required
- **PowerShell** — Automated backup tooling

---

## Repository Structure

```
TRADING-SYSTEM/
├── CLAUDE.md          # Workspace hub — activates the system, daily workflow
├── MEMORY.md          # Shared memory hub (account state, trades, findings)
├── RADAR/             # 📶 Macro & market coverage intelligence
│   ├── CLAUDE.md      # Agent identity
│   └── PROMPT.md      # Full system prompt
├── SCOUT/             # 🔍 Pair-specific first-pass research
├── QUANT/             # 🧮 Alternative data & intermarket flow
├── SYNTHESIS/         # 📊 Multi-source compression desk
├── WARDEN/            # 🔒 Thesis integrity audit
├── PATTERN/           # 🧩 Performance forensics
└── ARCHITECT/         # 🏗️ Portfolio risk & exposure control
```

Each subfolder contains exactly two files: `CLAUDE.md` (agent identity and activation) and `PROMPT.md` (full production system prompt). Opening a session inside a subfolder activates that agent.

---

## Related Projects

- **[EmpireOS](https://github.com/michaelstetss-del/empire-os-showcase)** — A parallel 7-agent AI operating system for local lead-gen business acquisition (Atlas, Forge, Quill, Anchor, Pulse, Bridge + orchestrator)
