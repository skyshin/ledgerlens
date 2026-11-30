# LedgerLens — Software Design Document (SDD)

**Status:** Draft, prepared 2026-11-29. For Sean's approval. Anything marked **Assumption** is a proposal, not a decision.

**Sources:** business plan draft (2026-11-26); `PRD.md`; `ontology.md`. The stack below is taken from the business plan draft and is the first decision Sean needs to confirm or change.

## 1. Architecture overview

```
                         ┌────────────────────┐
                         │   Web dashboard    │  apps/web (React/TS — Assumption)
                         │  (FinOps/ML/Eng)   │
                         └────────┬───────────┘
                                  │ HTTPS / REST + SSE
                         ┌────────┴───────────┐
                         │      API service   │  services/api
                         │  auth · workspaces │
                         │  budgets · reports │
                         └────┬───────┬───────┘
                              │       │
              ┌───────────────┘       └───────────────┐
              │                                       │
   ┌──────────┴───────────┐              ┌────────────┴──────────┐
   │  Ingestion service   │              │   Attribution engine  │
   │  connectors (read-   │  usage       │   rule graph · FOCUS  │
   │  only) · normalise   │  events ───► │   normalisation ·     │
   │  to FOCUS 1.4        │              │   cost records        │
   └──────────┬───────────┘              └────────────┬──────────┘
              │                                       │
              │                          ┌────────────┴──────────┐
              │                          │    Policy engine      │
              │                          │    FSM budgets/caps · │
              │                          │    circuit breakers   │
              │                          └────────────┬──────────┘
              │                                       │ interventions
              ▼                                       ▼
   ┌──────────────────────┐              ┌──────────────────────┐
   │  Postgres (OLTP)     │              │  ClickHouse (ledger) │
   │  workspaces · users  │              │  cost records · audit│
   │  policies · budgets  │              │  log (append-only)   │
   └──────────────────────┘              └──────────────────────┘
```

**Design principles**

1. **The ledger is the trust core.** Everything else is replaceable; the ledger is not. It is deterministic, append-only, and re-derivable.
2. **No generative AI in the ledger.** Cost computation is pure functions over inputs. LLMs may (if Sean approves) explain anomalies — never compute a number.
3. **Read-only by default.** Connectors hold least-privilege, read-only credentials. The only write path into a customer's world is an explicit circuit-breaker action the customer configured.
4. **Cross-vendor from day one.** No single-vendor assumptions anywhere in the schema; every record names its vendor and normalises to FOCUS.
5. **Deterministic policy as FSMs.** Budgets and caps are finite-state machines with explicit transitions (see §5), not thresholds buried in code. This is the founder's formal-methods strength, productised.

## 2. Components

| Component | Responsibility | Tech (Assumption) |
|---|---|---|
| `apps/web` | Dashboard: spend views, P&L, budgets, alerts, audit log | TypeScript + React; server-rendered shell |
| `services/api` | REST API, auth (SSO/SAML), workspace scoping, report generation | Go |
| `services/ingestion` | Connector runtime: poll gateway/billing APIs, emit usage events | Go (connectors) |
| `services/attribution` | Rule graph: usage events → FOCUS cost records with lineage | Rust (deterministic core) or Go |
| `services/policy` | FSM policy evaluation; circuit breaker execution; audit log writes | Go |
| `packages/focus` | FOCUS 1.4 schema types, validation, export | Shared lib |
| `packages/policy-dsl` | Policy definition language (budgets, caps, thresholds) + validator | Shared lib |
| `evals/` | Attribution eval harness: golden fixtures, property tests, synthetic workloads | See `testing.md` |

**Monorepo layout (Assumption):**

```
ledgerlens/
  apps/web/                 dashboard
  services/{api,ingestion,attribution,policy}/
  packages/{focus,policy-dsl}/
  evals/                    attribution eval harness + fixtures
  docs/                     this documentation set
  infra/                    docker compose, migrations, deploy
```

## 3. Data model

Full definitions, relations, and invariants live in `ontology.md`. Summary of the core tables:

| Store | Tables |
|---|---|
| Postgres | `workspace`, `user`, `workspace_membership`, `connector`, `agent`, `allocation_rule`, `budget`, `policy`, `intervention`, `report` |
| ClickHouse | `usage_event`, `cost_record`, `audit_entry` (append-only, hash-chained) |

**Key rules:**

- Every `cost_record` carries: `source_event_ids`, `rule_version`, `allocation_path`, `vendor`, `focus_version`. A record without lineage is invalid.
- `cost_record` rows are **immutable**. Corrections are new records that supersede (never mutate) — the ledger is append-only.
- `audit_entry` rows are hash-chained: each entry includes the hash of the previous entry, so tampering is detectable.
- Workspace isolation is enforced at the query layer (every query carries `workspace_id`) and tested (see `testing.md`).

## 4. APIs

### 4.1 Ingestion (internal)

- Connectors emit `UsageEvent`s: `{ connector_id, vendor, event_type, occurred_at, raw_payload, trace_id? }`.
- Events are validated, normalised to FOCUS, and handed to the attribution engine. Malformed events go to a dead-letter queue with the raw payload preserved — never silently dropped.

### 4.2 Public REST API (v1, draft)

