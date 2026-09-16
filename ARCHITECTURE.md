# ARCHITECTURE.md — Embedding across all Renker Industries projects

**[1. One proxy, many presets](#1-one-proxy-many-presets) · [2. Why project-specific](#2-why-project-specific-not-global) · [3. Interplay](#3-interplay-with-existing-renker-industries-constructs) · [4. Operating model](#4-operating-model)**

---

## 1. One proxy, many presets

The base engine's proxy runs as one local process per machine (loopback; the provider login passes through unchanged). It makes no sense to reinstall it per project — but every project has a different tool and log profile. FLINT therefore separates **one shared proxy** from **project-specific presets**:

```
                ┌─────────────────────────────────────────┐
                │      Base-engine proxy (one instance)    │
                │      Engine: detect() + compress()       │
                │      Cache planner · Trajectory rewriter │
                └────────────────────┬────────────────────┘
                                     │
        ┌──────────────┬─────────────┼─────────────┬──────────────┐
        ▼              ▼             ▼             ▼              ▼
  RENCORA/LOKARA   RenkerNet    StyleSync AI   Resale automat.  JARVIS/CUSTOS
  Log/JSON/Diff    UI/build log Image-heavy    JSON/API polling Voice/System
  MCP: fs + git    MCP: fs+build MCP: fs        MCP: fs + http   MCP: fs+system
```

Each preset in [`config/`](./config/) describes:

- **which MCP servers** are active for this project (lever B),
- **which skill intensity** makes sense (`lite` for continuous operation, `ultra` only for a very terse debugging phase),
- **whether pixel mode** applies (rather not for StyleSync AI, which already works image-heavily and where additional image turns can eat the benefits).

## 2. Why project-specific, not global

The biggest mistake in a global "save everything" configuration is, per the base engine's own warnings: rule injection + retries + wrong cache accounting can drive consumption in the wrong direction (a real example there: 4.3M vs. 1M tokens, double the wall-clock time). This happens most easily when a setup loads tools/rules that are not relevant to the given project at all.

Therefore: **per-project MCP-server tailoring** is the most important architectural decision in FLINT, not optional. The `subagent-tax` diagnosis is run per project context (not once globally), because different projects have different MCP servers active.

## 3. Interplay with existing Renker Industries constructs

- **CUSTOS / guardian concept** (proof-based plugin concept): FLINT can potentially supply CUSTOS with the measurement raw data (token deltas, cache hit rates) as one of the "proof" sources, if that concept foresees external evidence sources. No dependency obligation in the other direction.
- **LOKARA / RENCORA AI**: the local-first stance (no cloud requirement) fits the base engine's architecture — the proxy runs locally, originals stay in local SQLite, no external server in the path. This is compatible with LOKARA's GDPR/local stance, provided the provider choice (Anthropic/OpenAI/...) is already part of the existing architecture anyway — FLINT does not change that, it only sits in front of it.
- **RenkerNet**: build/deploy logs are a prime example for lever A (85–95% target value for logs) — likely the project with the largest single lever-A yield.

## 4. Operating model

- One proxy process, selected project-specifically via `FLINT_PROFILE=<project>` or working-directory detection.
- Presets live versioned in this repo ([`config/`](./config/)), not directly in the base engine's local runtime config — the latter is generated from the versioned preset at setup, so that changes stay traceable (git history instead of silent local drift).
- No Renker Industries project code is changed to apply FLINT — a pure environment/proxy layer, analogous to the base engine's own principle of never permanently editing config files (temporary `wrap` instead of permanent wrapping).
