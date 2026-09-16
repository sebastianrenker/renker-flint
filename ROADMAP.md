# ROADMAP.md

## Phase 0 — Baseline (no risk, no change to the setup)
- [ ] Run the token-sink analysis (`learn`) on the RENCORA/LOKARA project directory
- [ ] Run the `subagent-tax` diagnosis (isolated + real)
- [ ] Export session statistics (`stats`) for existing sessions
- [ ] Commit results in `measurements/baseline-*.json`

## Phase 1 — Installation, minimally invasive
- [ ] Install the base engine's skill layer — effect: small, but without proxy risk, a good first test point
- [ ] Install the base engine's CLI, test the proxy once via a temporary `wrap` (not permanent)
- [ ] Run phase 1 from `MEASUREMENT.md` for lever A

## Phase 2 — Project presets
- [ ] Derive a preset in `config/` for each active project (RENCORA/LOKARA, RenkerNet, StyleSync AI, resale automation, JARVIS)
- [ ] Implement per-project MCP-server tailoring (lever B)
- [ ] Run phase 2 from `MEASUREMENT.md`, regression test per project

## Phase 3 — Caching + long sessions
- [ ] Enable the cache planner, verify on Anthropic sessions (`provider-reported`)
- [ ] Enable the trajectory rewriter for RENCORA/LOKARA long sessions (start the threshold conservatively)
- [ ] Run phase 3 from `MEASUREMENT.md`

## Phase 4 — Continuous operation + regression guard
- [ ] Permanent wrapping only after phases 1–3 pass, not before
- [ ] Establish a recurring auto-rollback run (e.g. weekly)
- [ ] Simple comparison check: last N sessions vs. the phase-0 baseline; a downward deviation triggers a review (not automatic shutdown — understand first, then decide)
- [ ] Update `CONCEPT.md` section 5 with the numbers that have then become `verified`

## Non-goals (deliberately excluded)
- No fork of the base engine, no own proxy code — FLINT stays a configuration/measurement layer.
- No automatic skill-ultra activation without a project-specific check — skill intensity is a per-project UX decision, not a global switch.
- No reduction claim on the overall bill as long as phase 4 of `MEASUREMENT.md` has not shown how large category 2 actually is for the respective project.