| Endpoint | Purpose |
|---|---|
| `GET /v1/spend/summary?workspace_id=&from=&to=&group_by=team\|product\|customer\|agent` | Aggregated spend |
| `GET /v1/spend/per-outcome?metric=per_ticket\|per_customer\|per_revenue\|per_resolved_task` | Cost per outcome — cost per resolved task is the headline value metric (PRD §6) |
| `GET /v1/budgets` / `POST /v1/budgets` | Budget CRUD |
| `GET /v1/policies` / `POST /v1/policies` | Policy CRUD |
| `GET /v1/interventions` | Circuit breaker history |
| `GET /v1/audit-log` | Tamper-evident audit entries |
| `GET /v1/reports/pnl?from=&to=` | Board-ready AI P&L |
| `GET /v1/export/focus?from=&to=` | FOCUS export (Pro+) |

Auth: session + API keys per workspace; SSO/SAML on Team tier and up. All endpoints are workspace-scoped; cross-workspace access returns 403.

### 4.3 Schema contracts at component boundaries

Every internal component boundary has a **typed, versioned schema contract**, validated at the boundary — never trusted on faith:

| Boundary | Contract |
|---|---|
| Ingestion → Attribution | `UsageEvent` schema (FOCUS 1.4 + `trace_id?`); malformed events go to the dead-letter queue |
| Attribution → Policy | `CostRecord` schema with lineage fields; a record without lineage is rejected |
| Policy → API / Dashboard | `Intervention` + `Budget` state schemas; state transitions only via the FSM |
| API → Dashboard | Versioned REST response types (`v1`); breaking changes bump the API version |

Contracts are defined as types in the shared packages (`packages/focus`, `packages/policy-dsl`) and enforced by tests: a boundary that accepts an untyped payload is a bug. (Source: research report 2026-11-29 §1 — typed schema contracts are table stakes for multi-agent systems.)

## 5. Policy engine (FSM)

Each budget/policy is a finite-state machine. Example — monthly team budget:

```
States:      OK ──► WARNING ──► BREACH ──► ACTIONED
                ▲              │              │
                └──── reset (new period) ─────┘

Transitions:
  OK → WARNING   spend ≥ 80% of budget (configurable)
  WARNING → BREACH   spend ≥ 100% of budget
  BREACH → ACTIONED  circuit breaker fires (pause / reroute / downgrade / hold)
  ACTIONED → OK      new billing period, or manual reset by an admin
  WARNING → OK       spend falls below threshold (e.g. after a reroute)
```

**Per-run USD budget enforcement (first-class).** In addition to period budgets, a *per-run* USD budget is a first-class policy component: the FSM evaluates a run's spend as it accrues, summed across every vendor and gateway the run touches (cross-vendor), and enforces **pre-spend** — the breaker fires *before* the cost is incurred (pause / reroute / hold), not only after a period budget is breached. A run that would exceed its per-run budget is stopped mid-run; the ledger records the spend up to the stop point and the intervention that stopped it.

- Policies are data, not code: defined in the policy DSL (`packages/policy-dsl`), versioned, and validated before activation.
- Every transition writes an `audit_entry` with the policy id, the triggering spend snapshot, and the resulting state.
- Circuit breaker actions are **idempotent** (re-firing the same action is a no-op) and **reversible** where the vendor API allows it (pause → resume).
- **Assumption:** exact vendor APIs for pause/reroute vary by gateway; the breaker executes through per-connector adapters, and a connector that cannot enforce degrades to alert-only with a clear "unenforced" flag in the UI.

## 6. Integrations

| Vendor / system | What we read (read-only) | Enforcement support |
|---|---|---|
| OpenAI, Anthropic | Usage + billing APIs | Pause via key/project controls — **Assumption**, verify per vendor |
| Bedrock, Vertex, Azure OpenAI | Usage + billing APIs | Alert-only in MVP unless a control API exists |
| Copilot, Cursor, Claude Code | Seat + usage reporting | Alert-only in MVP |
| SaaS agents | Vendor billing/usage exports | Alert-only in MVP |
| Cloud billing (AWS/GCP/Azure) | Cost & Usage Reports / billing export | N/A (cost source only) |
| OpenTelemetry | Trace correlation (`trace_id` → cost record) | N/A |

## 7. Security

- **Read-only connectors, least privilege.** Credentials are stored encrypted, scoped per workspace, and never logged.
- **No customer code execution.** The product never runs customer code; it only reads usage data and (when configured) calls vendor control APIs.
- **PII minimisation.** Usage events carry identifiers needed for attribution (user/team/agent ids); free-text prompts and outputs are never ingested. **Assumption:** prompt text is excluded entirely; confirm with pilot teams whether any prompt metadata is needed.
- **Workspace isolation** enforced at the query layer and covered by tests.
- **Audit log** is append-only and hash-chained; exports are signed.
- **SOC 2 from day one:** controls (access logging, encryption at rest/in transit, secret handling, change review) are part of the definition of done, not a later project. SOC 2 Type I "in progress" is the 90-day target.

## 8. Scalability & reliability (targets — Assumptions)

- Ingestion: sustain 10k usage events/sec per workspace at Team tier; backpressure via queue, never data loss (dead-letter, not drop).
- Attribution: batch + streaming; a full re-derivation of a workspace's ledger for a month completes in under 10 minutes.
- Dashboard: p95 < 300 ms for summary queries over 30 days (ClickHouse pre-aggregations).
- Availability target: 99.9% for the API/dashboard; ingestion lag target < 5 minutes.

## 9. Decisions needed (Sean)

1. Confirm or change the stack (Go/Rust, Postgres + ClickHouse).
2. Which 3 gateways for the MVP.
3. Dashboard framework (React assumed) and hosting (VPC/on-prem story for Enterprise).
4. Whether the attribution core is Rust or Go — Rust is proposed for the deterministic core (no runtime surprises), Go for everything else.
5. Confirm prompt text is never ingested.
