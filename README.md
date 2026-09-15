<div align="center">

# RENKER FLINT

**Betriebsschicht über der Token-Reduktions-Basis-Engine, die die Token-Kosten read-lastiger Agent-Sessions nachweisbar senkt — und jede Zahl belegt, statt sie zu behaupten.**

![Status](https://img.shields.io/badge/status-Konzeptphase-orange)
![Layer](https://img.shields.io/badge/typ-Konfig%20%C2%B7%20Mess%20%C2%B7%20Betrieb-blue)
![Evidence](https://img.shields.io/badge/evidenz-gelabelt-informational)
![License](https://img.shields.io/badge/license-MIT-green)
![No vendored code](https://img.shields.io/badge/fremd--code-0%20Zeilen-lightgrey)

**[Warum](#-warum-dieses-repo-existiert) · [Was FLINT misst](#-was-flint-misst) · [Die vier Hebel](#-die-vier-hebel) · [Die Zahlen](#-die-zahlen) · [Wann einsetzen](#-wann-einsetzen--wann-nicht) · [Status](#-status)**

</div>

---

> Renker Industries interne Referenz. Kein eigenständiges Tool, kein Fork, kein Vendoring von Fremd-Code. FLINT ist die Konfigurations-, Mess- und Betriebsschicht, die eine externe Token-Reduktions-Basis-Engine (Skill + Engine + Proxy) so einsetzt, dass die Einsparung für *definierte, read-lastige Workloads* — nicht für jede Session — verlässlich groß ausfällt und das auch **beweist**, statt es zu behaupten.

## 🌍 Warum dieses Repo existiert

Die zugrunde liegende Basis-Engine ist selbst explizit vorsichtig mit Prozentzahlen: die Skill-Ebene spart 0% Input, kostet sogar Input, und die gemessenen Proxy-Zahlen liegen je nach Fall zwischen -27% (schlechtester Fall im Referenz-Benchmark) und -55% (bester Einzelfall), im Mix bei -33.2%. Die eine große Marketingzahl, die jeder erwartet, gibt es dort bewusst nicht.

**FLINT hält sich an dieselbe Disziplin.** Statt einer pauschalen Prozentzahl über „die Session" definiert dieses Konzept präzise, *für welche Kategorie von Tokens* und *unter welchen Bedingungen* eine große, verlässliche Reduktion realistisch und nachweisbar ist — nämlich für die **wiederholt gelesenen, nicht neuartigen** Anteile einer Session (Tool-Schemas, Logs, JSON, Diffs, Suchergebnisse, alte Historie) — und liefert das Mess-Protokoll, mit dem du das auf deinen eigenen RENCORA-/LOKARA-/RenkerNet-Sessions selbst verifizierst, bevor du dich darauf verlässt.

## 🎯 Was FLINT misst

Eine Coding-Session besteht aus zwei grundverschiedenen Token-Kategorien:

| Kategorie | Beispiele | Sparpotenzial |
|---|---|---|
| **1 — Neu / einmalig** | dein Prompt, neu geschriebener Code, die erste Antwort auf eine neue Frage | strukturell fast nichts, ohne Qualitätsverlust |
| **2 — Wiederholt gelesen** | Tool-Schemas jedes Turns, Logs & Testausgaben, JSON-Payloads, Diffs, Suchergebnisse, alte Historie | groß — und in read-/tool-lastigen Sessions oft der größere Teil der Rechnung |

FLINT zielt **ausschließlich auf Kategorie 2** und macht diese Grenze überall explizit. Der KPI ist *„effektive abgerechnete Tokens pro wiederholt gelesenem Artefakt-Typ"* — getrennt gemessen, nicht als eine Sammelzahl. Details: [`CONCEPT.md`](./CONCEPT.md).

## 🧱 Die vier Hebel

FLINT kombiniert vier **unabhängige** Mechanismen der Basis-Engine, die auf **verschiedenen Ebenen** ansetzen und sich dadurch multiplizieren statt nur addieren:

| Hebel | Was er tut | Greift an |
|---|---|---|
| **A — Engine-Kompression** | typ-spezifische, wiederherstellbare Kompression von Logs/JSON/Diffs/Suche | Payload-Volumen |
| **B — Subagent-Tax-Trimming** | den Tool-Schema-Präfix pro Projekt kleiner schneiden | größten Einzelblock vieler MCP-Setups |
| **C — Prompt-Cache-Planung** | stabilen Präfix ab Turn 2 als günstigen Cache-Read abrechnen | den *Preis* der Tokens, nicht die Zahl |
| **D — Trajectory-Rewriting** | alte, geringwertige Historie verdichten | Kontext langer Sessions |

Warum sich das multipliziert und wo es **nicht** greift: [`CONCEPT.md`](./CONCEPT.md), Abschnitt 3–4.

## 📊 Die Zahlen

Noch ist **keine** Zahl in diesem Repo `verified`. Jede trägt eine Evidenz-Basis:

| Basis | Bedeutung |
|---|---|
| `inferred` | lokale Schätzung (Offline-Tokenizer oder öffentlich bekannte Preisfaktoren) |
| `benchmark_counterfactual` | gepinntes, nachvollziehbares Benchmark-Ergebnis der Basis-Engine (übernommen, nicht selbst erzeugt) |
| `provider-reported` | tatsächliche Nutzungszahlen aus der Anthropic/OpenAI/Google-Rechnung |
| `verified` | nur nach Reproduktion auf einer echten Renker-Industries-Session mit committeten Rohdaten |

Die erste `provider-reported`-Messung entsteht in Phase 0 des [`ROADMAP.md`](./ROADMAP.md). Bis dahin bleibt jede Aussage bewusst als Schätzung markiert.

## 🗂 Struktur dieses Repos

| Datei | Inhalt |
|---|---|
| [`CONCEPT.md`](./CONCEPT.md) | Das Konzept: Ziel-Kategorie, die vier Hebel, warum sie sich multiplizieren, Grenzen, Evidenz-Disziplin |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | Wie FLINT über alle Renker-Industries-Projekte (RENCORA/LOKARA, RenkerNet, StyleSync AI, Resell-Automatisierung, JARVIS, CUSTOS) gelegt wird |
| [`MEASUREMENT.md`](./MEASUREMENT.md) | Das Mess- und Abnahme-Protokoll — wie du den Claim auf deiner eigenen Maschine falsifizierst statt glaubst |
| [`ROADMAP.md`](./ROADMAP.md) | Phasenplan von Baseline-Messung bis zum laufenden Regressions-Guard |
| [`config/renker-flint.preset.json`](./config/renker-flint.preset.json) | Beispiel-Konfiguration als Startpunkt für Presets pro Projekt |
| [`measurements/`](./measurements/) | Rohdaten aller Mess-Läufe — die einzige Grundlage, auf der eine Zahl zu `verified` hochgestuft wird |

## 🧭 Wann einsetzen · wann nicht

| ✅ Einsetzen | ⛔ Nicht einsetzen |
|---|---|
| Lange, read-/tool-lastige Sessions (viele Tool-Calls, mehrere MCP-Server) | Kurze, einmalige Q&A ohne wiederholten Kontext |
| Log-/JSON-/Diff-lastige Debugging-Phasen | Reine Code-Generierung ohne Log-/Such-/Diff-Anteil |
| Token-basiert abgerechnete Provider | Pro-Request abgerechnete Tools (z. B. Copilot-Premium-Requests) |
| Ab dem 2. Turn innerhalb der Cache-TTL | Cold-Start-Turns (Cache-Hebel greift noch nicht) |

## 🚦 Status

**Konzeptphase.** Phase 0 (Baseline-Messung) ist der erste Schritt, siehe [`ROADMAP.md`](./ROADMAP.md). Solange keine `provider-reported`-Rohdaten in [`measurements/`](./measurements/) liegen, ist FLINT ein begründeter Plan — keine belegte Ersparnis.

## 📜 Lizenz

Dieses Repo (Konzept, Doku, Beispiel-Configs) steht unter MIT, siehe [`LICENSE`](./LICENSE). Es enthält **keinen** fremden Code — die zugrunde liegende Basis-Engine (Proxy/Engine) ist separat lizenziert und wird hier nur als externe Umgebungs-Ebene *eingesetzt*, nicht eingebettet. Vor produktivem Einsatz die jeweilige Original-Lizenz der eingesetzten Basis-Engine prüfen — das ist keine Rechtsberatung.
