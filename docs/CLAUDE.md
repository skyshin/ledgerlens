# CLAUDE.md — Instructions for Claude Code sessions working on LedgerLens

> Read this file first, in every session, before doing anything else. Then read `PRD.md`, `ontology.md`, and `SDD.md`. If any of those files conflict with this one, the ontology wins on vocabulary, the PRD wins on product scope, and this file wins on process.
>
> Restate the invariant list in the brief of every fresh session — never mutate a ledger row, never put generative AI in the ledger, never guess at ledger ambiguity, never bypass workspace isolation. Do not assume the invariants carry over from a previous session; a fresh session or subagent starts with no rules unless they are restated.

## What this project is

LedgerLens is the spend control plane for agentic AI — a web dashboard SaaS. It ingests AI-agent usage from multiple vendors, attributes cost deterministically to team/product/customer/task, and enforces budgets with FSM-driven circuit breakers. **The ledger is the trust core.** Its correctness is the product.

**Live site:** https://skyshin.github.io/ledgerlens/ (repo: github.com/skyshin/ledgerlens)
**Validation gate:** Dec 15, 2026 keep-or-park (100+ waitlist signups AND 3+ pilots to keep). Do not start a full build before that decision unless Sean explicitly says so.

## What to read first (in order)

1. `CLAUDE.md` (this file)
2. `PRD.md` — what the product is and is not
3. `ontology.md` — the vocabulary; use its entity names exactly
4. `SDD.md` — architecture, data model, APIs, policy FSM
5. `testing.md` — how the attribution engine is proven correct
6. `design.md` — dashboard screens and states (for UI work)
7. `dev.md` — setup, workflow, CI, decision records

## Conventions

- **Language:** Go for services; Rust for the attribution core (if the stack decision in `SDD.md` §9 confirms it); TypeScript + React for the dashboard.
- **Naming:** use the ontology's entity names exactly (`CostRecord`, `UsageEvent`, `AllocationRule`, `Budget`, `Policy`, `Intervention`, `AuditEntry`). Do not invent synonyms (no "charge", "line item", "spend entry" for a CostRecord).
- **Money:** amounts are integers in the smallest currency unit (cents); currency is always explicit; rounding rules are defined per currency in `packages/focus` and nowhere else.
- **Time:** UTC everywhere in storage; display in the workspace's timezone.
- **Errors:** never silently drop data. Malformed usage events go to the dead-letter queue with the raw payload. Unattributed spend is surfaced, never hidden.

## Commands

```bash
docker compose up -d                 # postgres + clickhouse
go run ./cmd/api                     # API service
npm run dev --workspace=apps/web     # dashboard
go test ./...                        # Go tests
cargo test -p attribution            # attribution core tests (if Rust)
npm test --workspace=apps/web        # dashboard tests
./evals/run.sh                       # attribution eval harness (gated)
```

## What never to do

- **Never mutate a ledger row.** Cost records and audit entries are append-only. A correction is a new record that supersedes. If you think you need to update a cost record, stop and ask.
- **Never put generative AI in the ledger.** Cost computation is pure functions over inputs. No LLM calls in the attribution path, the policy engine, or any code that produces a number a customer will see.
- **Never auto-create an allocation rule.** Rules are created and approved by a human; the system may *suggest* one.
- **Never commit a secret.** No API keys, credentials, or tokens in code, tests, fixtures, or commit messages. Fixtures use obviously fake values (`sk-test-...`).
- **Never ingest prompt text or model outputs.** Usage events carry identifiers and quantities only.
- **Never bypass workspace isolation.** Every query carries `workspace_id`. If a query you write doesn't, it is wrong.
- **Never guess at an ambiguity in the ledger, the ontology, or a policy.** Stop and ask Sean (via the operator). Guessing in the ledger is a trust bug.
- **Never commit or push without Sean's approval.** Drafts and PRs only.
- **Never change the ontology's vocabulary in code.** If a name is wrong, fix `ontology.md` first, then the code.

## How to work

1. Work from a written spec — a GitHub issue or a short file in `docs/specs/`. If there is no spec, write one (one page max) and get it approved before coding.
2. Small diffs. One concern per PR. If a PR touches the attribution engine, the eval harness must pass.
3. Tests first for the attribution engine and the policy FSM: write the failing test (golden fixture or property), then the code.
4. Update the docs in the same PR if you changed the ontology, the API, or a user-visible behaviour.
5. If a session ends mid-task, leave a short note in the PR or issue: what is done, what is next, what is blocked.
