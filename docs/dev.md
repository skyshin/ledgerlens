# LedgerLens — Development Guide

**Status:** Draft, prepared 2026-11-29. For Sean's approval. **Assumption** marks anything not verified against a source.

## 1. Setup

```bash
git clone https://github.com/skyshin/ledgerlens.git
cd ledgerlens
cp .env.example .env        # fill in gateway keys; NEVER commit .env
docker compose up -d        # postgres + clickhouse (see infra/)
go run ./cmd/api            # API service on :8080
npm run dev --workspace=apps/web   # dashboard on :3000
```

**Prerequisites (Assumption):** Go 1.23+, Rust 1.8x (if the attribution core is Rust — see SDD.md §9), Node 20+, Docker. The exact versions are pinned in the repo when the stack decision is made.

**Secrets:** API keys and credentials live in `.env` locally and in the deploy environment only. No secret is ever committed, pasted into a chat, or stored in Google Docs. If a secret leaks, rotate it immediately and note the rotation in the decision log.

## 2. Workflow

### Branching

- `main` is always deployable. Feature work happens on `feature/<short-name>` branches.
- **Writes go through the GitHub web UI until CLI auth is set up** (the local `gh` CLI is not authenticated; see `FEASIBILITY.md`). That means: small, reviewable changes; no force-pushes; PRs are the unit of review.
- Every PR needs Sean's approval before merge. No exceptions while the team is one person plus agents.

### Definition of done

- [ ] Tests pass (see `testing.md`), including the attribution eval harness.
- [ ] No change to the ledger's determinism without a rule-version bump and a migration note.
- [ ] Docs updated if the change touches the ontology, the API, or a user-visible behaviour.
- [ ] No secret, credential, or customer data in the diff.
- [ ] Decision record added if the change is architectural (see §5).

### How Claude Code should work in this repo

See `CLAUDE.md` — the instructions file Claude Code sessions read first. In short:

1. Read `PRD.md`, `ontology.md`, `SDD.md` before touching code.
2. Work from a written spec (a GitHub issue or a short spec file in `docs/specs/`), not from a chat message.
3. Small diffs, tests first for the attribution engine, and never mutate ledger rows.
4. When a session hits an ambiguity, it stops and asks Sean (via the operator) rather than guessing — guessing in the ledger is a trust bug.

### Harness pattern (multi-agent sessions)

For long-running work with several agents (the post–Dec 15 build pattern):

- **Progress file:** one `docs/progress.md` (or a per-feature progress file) is the single source of truth for what is done, what is next, and what is blocked. Agents update it at the end of every session; no session starts without reading it.
- **JSON feature list:** features are listed in a JSON file with a pass/fail status each; edits are **passes-only** — an agent may only mark a feature passed when its tests pass, never by editing the list to make a failure disappear.
- **One feature per session:** a session works on exactly one feature, end to end, and runs the end-to-end check before starting new work.
- **Single-writer rule:** one agent writes a given file at a time. Parallel agents read freely; a reviewer works in a clean context and never edits the file under review.
- **Invariants restated in every delegation:** the never-do list from `CLAUDE.md` is restated in every fresh session brief — subagents do not inherit rules, so nothing is assumed to carry over.

### Handoff template (agent-to-agent)

Every handoff between agents (or between a session and the next) uses this fixed template — no free-form handoffs:

1. **What was done:** files changed, tests run, result.
2. **What is next:** the next concrete step, with the file or command.
3. **What is blocked:** what is waiting on whom, and what would unblock it.
4. **Open questions:** anything ambiguous, with the options considered.
5. **Invariants restated:** the never-do list (never mutate a ledger row, never put generative AI in the ledger, never guess at ledger ambiguity, never bypass workspace isolation).

### How Gemini fits

- **Research:** market, competitor, and vendor-API research; deep research reports live in Google Drive and are linked from the relevant decision record.
- **Scoring/review:** Gemini reviews specs and PRDs for completeness (the same scoring instinct as the repo's idea pipeline), and reviews code for the attribution engine's edge cases.
- **Not for:** writing the ledger core, or any computation whose correctness is the product. Gemini's output is always a draft a human (or Claude Code, under test) verifies.

## 3. Testing

Full strategy in `testing.md`. The short version:

- Unit tests for every allocation rule and FSM transition.
- Golden fixtures: fixed input events → fixed expected ledger (byte-identical).
- Property tests: conservation (allocated = reported), determinism (same input → same output), lineage (every record traceable).
- Eval harness (`evals/`): synthetic workloads + simulated agent traffic, run on every PR touching attribution or policy.
- Workspace isolation tests: a query for workspace A must never return workspace B's rows.

## 4. CI

**Assumption — to be set up when the repo is created:** GitHub Actions, running on every PR:

1. `lint` (Go vet / clippy / eslint).
2. `test` — unit + property tests.
3. `eval` — the attribution eval harness (gated: a regression fails the PR).
4. `migrate-check` — migrations apply cleanly to a fresh database.
5. `secrets-scan` — no credentials in the diff.

Releases are tagged `vX.Y.Z`; the ledger's rule version is bumped independently of the app version and recorded in the release notes.

## 5. Decision records

Architectural and product decisions live in `docs/decisions/` as short ADRs (Architecture Decision Records), one file per decision:

```
docs/decisions/0001-stack-go-rust-postgres-clickhouse.md
docs/decisions/0002-three-mvp-gateways.md
...
```

Format: context → decision → consequences → alternatives considered. Each ADR also links to the Google Drive doc (research, meeting notes) it came from. A decision is not final until Sean approves it — an ADR in `draft` status is a proposal.

## 6. Living docs (Google services)

- **Google Docs:** PRD and SDD are edited collaboratively here; the repo copy is the source of truth and is synced after approval.
- **Google Sheets:** the attribution test matrix and the pilot tracking sheet (teams, savings, feedback).
- **Google Drive:** decision records' source material, research reports, pilot savings reports, SOC 2 evidence folder.
- **Gmail/Calendar:** pilot scheduling and outreach (manual — nothing automated sends mail without Sean's approval).

See `FEASIBILITY.md` for the full workflow and its limits.
