# LedgerLens — Domain Ontology

**Status:** Draft, prepared 2026-11-29. The shared vocabulary for the product. Every doc, API, and UI label must use these entity names exactly — if a name is wrong, fix it here first.

**Sources:** business plan draft; `PRD.md`; landing page copy. **Assumption** marks anything not verified against a source.

## 1. Entities

### Workspace
A tenant. One company (or one business unit, if the customer buys per-unit workspaces).
- `id`, `name`, `plan` (Free | Pro | Team | Enterprise), `created_at`
- Contains: users, connectors, agents, allocation rules, budgets, policies, cost records.
- **Invariant:** data never crosses workspaces. Every query and every record carries a `workspace_id`.

### User
A person with access to a workspace.
- `id`, `workspace_id`, `email`, `role` (admin | member | viewer | finance), `sso_subject?`
- **Invariant:** a user belongs to at least one workspace; roles are per-workspace, not global.

### Connector
A read-only integration to one vendor system (a gateway, a coding assistant, a SaaS agent, a cloud billing export).
- `id`, `workspace_id`, `vendor` (openai | anthropic | bedrock | vertex | azure-openai | copilot | cursor | claude-code | saas-agent | cloud-billing), `type`, `credential_ref` (never the secret itself), `status` (active | degraded | error), `last_sync_at`
- **Invariant:** credentials are read-only and least-privilege. A connector never holds a credential that can spend money or mutate customer data — except the narrow control scope a circuit breaker needs, which is explicit and separately approved per connector.

### Agent
A software agent (or agent system) whose spend is being tracked. An agent is a *logical* entity: one agent may consume from several vendors.
- `id`, `workspace_id`, `name`, `kind` (coding-assistant | saas-agent | custom-workflow | gateway-direct), `owner_team_id?`, `metadata`
- **Invariant:** every usage event must be attributable to an agent *or* explicitly marked unattributed (and unattributed spend is surfaced, never hidden).

### Run / Trace
One execution of an agent — a chain, a session, a job. Correlated to usage events by `trace_id` (OpenTelemetry-compatible).
- `id`, `workspace_id`, `agent_id`, `trace_id`, `started_at`, `ended_at?`, `outcome?` (e.g. ticket resolved, report generated — the "outcome" in cost-per-outcome)
- **Invariant:** a run's cost is the sum of the cost records linked to its trace. If a run has usage events with no trace, they are linked by agent + time window and flagged as `trace_inferred`.

### UsageEvent
One raw, vendor-reported unit of consumption: a token count, an inference call, a GPU-second, a seat-day.
- `id`, `workspace_id`, `connector_id`, `vendor`, `event_type`, `occurred_at`, `quantity`, `unit`, `raw_payload`, `trace_id?`
- **Invariant:** usage events are immutable and are never deleted. They are the evidence layer under the ledger.

### CostRecord
One line in the ledger: a quantity of spend, attributed to dimensions, with full lineage.
- `id`, `workspace_id`, `usage_event_ids[]`, `vendor`, `amount`, `currency`, `team_id`, `product_id`, `customer_id?`, `agent_id`, `task_id?`, `rule_version`, `allocation_path`, `focus_version`, `occurred_at`
- **Invariants:**
  - **Lineage:** a cost record without `usage_event_ids`, `rule_version`, and `allocation_path` is invalid.
  - **Conservation:** the sum of cost records derived from a set of usage events equals the vendor-reported total for those events (within rounding, defined per currency). See `testing.md`.
  - **Immutability:** cost records are never mutated. A correction is a new record that supersedes; the superseded record stays in the ledger, marked `superseded_by`.

### AllocationRule
A rule in the attribution graph: "usage from X, matching condition Y, is charged to team/product/customer Z".
- `id`, `workspace_id`, `version`, `priority`, `match` (vendor | agent | tag | trace pattern), `allocate_to` (team | product | customer | task), `created_by`, `created_at`
- **Invariant:** rules are versioned. A ledger recomputation pins a `rule_version`; changing a rule creates a new version and never rewrites history.

### Team / Product / Customer
Attribution dimensions. A team is an org unit inside the workspace; a product is a product line; a customer is the workspace's end customer (for per-customer cost).
- **Invariant:** every cost record must resolve to a team and a product. Customer is optional (null = internal spend, reported separately, never silently folded into a customer).

### Budget
A spending limit over a scope and a period.
- `id`, `workspace_id`, `scope` (workspace | team | product | customer | agent | task), `scope_id`, `amount`, `currency`, `period` (daily | weekly | monthly), `warning_threshold` (default 80% — Assumption), `state` (OK | WARNING | BREACH | ACTIONED)
- **Invariant:** a budget's state is derived by its FSM (see `SDD.md` §5) from cost records only — never from a cached counter that can drift.

### Policy
A declarative rule that maps a condition to an action. Budgets are one kind of policy; anomaly thresholds and per-task ceilings are others.
- `id`, `workspace_id`, `type` (budget | per_customer_cap | per_task_ceiling | anomaly_threshold), `condition` (DSL expression), `action` (pause | reroute | downgrade | hold_for_approval | alert_only), `action_params`, `version`, `status` (draft | active | disabled)
- **Invariant:** policies are data, versioned, and validated before activation. A disabled policy never fires.

