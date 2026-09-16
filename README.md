<div align="center">

# RENKER FLINT

**An operations layer over the token-reduction base engine that provably lowers the token cost of read-heavy agent sessions — and backs every number with evidence instead of asserting it.**

![Status](https://img.shields.io/badge/status-concept%20phase-orange)
![Layer](https://img.shields.io/badge/type-config%20%C2%B7%20measure%20%C2%B7%20operate-blue)
![Evidence](https://img.shields.io/badge/evidence-labeled-informational)
![License](https://img.shields.io/badge/license-MIT-green)
![No vendored code](https://img.shields.io/badge/vendored--code-0%20lines-lightgrey)

**[Why](#-why-this-repo-exists) · [What FLINT measures](#-what-flint-measures) · [The four levers](#-the-four-levers) · [The numbers](#-the-numbers) · [When to use it](#-when-to-use-it--when-not) · [Status](#-status)**

</div>

---

> Renker Industries internal reference. Not a standalone tool, not a fork, no vendoring of third-party code. FLINT is the configuration, measurement, and operations layer that applies an external token-reduction base engine (skill + engine + proxy) so that the saving for *defined, read-heavy workloads* — not every session — is reliably large, and **proves** it rather than claiming it.

## 🌍 Why this repo exists

The underlying base engine is itself explicitly cautious with percentages: the skill layer saves 0% input, actually costs input, and the measured proxy numbers range from -27% (worst case in the reference benchmark) to -55% (best single case), averaging -33.2% in the mix. The one big marketing number everyone expects is deliberately absent there.

**FLINT holds to the same discipline.** Instead of a blanket percentage across "the session," this concept defines precisely *for which category of tokens* and *under what conditions* a large, reliable reduction is realistic and demonstrable — namely for the **repeatedly read, non-novel** parts of a session (tool schemas, logs, JSON, diffs, search results, old history) — and provides the measurement protocol you use to verify it yourself on your own RENCORA/LOKARA/RenkerNet sessions before you rely on it.

## 🎯 What FLINT measures

A coding session consists of two fundamentally different token categories:

| Category | Examples | Savings potential |
|---|---|---|
| **1 — New / one-off** | your prompt, newly written code, the first answer to a new question | structurally almost none, without quality loss |
| **2 — Repeatedly read** | tool schemas every turn, logs & test output, JSON payloads, diffs, search results, old history | large — and in read/tool-heavy sessions often the larger part of the bill |

FLINT targets **category 2 only** and makes that boundary explicit everywhere. The KPI is *"effective billed tokens per repeatedly-read artifact type"* — measured separately, not as one aggregate number. Details: [`CONCEPT.md`](./CONCEPT.md).

## 🧱 The four levers

FLINT combines four **independent** mechanisms of the base engine that act at **different levels** and therefore multiply rather than merely add:

| Lever | What it does | Acts on |
|---|---|---|
| **A — Engine compression** | type-specific, recoverable compression of logs/JSON/diffs/search | payload volume |
| **B — Subagent-tax trimming** | cut the tool-schema prefix smaller per project | the largest single block of many MCP setups |
| **C — Prompt-cache planning** | bill the stable prefix from turn 2 as a cheap cache read | the *price* of the tokens, not their count |
| **D — Trajectory rewriting** | condense old, low-value history | the context of long sessions |

Why this multiplies and where it does **not** apply: [`CONCEPT.md`](./CONCEPT.md), sections 3–4.

## 📊 The numbers

No number in this repo is `verified` yet. Each carries an evidence basis:

| Basis | Meaning |
|---|---|
| `inferred` | local estimate (offline tokenizer or publicly known price factors) |
| `benchmark_counterfactual` | pinned, reproducible benchmark result of the base engine (adopted, not self-produced) |
| `provider-reported` | actual usage figures from the Anthropic/OpenAI/Google bill |
| `verified` | only after reproduction on a real Renker Industries session with committed raw data |

The first `provider-reported` measurement is produced in phase 0 of the [`ROADMAP.md`](./ROADMAP.md). Until then, every statement is deliberately marked as an estimate.

## 🗂 Structure of this repo

| File | Content |
|---|---|
| [`CONCEPT.md`](./CONCEPT.md) | The concept: target category, the four levers, why they multiply, limits, evidence discipline |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | How FLINT is layered over all Renker Industries projects (RENCORA/LOKARA, RenkerNet, StyleSync AI, resale automation, JARVIS, CUSTOS) |
| [`MEASUREMENT.md`](./MEASUREMENT.md) | The measurement and acceptance protocol — how you falsify the claim on your own machine instead of believing it |
| [`ROADMAP.md`](./ROADMAP.md) | Phase plan from baseline measurement to the running regression guard |
| [`config/renker-flint.preset.json`](./config/renker-flint.preset.json) | Example configuration as a starting point for per-project presets |
| [`measurements/`](./measurements/) | Raw data of all measurement runs — the only basis on which a number is promoted to `verified` |

## 🧭 When to use it · when not

| ✅ Use it | ⛔ Don't use it |
|---|---|
| Long, read/tool-heavy sessions (many tool calls, several MCP servers) | Short, one-off Q&A without repeated context |
| Log/JSON/diff-heavy debugging phases | Pure code generation without log/search/diff share |
| Token-billed providers | Per-request-billed tools (e.g. Copilot premium requests) |
| From turn 2 onward within the cache TTL | Cold-start turns (the cache lever does not apply yet) |

## 🚦 Status

**Concept phase.** Phase 0 (baseline measurement) is the first step, see [`ROADMAP.md`](./ROADMAP.md). As long as no `provider-reported` raw data lives in [`measurements/`](./measurements/), FLINT is a reasoned plan — not a proven saving.

## 📜 License

This repo (concept, docs, example configs) is under MIT, see [`LICENSE`](./LICENSE). It contains **no** third-party code — the underlying base engine (proxy/engine) is licensed separately and is only *applied* here as an external environment layer, not embedded. Before production use, check the respective original license of the base engine you apply — this is not legal advice.
