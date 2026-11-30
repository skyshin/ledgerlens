# LedgerLens — Product Requirements Document (PRD)

**Status:** Draft, prepared 2026-11-29. For Sean's approval. Gated by the Dec 15, 2026 keep-or-park decision (100+ waitlist signups AND 3+ pilot teams to keep).

**Sources:** business plan draft (2026-11-26); landing page copy at https://skyshin.github.io/ledgerlens/; repo Gemini evaluation 8.0/10 PURSUE; stats re-verified Nov 2026 (see README.md). Anything marked **Assumption** could not be verified against a source.

## 1. Problem

1. **AI spend is un-attributable.** Tokens, inference calls, GPU hours, and SaaS-agent seats are billed by different vendors in different units, with no common ledger. A single customer's usage can spike 10x in a week and nobody sees it until the invoice arrives.
2. **ROI is unprovable.** 56% of CEOs saw neither increased revenue nor cost reduction from AI (PwC 2026 Global CEO Survey, n=4,454). Gartner projects at least 50% of GenAI projects will overrun budgets through 2028. Boards now demand audit-ready AI P&L and teams cannot produce it.
3. **Existing tools watch the wrong thing.** Observability tracks latency and quality; cloud FinOps tracks infrastructure; model-tuning tools tune models. Nobody provides cross-vendor financial telemetry plus automated enforcement across gateways, coding assistants, and SaaS agents.
4. **Agents execute without a budget.** 40% of firms already allow AI to execute directly, yet only 5% have full security/governance controls. An agent chain can loop, retry, and spawn sub-agents with no spending limit.

## 2. Users

| Persona | Who | What they need |
|---|---|---|
| **FinOps lead** | Owns cloud/AI spend reporting; prepares the AI P&L for the CFO | Audit-ready, reproducible cost per team/product/customer; FOCUS export; board-ready reports |
| **ML platform engineer** | Runs the gateways and agent infra; gets paged when spend spikes | Real-time visibility per agent/task; anomaly alerts; a way to stop a runaway chain without a deploy |
| **Engineering manager** | Owns a team's agent budget | Cost per outcome (per ticket, per report, per customer); forecast vs budget; who on the team is spending what |
| **CFO / finance** | Signs the AI budget | A number they can trust and defend: deterministic, re-derivable, signed |

**Target segment (wedge):** mid-market and enterprise teams running 6+ AI tools (58% of enterprises) with no per-unit cost tracking (only 44% track it). Pilot users: 3–5 friendly ML teams.

## 3. Jobs to be done

1. "When the monthly AI invoice arrives, I can explain every dollar by team, product, and customer — and defend it."
2. "When an agent chain starts looping, it stops itself before it costs us real money."
3. "When my CFO asks for AI ROI, I hand over a P&L: cost per outcome, not a total."
4. "When we add a new model gateway or coding assistant, its spend shows up in the same ledger with no code changes."

## 4. Features

### 4.1 Ingestion (Connect) — MVP: 3 gateways

- Read-only connectors to model gateways (OpenAI, Anthropic, Bedrock, Vertex, Azure OpenAI), coding assistants (Copilot, Cursor, Claude Code), SaaS agents, and cloud billing.
- Normalisation onto **FOCUS 1.4** as the common cost schema.
- No code changes in the customer's agents. Connectors are read-only (least privilege).
- **MVP scope:** ingestion + attribution for 3 gateways (which three is a Sean decision — see §7). Coding-assistant and SaaS-agent connectors follow.

### 4.2 Attribution engine (Attribute) — the trust core

- Rule-based allocation graph maps every token, call, and GPU-second to team, product, customer, feature, and agent task.
- **Deterministic:** same inputs + same rule version = same ledger, bit-for-bit. Finance can re-derive and sign it.
- **No generative AI in the ledger.** The ledger is a computation, not a judgement.
- Every cost record carries full lineage: source event IDs, rule version, allocation path (see `ontology.md`).

### 4.3 Policy engine (Enforce)

- Budgets, per-customer caps, per-task cost ceilings, anomaly thresholds as deterministic finite-state-machine policies.
- Policy states: `OK → WARNING → BREACH → ACTIONED` (see `SDD.md` §5).
- Circuit breaker actions: **pause** a runaway chain, **reroute** to a cheaper model, **downgrade** a tier, or **hold for approval**.
- Every intervention is written to a tamper-evident, append-only audit log (hash-chained).