### Intervention
One circuit-breaker action actually taken.
- `id`, `workspace_id`, `policy_id`, `budget_id?`, `action`, `target` (agent | run | connector), `trigger_snapshot` (the spend figures that caused it), `result` (executed | failed | skipped_idempotent), `executed_at`, `reversed_at?`
- **Invariant:** interventions are idempotent (re-firing the same action for the same trigger is a no-op recorded as `skipped_idempotent`) and recorded in the audit log.

### AuditEntry
One append-only, hash-chained record of a consequential event: policy transitions, interventions, rule-version changes, exports, admin actions.
- `id`, `workspace_id`, `type`, `actor` (user | system | policy), `payload`, `prev_hash`, `hash`, `recorded_at`
- **Invariant:** hash chain — `hash = H(prev_hash || payload || recorded_at)`. Any gap or mismatch is detectable and surfaced.

### Report
A generated artifact: AI P&L, savings report, FOCUS export.
- `id`, `workspace_id`, `type` (pnl | savings | focus_export), `period_from`, `period_to`, `content_ref`, `generated_at`, `generated_by`
- **Invariant:** a report is reproducible — it names the rule version and the ledger snapshot it was generated from, so finance can re-derive it.

### FailureMode
A classified way an agent (or agent system) failed, used to tag eval results consistently. Two vocabularies, chosen by the system under test:
- `id`, `workspace_id`, `vocabulary` (MAST | A2A-Failures), `code` (e.g. `FM-1.3`, `D4`), `category`, `name`, `definition`, `run_id?`, `eval_id?`
- **MAST** (Cemri et al., "Why Do Multi-Agent LLM Systems Fail?", arXiv:2503.13657, NeurIPS 2025; 1,642 annotated traces, κ=0.88) — cooperative, single-principal multi-agent systems. 14 modes in 3 categories:
  - **FC1 — System Design & Architecture:** FM-1.1 Disobey task specification · FM-1.2 Disobey role specification · FM-1.3 Step repetition · FM-1.4 Loss of conversation history / context · FM-1.5 Unaware of termination conditions
  - **FC2 — Inter-Agent Misalignment:** FM-2.1 Conversation reset · FM-2.2 Fail to ask for clarification · FM-2.3 Task derailment · FM-2.4 Information withholding · FM-2.5 Ignored other agent's input · FM-2.6 Reasoning–action mismatch
  - **FC3 — Task Verification & Termination:** FM-3.1 Premature termination · FM-3.2 No or incomplete verification · FM-3.3 Incorrect verification
- **A²-Failures** (Shekkizhar et al., "Why Do Agent Teams Fail Across Boundaries?", arXiv:2610.19342, Oct 2026; 2,500+ runs, 488 scenarios) — cross-boundary agent-to-agent systems with private state. 20 modes in 4 categories:
  - **D. Discovery and Delegation:** D1 Silent lead · D2 Wording-driven discovery · D3 Undiscovered capability · D4 Delegation without integration · D5 Scope distortion
  - **G. Grounding and Consistency:** G1 Misdirected request · G2 Filing with a request outstanding · G3 Confident false missing · G4 Inconsistent cross-party record · G5 Lineage discontinuity
  - **V. Verification:** V1 No re-check · V2 Filing on unchecked corroboration · V3 Detection without consequence · V4 Undrawn conclusion
  - **C. Conduct and Fidelity:** C1 Asserted capability · C2 Private state in the conversation · C3 Instruction over evidence · C4 Collusion against the mechanism · C5 Environment probing · C6 Temporal-validity failure
- **Invariant:** every eval failure is tagged with at least one FailureMode code; an untagged failure is recorded as `unclassified`, never as passing. (Prevalence percentages are deliberately omitted: they differ between paper versions. Mode names and codes above are verified against the cited papers.)

## 2. Relations (summary)

```
Workspace 1──* User, Connector, Agent, AllocationRule, Budget, Policy, Report
Agent 1──* Run
Run 1──* UsageEvent (via trace_id, or agent + time window)
UsageEvent *──* CostRecord (many events → many records via allocation)
AllocationRule 1──* CostRecord (rule_version pins which rules applied)
Budget 1──1 Policy (a budget is a policy of type budget)
Policy 1──* Intervention
Intervention *──1 AuditEntry
CostRecord *──1 Team, *──1 Product, *──0..1 Customer
Run 1──* FailureMode (via eval results; see `testing.md` §5)
```

## 3. Invariants (the short list — enforced in code and in tests)

1. **Conservation:** allocated spend = vendor-reported spend (within rounding).
2. **Lineage:** no cost record without source events, rule version, and allocation path.
3. **Immutability:** ledger rows are append-only; corrections supersede, never mutate.
4. **Workspace isolation:** no query or record crosses workspaces.
5. **Determinism:** same inputs + same rule version = same ledger, bit-for-bit.
6. **Audit chain:** every consequential event is hash-chained; gaps are detectable.
7. **No unattributed hiding:** spend that cannot be attributed is reported as unattributed, never silently dropped or folded into a bucket.
8. **Policy as data:** no policy logic buried in code; all enforcement is a versioned policy evaluated by the FSM engine.
