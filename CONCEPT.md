# CONCEPT.md — Wie eine große, ehrliche Reduktion erreichbar ist

**[1. Das Problem mit pauschalen Sparzahlen](#1-das-problem-mit-pauschalen-sparzahlen) · [2. Zieldefinition](#2-zieldefinition-die-einzige-zahl-die-zählt) · [3. Die vier Hebel](#3-die-vier-hebel--und-warum-sie-sich-multiplizieren) · [4. Warum die Kombination trägt](#4-warum-die-kombination-trägt--und-wo-nicht) · [5. Evidenz-Disziplin](#5-evidenz-disziplin)**

---

## 1. Das Problem mit pauschalen Sparzahlen

Jede pauschale Zahl über „Tokens sparen" ist entweder falsch oder bedeutungslos, weil eine Coding-Session aus grundverschiedenen Token-Kategorien besteht, die sich völlig unterschiedlich verhalten:

1. **Neuer, einmaliger Content** — dein Prompt, neu geschriebener Code, die erste Antwort des Modells auf eine neue Frage. Hier gibt es strukturell fast nichts zu sparen, ohne Qualität zu verlieren.
2. **Wiederholt gelesener, redundanter Content** — Tool-Schemas, die bei jedem einzelnen Turn erneut mitgeschickt werden; Logs und Testausgaben, die zu großen Teilen aus Rauschen bestehen; JSON-Antworten, deren Struktur sich wiederholt; alte Konversationshistorie, die nur noch als Kontext mitgeschleift wird.

Ein reales, gemessenes Beispiel zeigt die Größenordnung: Bei einer auf einer echten Maschine gemessenen Claude-Code-Konfiguration bestanden **219.000 von 267.000 Zeichen des Request-Bodys (82%) aus Tool-Schemas** — bevor der Agent überhaupt etwas getan hat. Das ist Kategorie 2, nicht Kategorie 1.

**Die zentrale Entscheidung von FLINT:** Wir versprechen keine Zahl über „die Session", sondern zielen explizit auf **Kategorie 2 — die wiederholt gelesenen, nicht-neuartigen Tokens**. Das ist ehrlich UND ist für read-lastige Agent-Workflows (wie sie bei RENCORA/LOKARA-Entwicklung mit langen Claude-Code-Sessions, vielen Tool-Calls und MCP-Servern typisch sind) oft der **größere Teil der Rechnung**, nicht ein Nischenfall.

## 2. Zieldefinition (die einzige Zahl, die zählt)

> **KPI: „Effektive abgerechnete Tokens pro wiederholt gelesenem Artefakt-Typ"** — gemessen getrennt für: Tool-Schema-Präfix, Logs/Testausgaben, JSON-Payloads, Diffs, Suchergebnisse, Browser-Snapshots, alte Turn-Historie.

Nicht Ziel: Gesamt-Output-Tokens der Antwort (die Skill-Ebene der Basis-Engine spart hier laut deren eigener Messung 0% Input und kann Input sogar erhöhen — das ist bei FLINT bewusst ein kleiner Nebeneffekt, kein Haupthebel).

Das Ziel wird bewusst **nicht** als einzelne Prozentzahl formuliert. Die belastbare Aussage ist eine *pro Artefakt-Typ getrennte, provider-gemessene* Reduktion — genau die Zahlen, die [`MEASUREMENT.md`](./MEASUREMENT.md) erzeugt.

## 3. Die vier Hebel — und warum sie sich multiplizieren

Der Trick, um von „50% bei einem Artefakt-Typ" auf eine große Reduktion der gesamten Zielkategorie zu kommen, ist nicht ein besserer einzelner Kompressor. Es ist, dass vier **unabhängige** Hebel auf **verschiedenen Ebenen** ansetzen und sich dadurch multiplizieren statt nur addieren.

### Hebel A — Engine-Kompression (Detect + Compress)

Die Detect/Compress-Stufe der Basis-Engine klassifiziert jeden Payload-Typ und wendet einen passenden verlustbehafteten, aber wiederherstellbaren Kompressor an. Dokumentierte Zielwerte pro Typ:

| Typ | Zielwert (Basis-Engine-Doku) |
|---|---|
| JSON | 70–90% |
| Logs | 85–95% |
| Diffs | 60–80% |
| Suchergebnisse | 80–95% |
| Text/HTML | 50–80% |
| Code | 40–70% |
| Browser-Snapshots | bis zu 129.8× kleiner (gemessen an einem Fall) |

Das gepinnte 54-Run-Benchmark der Basis-Engine zeigt für die read-lastigsten Einzelfälle bereits **-55.1% (CSV), -50.2% (Log), -46.2% (YAML)** — nah am Zielkorridor, aber allein noch nicht am oberen Rand.

**Basis: `benchmark_counterfactual`** (Zahl der Basis-Engine, nicht von uns verifiziert) — Phase 0 in [`MEASUREMENT.md`](./MEASUREMENT.md) misst das auf echten Renker-Repos nach.

### Hebel B — Subagent-Tax kürzen (den 82%-Block angreifen)

Der oben genannte 82%-Tool-Schema-Block ist der größte Einzelposten in vielen Claude-Code-Setups mit vielen MCP-Servern — und er wird von Hebel A nicht automatisch mitkomprimiert, weil er strukturiert und „gültig" aussieht, nicht wie Log-Rauschen.

FLINT-Maßnahmen konkret:

- Das `subagent-tax`-Diagnosewerkzeug der Basis-Engine als **Diagnose zuerst** ausführen (lokal, keine Provider-Calls) — zeigt exakt, wie viel Prozent des Bodys von welchem MCP-Server kommen.
- Ungenutzte/selten gebrauchte MCP-Server **pro Projekt** (nicht global) deaktivieren — RENCORA braucht andere Tools als das Resell-Automatisierungs-Projekt.
- Große, selten geänderte Tool-Schemas via Pixel-Mode in Bild-Form bringen, wo unterstützt — dokumentierter Effekt an der Skill-Ebene selbst: 1.069 → 415 geschätzte Tokens, -61%.
- Eingeschränkte Subagent-Presets (z. B. nur Investigator-/Builder-/Reviewer-Werkzeuge) verwenden, statt jedem Subagent das volle Werkzeug-Set mitzugeben.

**Erwarteter Effekt:** Eine Reduktion des Schema-Blocks selbst um 40–70% ist bei typischer MCP-Über-Provisionierung realistisch (viele Setups laden Tools, die eine gegebene Session nie aufruft). **Basis: `inferred`**, projektspezifisch zu messen.

### Hebel C — Prompt-Caching auf den (jetzt kleineren) stabilen Präfix

Das ist der Hebel, der den größten Sprung macht, weil er nicht die Token-**Zahl**, sondern den effektiv **abgerechneten Preis** dieser Tokens angreift — und genau danach fragst du, wenn du „Tokens sparen" meinst, weil am Ende die Rechnung zählt.

Die Basis-Engine enthält einen Cache-Planner, der stabile Präfix-Grenzen erkennt und provider-native Cache-Hints setzt (Anthropic, OpenAI, Bedrock, Gemini). Anthropic's Cache-Reads werden branchenüblich zu einem Bruchteil (Größenordnung ~0.1×) des vollen Input-Preises abgerechnet.

Rechnung für den Tool-Schema-Präfix (illustrativ, mit den Zahlen aus der gemessenen Beispielsession):
- Ohne Caching: 24k Tokens Schema-Präfix × N Turns, jeder voll abgerechnet.
- Nach Hebel B: Präfix z. B. auf ~10k Tokens reduziert (MCP-Trimming).
- Mit Hebel C: Ab Turn 2 dieser Session wird dieser Präfix als Cache-Read abgerechnet → effektiv ~1k „Tokens-Äquivalent" statt 10k pro Folge-Turn.
- **Effektive Reduktion dieses Blocks über eine Session: (24k → 1k) = -96%** — aber eben nur für den *wiederholten* Anteil und nur *ab dem zweiten Turn innerhalb der TTL des Caches*.

**Basis: `provider-reported`, sobald live gemessen** — bis dahin `inferred` aus öffentlich bekannten Cache-Preisfaktoren. Genau deswegen verlangt [`MEASUREMENT.md`](./MEASUREMENT.md), dass diese Zahl mit der tatsächlichen Provider-Rechnung verifiziert wird, nicht mit dem lokalen Tokenizer-Schätzer der Basis-Engine.

### Hebel D — Trajectory Rewriting + Context-Window-Packing

Für lange RENCORA-/LOKARA-Entwicklungssessions (mehrere Stunden, viele Turns) wächst die mitgeschleifte Historie. Zwei eingebaute Mechanismen der Basis-Engine greifen hier zusätzlich:

- **Context-Window-Packing** — passt Kandidaten-Kontext per BM25-Relevanz, Aktualität und Error-Signal in ein Token-Budget ein, Reihenfolge bleibt erhalten.
- **Trajectory Rewriter** — verdichtet ältere, geringwertige Zonen der Historie, mit strukturellen Akzeptanz-Checks, bevor das Ergebnis übernommen wird; abgelehnte Rewrites landen nie im Kontext.

**Erwarteter Effekt:** Größenordnung 30–60% auf den Historien-Anteil einer langen Session — abhängig davon, wie viel Alt-Kontext tatsächlich noch referenziert wird. **Basis: `inferred`.**

## 4. Warum die Kombination trägt — und wo nicht

Für eine typische read-lastige RENCORA-/LOKARA-Session (viele Tool-Calls, mehrere MCP-Server, Log-/JSON-/Diff-lastige Debugging-Phasen) sieht die Ziel-Kategorie ungefähr so aus:

| Anteil an „wiederholten" Tokens | Hebel | Realistischer Reduktionsbereich |
|---|---|---|
| Logs/JSON/Diffs/Suche | Hebel A — Engine-Kompression | 46–90% je Typ |
| Tool-Schema-Präfix | Hebel B — MCP-Trimming + Pixel-Mode | 40–70% |
| Verbleibender Präfix über die Session | Hebel C — Prompt-Caching | zusätzlich ~85–95% auf das, was nach B übrig bleibt |
| Alte Historie in langen Sessions | Hebel D — Rewriter + Packing | 30–60% |

Da B und C auf demselben Block sequenziell wirken (erst kleiner machen, dann den Rest günstiger machen) und A/D auf separaten Blöcken wirken, ist eine **große, kumulierte Reduktion auf die Zielkategorie „wiederholt gelesene Tokens" in read-/tool-lastigen Sessions realistisch und mit den in [`MEASUREMENT.md`](./MEASUREMENT.md) beschriebenen Mitteln überprüfbar** — nicht als Marketingzahl, sondern als Ergebnis einer Rechnung, die jeder Schritt einzeln offenlegt.

### Wo das Ziel NICHT gilt (explizit)

- **Kurze, einmalige Q&A-Sessions ohne wiederholten Kontext** — hier ist die Zielkategorie klein bis nicht vorhanden; der Skill-Overhead kann sogar netto mehr kosten. Nicht einsetzen bzw. Skill-Ebene auf `off` lassen.
- **Reine Code-Generierung ohne Log-/Such-/Diff-lastige Phasen** — Hebel A greift kaum, Hebel C hilft nur beim System-Prompt.
- **Pro-Request abgerechnete Tools** (z. B. GitHub-Copilot-Premium-Requests) — Token-Einsparung senkt hier die Rechnung nicht, weil nicht nach Tokens abgerechnet wird.
- **Erster Turn jeder neuen Session** — Cache-Hebel (C) greift erst ab Wiederholung; Cold-Start-Turns sehen die vollen Kosten.

## 5. Evidenz-Disziplin

Jede Zahl in diesem Repo wird mit einer Basis versehen:

- **`inferred`** — lokale Schätzung, meist aus dem Offline-Tokenizer der Basis-Engine oder öffentlich bekannten Preisfaktoren.
- **`benchmark_counterfactual`** — ein gepinntes, nachvollziehbares Benchmark-Ergebnis der Basis-Engine (übernommen, nicht selbst erzeugt).
- **`provider-reported`** — tatsächliche Nutzungszahlen aus der Anthropic/OpenAI/Google-Rechnung.
- **`verified`** — nur nach Reproduktion auf einer echten Renker-Industries-Session mit committeten Rohdaten.

Keine Aussage in diesem Konzept wird als `verified` behauptet, bevor Phase 0/1 aus [`MEASUREMENT.md`](./MEASUREMENT.md) durchlaufen wurden.
