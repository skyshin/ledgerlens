# LedgerLens — Development Documentation

**Status:** Draft scaffold, prepared 2026-11-29. Nothing here is committed to the repo yet — Sean approves before anything is committed or published. The product itself is gated by the **Dec 15, 2026 keep-or-park decision** (100+ waitlist signups AND 3+ pilot teams to keep; fewer than 40 signups and no pilot team to park, moving to VeritasAI). These docs are preparation so development can start fast if the decision is "keep".

## What LedgerLens is

LedgerLens is the spend control plane for agentic AI — a **web dashboard SaaS** (not a mobile app). Companies run AI across model gateways, coding assistants, and SaaS agents, but nobody can say what any of it costs per outcome. LedgerLens:

1. **Connect** — read-only connectors to model gateways (OpenAI, Anthropic, Bedrock, Vertex, Azure OpenAI), coding assistants (Copilot, Cursor, Claude Code), SaaS agents, and cloud billing, normalised on **FOCUS 1.4**. No code changes in the customer's agents.
2. **Attribute** — a deterministic, rule-based engine maps every token, call, and GPU-second to team, product, customer, feature, and agent task. Same input, same ledger — finance can re-derive and sign it. **No generative AI in the ledger itself.**
3. **Enforce** — a finite-state-machine policy engine with budgets, per-customer caps, and anomaly thresholds. A runaway chain gets paused, rerouted to a cheaper model, downgraded, or held for approval — with a tamper-evident audit log of every intervention.

One-liner: *"Know what every AI agent costs — before the bill lands."*

## Repo map

| File | Purpose |
|---|---|
| `README.md` (this file) | Project overview, quickstart, repo map |
| `PRD.md` | Product requirements: users, jobs to be done, features, non-goals, success metrics |
| `SDD.md` | Software design: architecture, components, data model, APIs, integrations, security |
| `ontology.md` | Domain ontology: entities, relations, invariants |
| `design.md` | UX/product design: dashboard flows, key screens, states |
| `dev.md` | Development guide: setup, workflow, testing, CI, branching, how Claude Code works in this repo |
| `CLAUDE.md` | Instructions file for Claude Code sessions |
| `testing.md` | Test strategy, including the attribution eval harness |
| `FEASIBILITY.md` | Verdict on the Claude Code + Gemini + Google services workflow, with honest limits |

The live landing page and waitlist are a separate, already-shipped artifact: the public repo is **github.com/skyshin/ledgerlens**, live at **https://skyshin.github.io/ledgerlens/**. The business plan draft lives at `~/workspace/goals/startup-ideas-ranking-and-new-ai-idea/files/ledgerlens-business-plan-draft.md`.

## Key facts (sourced)

- **Gemini evaluation (repo pipeline):** 8.0/10, verdict PURSUE — Problem 9, Market 8, Uniqueness 7, Feasibility 8.
- **Market:** cloud FinOps $15.77B (2026); AI cost-management platforms $0.40–0.80B (2026) → $2.42–4.84B by 2032, ~35% CAGR.
- **Evidence stats (all re-verified against primary sources, Nov 2026):** 98% of FinOps practitioners surveyed manage AI spend — FinOps Foundation, State of FinOps 2026, n=1,192; 44% track per-unit inference cost — Deloitte, State of AI in the Enterprise, Oct 2026, n=3,500; 56% of CEOs saw neither increased revenue nor cost reduction from AI — PwC 29th Global CEO Survey, n=4,454; median Cloud Efficiency Rate fell 80% → 65% — CloudZero/Benchmarkit, Feb 2026, n=475.
- **Wedge:** mid-market and enterprise teams running 6+ AI tools (58% of enterprises) with no per-unit cost tracking (only 44% track it).
- **Pricing (teaser):** Free $0 (1 workspace, 1M tokens/mo, 30-day history); Pro $99/mo (5 workspaces, 50M tokens/mo, circuit breakers, FOCUS export); Team $299/mo (20 workspaces, 500M tokens/mo, SSO, anomaly detection, board P&L reports); Enterprise custom (unlimited, on-prem/VPC, custom policies, audit support). Optional savings share: 10% of measured, verified savings, capped at $2,000/mo.
- **Validation state:** waitlist 0 signups as of Nov 27, 2026. Weekly waitlist check runs Mondays ~9:40am PST.
- **Competitive context:** Microsoft shipped FinOps-for-AI natively at Ignite (Nov 17, 2026) — Agent 365 Cost Management with per-agent spending caps. The wedge must be **cross-vendor**, not a single-vendor cost view. Observability tools (Langfuse, LangChain, Braintrust) track latency/quality, not money; cloud FinOps incumbents (CloudHealth, Apptio, Kubecost, CloudZero) are built for infrastructure, not per-token agent spend.

## Milestones (from the business plan draft)

- **30 days (by Dec 26, 2026):** 100 waitlist signups; 3 pilot teams confirmed; pilot savings reports drafted.
- **60 days (by Jan 25, 2027):** MVP ingestion + attribution for 3 gateways; first 10 paying teams; 2 public case studies.
- **90 days (by Feb 24, 2027):** circuit breakers live; FOCUS export; SOC 2 Type I in progress; $10K MRR.

## Quickstart (for developers)

> **Assumption — to be confirmed by Sean:** the stack below is taken from the business plan draft (Go/Rust ingestion, Postgres + ClickHouse ledger, FOCUS-normalised schema, OpenTelemetry trace correlation, SSO/SAML, SOC 2 from day one). It is a starting proposal, not a decided architecture. See `SDD.md` for the rationale and the decision points.

```bash
# 1. Clone (read access; writes go through the GitHub web UI until CLI auth is set up)
git clone https://github.com/skyshin/ledgerlens.git
cd ledgerlens

# 2. Read first: PRD.md, ontology.md, SDD.md — then CLAUDE.md
# 3. Copy env template and fill in gateway API keys (never commit secrets)
cp .env.example .env

# 4. Start local services (see dev.md for the full setup)
docker compose up -d        # postgres + clickhouse
go run ./cmd/api            # API service
npm run dev --workspace=apps/web   # dashboard
```

## How to work in this repo

1. Read `PRD.md`, `ontology.md`, and `SDD.md` before writing code. The ontology is the shared vocabulary — use its entity names exactly.
2. Every change follows `dev.md` (branch, test, review). Nothing is committed without Sean's approval.
3. The attribution engine is the trust core: it is deterministic and fully tested (see `testing.md`). No generative AI inside the ledger, ever.
4. Decisions that change the product go in a decision record (see `dev.md` § Decision records) and are mirrored to Google Drive — see `FEASIBILITY.md` for the docs workflow.

## Assumptions log

Anything in these docs that could not be verified against a source is marked **Assumption**. The major ones:

- Stack (Go/Rust, Postgres + ClickHouse) is a proposal from the business plan draft, not a final decision.
- Exact gateway APIs and their rate limits/pricing are not yet verified against current vendor docs.
- SOC 2 timeline ("Type I in progress by Feb 2027") is a target, not a committed date.
- The 60/90-day milestones assume the Dec 15 keep decision and pilot teams being available.