### 4.4 P&L dashboard

- Cost per outcome: per customer, per ticket resolved, per report generated, per dollar of revenue.
- Forecast vs budget; anomaly alerts; board-ready AI P&L reports.
- FOCUS export (Pro tier and up).

### 4.5 Pricing tiers (teaser — subject to Sean's approval)

| Tier | Price | Includes |
|---|---|---|
| Free | $0 | 1 workspace, 1M tokens/mo tracked, 30-day history |
| Pro | $99/mo | 5 workspaces, 50M tokens/mo, circuit breakers, FOCUS export |
| Team | $299/mo | 20 workspaces, 500M tokens/mo, SSO, anomaly detection, board P&L reports |
| Enterprise | Custom | Unlimited volume, on-prem/VPC deployment, custom policies, audit support |

Optional savings share: 10% of measured, verified savings in year one, capped at $2,000/mo.

## 5. Non-goals (for the MVP and the 90-day window)

- **Not an observability tool.** No latency/quality tracing beyond the trace correlation needed for attribution (OpenTelemetry-compatible).
- **Not a model tuner.** No prompt optimisation, no model selection advice beyond cost-based rerouting.
- **Not a cloud FinOps replacement.** No infrastructure cost management; cloud billing is ingested only as a cost source.
- **No generative AI inside the ledger.** Ever. (LLMs may be used in the product's *explanations* of anomalies — see §7 open questions — but never in the computation of a cost record.)
- **No mobile app.** Web dashboard only.
- **No multi-tenant data sharing.** Workspaces are strictly isolated; no cross-customer benchmarking in the MVP.

## 6. Success metrics

| Metric | Target | When |
|---|---|---|
| Waitlist signups | 100+ | Dec 15, 2026 (keep-or-park gate) |
| Pilot teams confirmed | 3+ | Dec 15, 2026 (keep-or-park gate) |
| MVP ingestion + attribution | 3 gateways live | Jan 25, 2027 (60 days) |
| Paying teams | 10 | Jan 25, 2027 |
| Public case studies | 2 | Jan 25, 2027 |
| Circuit breakers live; FOCUS export | shipped | Feb 24, 2027 (90 days) |
| SOC 2 Type I | in progress | Feb 24, 2027 |
| MRR | $10K | Feb 24, 2027 |
| Attribution accuracy | 100% of ingested spend allocated; conservation invariant holds on every run (see `testing.md`) | every release |
| Cost per resolved task | tracked as the value metric (see §4.4) | every release |

**North-star (assumption, to be confirmed):** dollars of runaway spend stopped per month, as measured by the audit log — the number that proves the product pays for itself.

## 7. Open questions (Sean decides)

1. Which 3 gateways for the MVP? (Candidates: OpenAI, Anthropic, Bedrock — the three with the most mature usage/billing APIs.)
2. May an LLM be used to *explain* anomalies in plain language (never to compute costs), or is the product fully LLM-free in the user-facing surface too?
3. Is the savings-share (10%, capped $2,000/mo) part of the launch pricing, or a pilot-only mechanic?
4. What is the pilot success criterion per team — a savings report the CFO accepts, a stopped runaway chain, or both?
5. On-prem/VPC for Enterprise: is that a real 2027 commitment or a sales placeholder?

## 8. Competitive note

Microsoft shipped FinOps-for-AI natively at Ignite (Nov 17, 2026): Agent 365 Cost Management with hard per-agent spending caps — but only inside one tenant, only per user/agent per month, and with no per-run, cross-vendor, or pre-spend enforcement (Azure OpenAI has no hard cap at all). Single-vendor cost views will be free inside each vendor's stack. **The wedge is cross-vendor, per-run, and pre-spend:** one ledger across all gateways, assistants, and SaaS agents; enforcement that stops a run *before* the money is spent, not after the month's budget is gone; ledger-grade attribution finance can re-derive and sign; and SMB/API-first pricing ($99–$299/mo) against Microsoft's enterprise tenant model. The value metric is **cost per resolved task** — the number a pilot team can verify against its own tickets, not a dashboard total.
