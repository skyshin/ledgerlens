# LedgerLens — Test Strategy

**Status:** Draft, prepared 2026-11-29. For Sean's approval. **Assumption** marks anything not verified against a source.

**Core idea:** the ledger is the trust core, so it is tested like financial software — deterministically, with golden fixtures and property tests — not like a CRUD app. The eval harness is a gate: a regression in attribution or policy fails the PR.

## 1. Test pyramid

| Layer | What | Where | Gate |
|---|---|---|---|
| Unit | Allocation rules, FSM transitions, FOCUS normalisation, currency/rounding | `services/*`, `packages/*` | Every PR |
| Property | Conservation, determinism, lineage, idempotency (see §3) | `evals/` + unit suites | Every PR |
| Integration | Connector → ingestion → attribution → policy → dashboard, end to end on fixtures | `services/*` integration tests | Every PR |
| Eval harness | Synthetic workloads + simulated agent traffic through the whole pipeline | `evals/run.sh` | Every PR touching attribution/policy; nightly |
| Manual / pilot | Real pilot-team data, savings reports, CFO acceptance | Pilot program | Per milestone |

## 2. Golden fixtures

Fixed input events → fixed expected ledger, byte-identical. Fixtures live in `evals/fixtures/` and cover:

- Single vendor, single agent, simple allocation (one team, one product).
- Multi-vendor split of one run (gateway tokens + coding-assistant seat + SaaS-agent call).
- A runaway chain: retry storm across three agents, hitting a budget breach and a pause intervention.
- A customer with a per-customer cap, breached mid-run.
- Unattributed spend: events with no matching rule, and events with a missing trace.
- A rule-version change mid-period: the same events attributed under v1 and v2, both ledgers correct under their own version.
- Currency edge cases: JPY (no minor unit), rounding at the half-cent, multi-currency workspace.

**Rule:** a golden fixture is never edited to make a failing test pass. If the expected output changes, the change is a deliberate, reviewed decision recorded in the fixture's changelog, with the reason.

## 3. Property tests (invariants — must hold on every run)

These mirror the ontology's invariants (`ontology.md` §3):

1. **Conservation:** for any set of usage events, the sum of derived cost records equals the vendor-reported total (within the defined per-currency rounding).
2. **Determinism:** same inputs + same rule version → byte-identical ledger, across runs and machines.
3. **Lineage:** every cost record resolves to its source event IDs, rule version, and allocation path.
4. **Immutability:** no operation mutates a cost record or audit entry; corrections appear as superseding records.
5. **Workspace isolation:** a query scoped to workspace A returns zero rows from workspace B (tested with adversarial fixtures that share IDs across workspaces).
6. **Idempotency:** firing the same intervention twice for the same trigger produces one executed action and one `skipped_idempotent` record.
7. **FSM legality:** no policy ever enters a state that is not reachable by a defined transition; every transition writes an audit entry.
8. **Hash chain:** the audit log verifies end-to-end; flipping any byte in any entry breaks verification.

## 4. Eval harness (`evals/`)

The harness runs the whole pipeline (ingestion → attribution → policy) against synthetic workloads and checks the invariants above, plus product-level assertions:

- **Synthetic workloads:** generated usage traces for a fictional company — 5 teams, 3 products, 40 agents, 3 vendors, 30 days — with known ground-truth spend per dimension. The harness asserts the ledger reproduces ground truth exactly.
- **Simulated agent traffic (the simulated-user testing angle):** this is where Sean's agent-eval experience applies. Instead of (only) static fixtures, the harness drives the pipeline with *simulated agent workloads* — scripted runaway chains, retry storms, sub-agent spawning, cost spikes — and asserts the policy engine fires the right breaker at the right time and the ledger stays correct under load. This is the same instinct as simulated-user testing for agents, applied to the spend-control plane: the system under test is LedgerLens, and the "users" are synthetic agents misbehaving in realistic ways.
- **Regression corpus:** every real incident (a pilot team's runaway chain, a vendor API surprise, a rounding bug) becomes a fixture, so it can never regress silently.

The harness runs on every PR touching attribution or policy, and nightly on `main`. **A regression fails the PR.**

## 5. What is NOT tested here

- **LLM quality.** There is no generative AI in the ledger, so there is no "did the model do a good job" test. If an LLM is ever approved for *explaining* anomalies (PRD.md §7), its explanations are tested for grounding (every claim cites a ledger figure) — but that is a separate, future test plan.
- **Vendor API behaviour.** Vendor APIs are mocked in tests (recorded responses as fixtures). Live vendor behaviour is verified in staging against sandbox accounts, not in CI.

## 6. Test data rules

- All fixtures use obviously fake values (`sk-test-...`, `acme-test`, `customer-test-001`). No real credentials, no real customer data, no real prompt text — ever.
- Pilot data is never used in tests without the pilot team's explicit consent, and is anonymised before it enters the regression corpus.
