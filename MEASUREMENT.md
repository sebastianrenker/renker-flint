# MEASUREMENT.md — Falsify the reduction, don't assert it

**[Phase 0 — Baseline](#phase-0--baseline-before-any-change) · [Phase 1 — Lever A](#phase-1--test-lever-a-in-isolation) · [Phase 2 — Lever B](#phase-2--test-lever-b-in-isolation) · [Phase 3 — Lever C](#phase-3--measure-lever-c-the-decisive-step) · [Phase 4 — Overall number](#phase-4--overall-number-for-the-target-category) · [Rollback](#rollback-rule)**

---

Every step here follows one simple ground rule: compare the *provider-billed* totals for the same task with and without the operations layer. If the billed cost for the same task rises, the layer is switched off for that workload. FLINT applies this rule to each single lever individually before they are combined.

## Phase 0 — Baseline (before any change)

1. The base engine's token-sink analysis (`learn`) on at least one production project (recommended: RENCORA/LOKARA, since it has the longest history) — reads locally, read-only, ranks token sinks by size.
2. The `subagent-tax` diagnosis — measures the real tool-schema share on your machine, additionally in isolation mode for the floor value without project-specific MCP servers.
3. Session statistics (`stats`) for the last N sessions as a reference point.
4. Document the result: share of category 1 (new) vs. category 2 (repeated) of the total volume, per project. Without this number, any reduction claim is unverifiable, because it would remain unclear what it refers to.

**Acceptance criterion phase 0:** baseline numbers exist, with timestamp and tool version, committed in this repo under `measurements/baseline-<project>-<date>.json` (raw data, not a claim).

## Phase 1 — Test lever A in isolation

1. An A/B run (`trial`) on a realistic, repeatable task — with and without the operations layer.
2. The trial report — comparison of provider-reported tokens, not just the local estimate.
3. For each artifact type (log, JSON, diff, search) that appears in the task, check the measured reduction value against the target corridors named in [`CONCEPT.md`](./CONCEPT.md).

**Acceptance criterion:** reduction is `provider-reported`, not just `inferred`, for at least 3 repeated runs per task type.

## Phase 2 — Test lever B in isolation

1. Compare the `subagent-tax` report before and after MCP trimming per project.
2. Verify that no tool function actually used by the project is lost (regression test: the same task must still be solvable — quality never at the expense of the saving, analogous to the base engine's auto-rollback, which reverts changes if they do not lower tokens/turn).

**Acceptance criterion:** schema-prefix size drops measurably, AND all past tool calls of the last 30 days (from the session statistics) are still representable with the trimmed set.

## Phase 3 — Measure lever C (the decisive step)

1. Enable the cache planner, run a session with at least 5 turns in which the same prefix recurs.
2. Check the provider response for `cache_read_input_tokens` / equivalent field (Anthropic usage object) — that is the only source that counts here, not the local estimator.
3. Compute the effective cost reduction for this block: `(full price - (cache-write share × full price + cache-read share × cache price)) / full price`.

**Acceptance criterion:** measured value is `provider-reported` and lies within the corridor named in [`CONCEPT.md`](./CONCEPT.md) section 3 (~85–95% on the prefix remaining after phase 2). If it deviates, the number in `CONCEPT.md` is corrected — not the measurement adjusted until it fits.

## Phase 4 — Overall number for the target category

1. From phases 1–3, compute the cumulative reduction for the target category "repeatedly read tokens" (not the whole session).
2. Multiply against the phase-0 baseline by the share of this category in the overall bill, to obtain the **impact on the overall bill** (this number is typically smaller than the reduction on the target category, because category 1 is not compressible — and that is deliberately honest, see `CONCEPT.md` section 1).
3. Report both numbers separately: "X% on the target category of repeatedly read tokens" AND "Y% on the overall bill of this project" — never only the larger number without the smaller one.

## Rollback rule

Any measure that in phases 1–3 does not lower tokens/cost per turn (measured `provider-reported`) is reverted — analogous to the base engine's auto-rollback, which automates exactly that. FLINT adopts this principle manually until an equivalent automation for the Renker presets exists (see [`ROADMAP.md`](./ROADMAP.md), phase 4).
