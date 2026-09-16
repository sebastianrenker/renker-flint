# CONCEPT.md — How a large, honest reduction is achievable

**[1. The problem with blanket savings numbers](#1-the-problem-with-blanket-savings-numbers) · [2. Target definition](#2-target-definition-the-only-number-that-counts) · [3. The four levers](#3-the-four-levers--and-why-they-multiply) · [4. Why the combination holds](#4-why-the-combination-holds--and-where-not) · [5. Evidence discipline](#5-evidence-discipline)**

---

## 1. The problem with blanket savings numbers

Any blanket number about "saving tokens" is either wrong or meaningless, because a coding session consists of fundamentally different token categories that behave completely differently:

1. **New, one-off content** — your prompt, newly written code, the model's first answer to a new question. Here there is structurally almost nothing to save without losing quality.
2. **Repeatedly read, redundant content** — tool schemas resent on every single turn; logs and test output that are largely noise; JSON responses whose structure repeats; old conversation history dragged along only as context.

A real, measured example shows the order of magnitude: on a Claude Code configuration measured on a real machine, **219,000 of 267,000 characters of the request body (82%) were tool schemas** — before the agent had done anything at all. That is category 2, not category 1.

**FLINT's central decision:** we do not promise a number about "the session," but explicitly target **category 2 — the repeatedly read, non-novel tokens**. That is honest AND, for read-heavy agent workflows (as typical in RENCORA/LOKARA development with long Claude Code sessions, many tool calls, and MCP servers), it is often the **larger part of the bill**, not a niche case.

## 2. Target definition (the only number that counts)

> **KPI: "Effective billed tokens per repeatedly-read artifact type"** — measured separately for: tool-schema prefix, logs/test output, JSON payloads, diffs, search results, browser snapshots, old turn history.

Not a target: total output tokens of the answer (the skill layer of the base engine saves 0% input here by its own measurement and can even increase input — with FLINT that is deliberately a small side effect, not a main lever).

The target is deliberately **not** formulated as a single percentage. The dependable statement is a *per-artifact-type, provider-measured* reduction — exactly the numbers that [`MEASUREMENT.md`](./MEASUREMENT.md) produces.

## 3. The four levers — and why they multiply

The trick to get from "50% on one artifact type" to a large reduction of the whole target category is not a better single compressor. It is that four **independent** levers act at **different levels** and therefore multiply rather than merely add.

### Lever A — Engine compression (Detect + Compress)

The base engine's detect/compress stage classifies each payload type and applies a suitable lossy but recoverable compressor. Documented target values per type:

| Type | Target value (base-engine docs) |
|---|---|
| JSON | 70–90% |
| Logs | 85–95% |
| Diffs | 60–80% |
| Search results | 80–95% |
| Text/HTML | 50–80% |
| Code | 40–70% |
| Browser snapshots | up to 129.8× smaller (measured on one case) |

The base engine's pinned 54-run benchmark already shows, for the most read-heavy single cases, **-55.1% (CSV), -50.2% (log), -46.2% (YAML)** — near the target corridor, but not yet at its upper edge on its own.

**Basis: `benchmark_counterfactual`** (base-engine number, not verified by us) — phase 0 in [`MEASUREMENT.md`](./MEASUREMENT.md) re-measures this on real Renker repos.

### Lever B — Trim the subagent tax (attack the 82% block)

The 82% tool-schema block mentioned above is the largest single item in many Claude Code setups with many MCP servers — and it is not automatically compressed by lever A, because it looks structured and "valid," not like log noise.

Concrete FLINT measures:

- Run the base engine's `subagent-tax` diagnostic tool as a **diagnosis first** (local, no provider calls) — shows exactly what percentage of the body comes from which MCP server.
- Disable unused/rarely used MCP servers **per project** (not globally) — RENCORA needs different tools than the resale-automation project.
- Bring large, rarely changed tool schemas into image form via pixel mode where supported — documented effect on the skill layer itself: 1,069 → 415 estimated tokens, -61%.
- Use restricted subagent presets (e.g. only investigator/builder/reviewer tools) instead of giving every subagent the full tool set.

**Expected effect:** a 40–70% reduction of the schema block itself is realistic under typical MCP over-provisioning (many setups load tools a given session never calls). **Basis: `inferred`**, to be measured per project.

### Lever C — Prompt caching on the (now smaller) stable prefix

This is the lever that makes the biggest jump, because it attacks not the token **count** but the effectively **billed price** of those tokens — and that is exactly what you mean by "save tokens," because in the end the bill is what counts.

The base engine contains a cache planner that detects stable prefix boundaries and sets provider-native cache hints (Anthropic, OpenAI, Bedrock, Gemini). Anthropic's cache reads are billed, per industry norm, at a fraction (order of ~0.1×) of the full input price.

Calculation for the tool-schema prefix (illustrative, with the numbers from the measured example session):
- Without caching: 24k tokens of schema prefix × N turns, each billed in full.
- After lever B: prefix reduced to e.g. ~10k tokens (MCP trimming).
- With lever C: from turn 2 of this session that prefix is billed as a cache read → effectively ~1k "token-equivalent" instead of 10k per subsequent turn.
- **Effective reduction of this block over a session: (24k → 1k) = -96%** — but only for the *repeated* portion and only *from the second turn within the cache's TTL*.

**Basis: `provider-reported` once measured live** — until then `inferred` from publicly known cache price factors. Exactly for this reason [`MEASUREMENT.md`](./MEASUREMENT.md) requires this number to be verified against the actual provider bill, not against the base engine's local tokenizer estimate.

### Lever D — Trajectory rewriting + context-window packing

For long RENCORA/LOKARA development sessions (several hours, many turns) the dragged-along history grows. Two built-in mechanisms of the base engine act additionally here:

- **Context-window packing** — fits candidate context into a token budget by BM25 relevance, recency, and error signal, preserving order.
- **Trajectory rewriter** — condenses older, low-value zones of the history, with structural acceptance checks before the result is adopted; rejected rewrites never reach the context.

**Expected effect:** order of 30–60% on the history portion of a long session — depending on how much old context is actually still referenced. **Basis: `inferred`.**

## 4. Why the combination holds — and where not

For a typical read-heavy RENCORA/LOKARA session (many tool calls, several MCP servers, log/JSON/diff-heavy debugging phases) the target category looks roughly like this:

| Share of "repeated" tokens | Lever | Realistic reduction range |
|---|---|---|
| Logs/JSON/diffs/search | Lever A — engine compression | 46–90% per type |
| Tool-schema prefix | Lever B — MCP trimming + pixel mode | 40–70% |
| Remaining prefix across the session | Lever C — prompt caching | an additional ~85–95% on what remains after B |
| Old history in long sessions | Lever D — rewriter + packing | 30–60% |

Because B and C act sequentially on the same block (first make it smaller, then make the rest cheaper) and A/D act on separate blocks, a **large, cumulative reduction of the target category "repeatedly read tokens" in read/tool-heavy sessions is realistic and verifiable with the means described in [`MEASUREMENT.md`](./MEASUREMENT.md)** — not as a marketing number, but as the result of a calculation that discloses every step individually.

### Where the target does NOT apply (explicitly)

- **Short, one-off Q&A sessions without repeated context** — here the target category is small to nonexistent; the skill overhead can even cost more net. Do not use, or leave the skill layer `off`.
- **Pure code generation without log/search/diff-heavy phases** — lever A barely applies, lever C only helps the system prompt.
- **Per-request-billed tools** (e.g. GitHub Copilot premium requests) — token savings do not lower the bill here, because billing is not by tokens.
- **First turn of every new session** — the cache lever (C) only applies from repetition on; cold-start turns see the full cost.

## 5. Evidence discipline

Every number in this repo is given a basis:

- **`inferred`** — local estimate, usually from the base engine's offline tokenizer or publicly known price factors.
- **`benchmark_counterfactual`** — a pinned, reproducible benchmark result of the base engine (adopted, not self-produced).
- **`provider-reported`** — actual usage figures from the Anthropic/OpenAI/Google bill.
- **`verified`** — only after reproduction on a real Renker Industries session with committed raw data.

No statement in this concept is claimed as `verified` before phases 0/1 of [`MEASUREMENT.md`](./MEASUREMENT.md) have been run.
