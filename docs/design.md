# LedgerLens — UX / Product Design

**Status:** Draft, prepared 2026-11-29. For Sean's approval. Web dashboard only — no mobile app. **Assumption** marks anything not verified against a source.

**Sources:** landing page copy (visual language: dark navy `#0b1220`, panel `#111a2e`, accent green `#34d399`, accent blue `#7dd3fc`); `PRD.md`; `ontology.md`. The dashboard should feel like a continuation of the landing page, not a different product.

## 1. Design principles

1. **One number first.** Every screen leads with the single number that matters on that screen (spend this month, cost per ticket, budget remaining) and then lets the user drill down.
2. **Finance-grade trust is visible.** Every figure shows its lineage on demand: "this number comes from N events, rule version vX" — one click from any total to its derivation.
3. **Alarms are actions, not decorations.** A breach shows what fired, what it did, and how to reverse it — on the same screen.
4. **Unattributed spend is a first-class citizen.** It gets its own visible row, never hidden in a total.
5. **Dark, dense, calm.** The landing page's dark theme carries over. Dense tables are fine — this is a tool for people who live in spreadsheets — but the hierarchy must be obvious at a glance.

## 2. Information architecture

```
Dashboard (home)
├── Spend overview — totals, trend, forecast vs budget
├── Cost per outcome — per customer / per ticket / per report / per revenue $
├── Agents — spend by agent, runs, top spenders
├── Budgets & policies — FSM states, thresholds, actions
├── Interventions — circuit breaker history + audit log
├── Connectors — vendor integrations, sync health
├── Reports — AI P&L, savings reports, FOCUS export
└── Settings — workspace, users & roles, SSO, API keys
```

## 3. Key screens

### 3.1 Spend overview (home)

- **Hero figure:** spend this period vs budget, with a progress bar that changes colour at the warning threshold (80%) and breach (100%).
- **Trend chart:** daily spend, stacked by vendor, with forecast line to period end.
- **Top movers:** agents/teams whose spend changed most vs last period, with the reason if the system knows it (e.g. "new model version", "retry storm").
- **Unattributed spend row:** always visible, with a link to the events that could not be attributed and the suggested rule to fix it.
- **Alerts strip:** active warnings/breaches, each linking to the budget or intervention.

### 3.2 Cost per outcome

- A table: outcome (customer, ticket type, report type, revenue dollar) × cost × volume × unit cost × trend.
- The user picks the outcome metric; the table recomputes from the ledger (never from cached aggregates the user cannot audit).
- Each row links to the underlying cost records (lineage view).

### 3.3 Agents

- One row per agent: spend this period, runs, cost per run, top vendor, status (healthy / warning / paused by breaker).
- Click an agent → its runs, with per-run cost and the trace link; a run that was paused shows the intervention inline.

### 3.4 Budgets & policies

- Each budget/policy as a card showing its FSM state (OK / WARNING / BREACH / ACTIONED) as a visible state badge, current spend vs limit, and the action it will take on breach.
- Creating a policy is a form, not code: pick scope, limit, period, action (pause / reroute / downgrade / hold / alert-only). The DSL is generated from the form; the raw DSL is viewable and editable by advanced users.
- State transitions are listed as a timeline under each policy.

### 3.5 Interventions & audit log

- A chronological, append-only-looking list: time, policy, action, target, result (executed / failed / skipped), and a "reverse" button where the vendor API allows it.
- Each entry shows its hash-chain position; a "verify chain" action re-hashes the log and reports integrity.

### 3.6 Connectors

- One card per vendor: status (active / degraded / error), last sync, events ingested, and the exact permission scope granted (read-only, with the control scope called out separately if the breaker needs it).
- A broken connector shows what broke and what to do (re-auth, permission missing), and the spend gap it creates is flagged on the overview as "unmeasured since HH:MM".

### 3.7 Reports

- AI P&L: period selector, cost by team/product/customer, forecast, export as PDF/CSV.
- Savings report (for pilots and CFOs): spend before/after, interventions and their effect, verified savings figure.
- FOCUS export: date range, download; the export names the FOCUS version and the rule version it was generated from.

## 4. States and edge cases

| Situation | What the user sees |
|---|---|
| No connectors yet | Empty state with the three-step "Connect → Attribute → Enforce" and a guided connector setup (same copy as the landing page) |
| Connector degraded/error | Banner on overview: "OpenAI sync failing since 14:02 — spend since then is unmeasured"; the gap is quantified, not hidden |
| Budget breached, breaker fired | Red state on the budget card + intervention entry + (if configured) notification; the action and its reversal path are on the same screen |
| Unattributed spend | Always-visible row; a suggested allocation rule is offered (user approves it — rules are never auto-created) |
| Free tier limits hit | Clear upgrade prompt naming the exact limit (1M tokens/mo, 30-day history) and the tier that removes it |
| Loading / stale data | Every figure shows its as-of timestamp ("updated 3 min ago"); stale data is labelled, never presented as live |

## 5. Accessibility & responsiveness

- Dashboard is desktop-first (finance/ops teams work at desks) but must be usable on a laptop at 1280px; no mobile app, but key views must not break on a tablet.
- All state badges have text labels, not colour alone. Charts have table equivalents.
- Keyboard navigable; focus states visible.

## 6. Open questions (Sean decides)

1. Does the dashboard keep the landing page's dark theme, or offer a light theme? (Dark is assumed.)
2. Notifications: email only, or Slack/Teams too, for breach alerts?
3. Should pilot teams see a simplified "savings report" view as their home screen instead of the full dashboard?
