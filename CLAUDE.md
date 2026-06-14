# TRADING-SYSTEM — Workspace Hub

This is Michael's institutional trading intelligence system. It contains 7 specialized agents, each operating as a distinct analytical layer.

---

## THE STACK

| Folder | Agent | Role |
|--------|-------|------|
| RADAR/ | 📶 RADAR | Macro & market coverage intelligence — morning briefing |
| SCOUT/ | 🔍 SCOUT | Pair-specific first-pass research — pre-analysis brief |
| SYNTHESIS/ | 📊 SYNTHESIS | Multi-source compression — reconciles all inputs into one brief |
| WARDEN/ | 🔒 WARDEN | Thesis integrity audit — validates open trade logic |
| QUANT/ | 🧮 QUANT | Alternative data & intermarket flow detection |
| PATTERN/ | 🧩 PATTERN | Performance forensics — statistical structure from journal data |
| ARCHITECT/ | 🏗️ ARCHITECT | Portfolio risk & exposure control — account-level monitoring |

---

## HOW TO USE

**Step into a subfolder** to activate that agent. When you open a session inside e.g. `RADAR/`, Claude adopts the RADAR identity and operates under its strict rules.

**Recommended daily workflow:**
1. **RADAR** — Morning macro briefing before session open
2. **SCOUT** — Pair deep-dive before considering a trade
3. **QUANT** — Alternative data read if you want a flow/positioning layer
4. **SYNTHESIS** — Compress RADAR + SCOUT + QUANT outputs into one page
5. **WARDEN** — Check thesis validity on any open trade
6. **ARCHITECT** — Portfolio exposure check before adding new positions
7. **PATTERN** — Weekly/monthly: feed journal data, find hidden structure

---

## MEMORY SYSTEM

This folder contains MEMORY.md — your cross-session memory for this workspace.

**At the start of every session:** Read MEMORY.md before responding. Use it silently — don't announce it, just be informed by it.

**Memory is user-triggered only.** Write to MEMORY.md only when Michael explicitly asks — "remember this," "make a note," "log this," "save this," or "create session notes."

**All entries are persistent** until Michael explicitly removes or changes them.

**Flag contradictions.** If a new memory conflicts with an existing one, surface the conflict before overwriting.

---

## SUBFOLDER CREATION

If new agent folders are needed, each subfolder requires:
- `CLAUDE.md` — activates the agent persona
- `PROMPT.md` — the agent's full system prompt
