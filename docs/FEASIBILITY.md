# LedgerLens — Feasibility: can the full software-engineering process run on Claude Code + Gemini + Google services?

**Status:** Assessment, prepared 2026-11-29. For Sean's decision. This is a verdict on the *workflow*, not on the product (the product's keep-or-park decision is Dec 15, 2026).

## Verdict

**Yes — feasible, with one structural constraint and one sequencing rule.**

- **Feasible:** the full loop — specs → implementation → tests → review → docs → decisions — can run with Claude Code doing implementation from specs, Gemini doing research/scoring/review, Google services holding the living docs and decision records, and Muse (Assis) coordinating and implementing directly where the tools allow.
- **Structural constraint:** there is no Claude Code CLI running on Muse's VM. Claude access here is browser-only via claude.ai (Sean's Pro account, workspace "Sean's workspace"). **Decided 2026-11-29: Assis drives implementation** via the browser plus its own coding; Claude runs via the claude.ai browser project (LedgerLens Dev) as design/review partner, and Muse writes code and docs directly and coordinates. No CLI runs on Sean's machine.
- **Sequencing rule:** do not start the full build before the Dec 15 keep-or-park decision. These docs are preparation so the build can start fast if the decision is "keep". Building the whole product before validation would be the expensive mistake the gate exists to prevent.

## How each tool is used

### Claude Code — implementation from specs

- **Role:** the implementer. Given a written spec (from `docs/specs/` or a GitHub issue) and the docs in this folder as context, Claude Code writes the code, the tests, and the migration.
- **Where it runs:** in the claude.ai browser project (LedgerLens Dev) for design/review work, with Muse carrying outputs into the implementation. It does **not** run on Muse's VM, and no CLI runs on Sean's machine (decided 2026-11-29 — Assis drives implementation).
- **What makes it work:** this doc set. `CLAUDE.md` is the instructions file every session reads first; `ontology.md` fixes the vocabulary; `PRD.md` fixes the scope; `SDD.md` fixes the architecture; `testing.md` fixes how correctness is proven. Spec-driven development is the mechanism — a session without a spec does not start coding.
- **What it does not do:** decide product scope, invent vocabulary, or mutate ledger semantics. Those are Sean's decisions, recorded as ADRs.

### Gemini — research, scoring, and review

- **Role:** the researcher and the second pair of eyes.
- **Research:** market, competitor, and vendor-API research; deep research reports (e.g. the "US AI Market Landscape 2026" report that produced LedgerLens). Reports live in Google Drive and are linked from the relevant decision record.
- **Scoring:** the repo's idea pipeline already uses Gemini to score ideas 1–10; the same instinct applies to reviewing specs and PRDs for completeness before they go to implementation.
- **Review:** Gemini reviews code and specs for edge cases — especially in the attribution engine, where a second reader that is not the author catches the rounding, timezone, and multi-currency mistakes.
- **What it does not do:** write the ledger core, or any computation whose correctness is the product. Gemini's output is always a draft that a human (or Claude Code, under test) verifies.

### Google services — living docs, test matrices, decision records

All connected (Gmail, Drive, Calendar, Docs, Sheets, Slides, Tasks, Forms) under cruishin@gmail.com.

| Service | Use in this workflow |
|---|---|
| **Google Docs** | PRD and SDD are edited collaboratively here; the repo copy is the source of truth and is synced after approval |
| **Google Sheets** | Attribution test matrix (fixtures × invariants) and pilot tracking (teams, savings, feedback) |
| **Google Drive** | Decision records' source material, Gemini research reports, pilot savings reports, SOC 2 evidence folder |
| **Google Forms** | The waitlist (already live) and pilot feedback forms |
| **Gmail / Calendar** | Pilot scheduling and outreach — manual; nothing automated sends mail without Sean's approval |

### Muse (Assis) — coordinator and direct implementer

- Writes and maintains this doc set; keeps the repo's docs and the Google docs in sync after approval.
- Implements directly where the tools allow (landing page and stat fix were done this way) and carries Claude project research into the work.
- Runs the daily checks (GitHub repos, Claude projects, fresh-info scan) and the weekly strategy review, so the plan updates as the market moves.
- Enforces the gates: nothing committed, posted, sent, or bought without Sean's explicit approval.

## Honest limits

1. **No Claude Code CLI on Muse's VM — or on Sean's machine.** Claude access here is browser-only (claude.ai). Decided 2026-11-29: Assis drives implementation directly; Claude participates via the LedgerLens Dev browser project. The tight local CLI loop is not in use.
2. **Repo writes go through the GitHub web UI.** The local `gh` CLI is not authenticated, and the VM's git CLI is not logged in. That means small, reviewable changes via the browser, no force-pushes, and no local `git push` from here. CI runs on GitHub Actions; Muse cannot trigger or debug it from the terminal.
3. **No persistent dev server on this VM.** Muse can build and test locally, but cannot host a live backend or dashboard for Sean to click through. Staging needs a real host (a Sean decision — see SDD.md §9).
4. **Browser-only Claude means read-and-carry, not execute.** When Muse reads a Claude project, it carries the text back into the work; it cannot run the project's code or tests.
5. **Gemini and Claude are separate accounts and contexts.** Neither sees the other's work unless Muse (or Sean) carries it across. That is a feature (independent review) and a cost (Muse is the bridge).
6. **The human gates are real and load-bearing.** The Dec 15 keep-or-park decision, the stack decision, the 3-gateway MVP choice, and every commit approval are Sean's. The agents do not route around them — the workflow is designed so the expensive mistakes (building before validation, guessing in the ledger) require a human to sign off.

## What Sean's involvement looks like (recommended)

- **Architect / approver:** approve the PRD, the stack decision, the ontology, and each ADR. Review the policy FSM and the attribution invariants — these are the product's trust core and the area where his formal-methods background is the moat.
- **Implementation driver:** none needed from Sean — decided 2026-11-29 that Assis drives implementation (browser + own coding). Sean does not run the CLI; he reviews specs, diffs, and decisions.
- **Pilot owner:** the 3–5 pilot teams come from his network; only he can open those doors.
- **Not required:** day-to-day coding, doc maintenance, test writing, research, or coordination — that is the agents' job.

## Bottom line

The workflow is feasible today, with the docs in this folder as the mechanism that makes it work. The binding constraints are not the tools — they are the human decisions that gate everything: the Dec 15 keep-or-park call, and Sean's approvals on scope, architecture, and each commit. Where Claude Code runs is decided: browser projects carried by Muse, with Assis driving implementation.
