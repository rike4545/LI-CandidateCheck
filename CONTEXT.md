# CONTEXT

Short working state for the next session (person or AI). Read this first, then `README.md`.
Keep it under ~40 lines. Update it at the end of every working session. This repo is public: keep this file technical — no credentials, business plans or private notes.

## Current focus
- Source-by-source reviews of claims on 2026 Long Island state legislative candidates' own campaign sites (all 31 races).

## Decisions locked
- Reviews test whether claims are verifiable and accurate as stated; no candidate ratings, endorsements or policy judgments (see `METHODOLOGY.md`).
- Races and candidates link to NY-Legislature-Expenditures.

## Verify (run before calling anything done)
```bash
python3 build.py
```
Expected: `docs/index.html` (the live site, data embedded) rebuilds without errors from `site/template.html`. Open it locally to spot-check.

## Open questions / deferred
- No open PRs or issues.

## Pick up here
No pending work.

_Last updated: 2026-12-06_
