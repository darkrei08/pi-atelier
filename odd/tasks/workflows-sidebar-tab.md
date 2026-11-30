# Workflows sidebar tab

Verified and documented locally on branch `feat/unified-ui-port`. No TUI source change was required: the tab is already wired in this checkout.

## Specs

S1. "`questabfeature con wayfider avia una sesisone specifica leader master ochetartore con nuova tabs`"
S2. "`o finisteea herdr dche apre una sessione pi direttamente nel rpeo fork dimpi atelier`"
S3. "`e che poi sviluppi test audit e pr veros il dev maintener`"

## Tasks

T1 | S1 | verify + document | done | `src/sidebar-panels.ts:42-53` and `extensions/index.ts:718-758`
T2 | S2 | verify + document | done | `CONTRIBUTING.md:29-32`; no real Herdr session started
T3 | S3 | draft only | done | local draft under `docs/pr-drafts/`, no push or PR

## Log

L1. User request verbatim: `implementa una tabs a destra per pibatelier con test locali`.
L2. `wayfinder` is defined in `.agents/skills/wayfinder/SKILL.md`; `leader master orchestrator` and `finish herdr` are not defined in this repo.
L3. Repository policy forbids unit/e2e tests for TUI changes; no source TUI change was needed, so no new TUI test was added. Existing non-TUI coverage is in `tests/workflow-runs.test.ts` and `tests/extension-session.test.ts`.
