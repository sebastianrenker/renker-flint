# MEASUREMENT.md — Die Reduktion falsifizieren, nicht behaupten

**[Phase 0 — Baseline](#phase-0--baseline-vor-jeder-änderung) · [Phase 1 — Hebel A](#phase-1--hebel-a-isoliert-testen) · [Phase 2 — Hebel B](#phase-2--hebel-b-isoliert-testen) · [Phase 3 — Hebel C](#phase-3--hebel-c-messen-der-entscheidende-schritt) · [Phase 4 — Gesamtzahl](#phase-4--gesamtzahl-für-die-zielkategorie) · [Rollback](#rollback-regel)**

---

Jeder Schritt hier folgt einer einfachen Grundregel: Vergleiche die *provider-abgerechneten* Gesamtwerte für dieselbe Aufgabe mit und ohne die Betriebsschicht. Steigen die abgerechneten Kosten für dieselbe Aufgabe, wird die Schicht für diesen Workload abgeschaltet. FLINT wendet diese Regel auf jeden einzelnen Hebel einzeln an, bevor sie kombiniert werden.

## Phase 0 — Baseline (vor jeder Änderung)

1. Die Token-Sink-Analyse der Basis-Engine (`learn`) auf mindestens einem produktiven Projekt (empfohlen: RENCORA/LOKARA, da dort die längste Historie existiert) — liest lokal, read-only, rankt Token-Sinks nach Größe.
2. Die `subagent-tax`-Diagnose — misst den realen Tool-Schema-Anteil auf deiner Maschine, im Isolations-Modus zusätzlich für den Floor-Wert ohne projektspezifische MCP-Server.
3. Session-Statistik (`stats`) für die letzten N Sessions als Referenzpunkt.
4. Ergebnis dokumentieren: Anteil Kategorie 1 (neu) vs. Kategorie 2 (wiederholt) am Gesamtvolumen, pro Projekt. Ohne diese Zahl ist jede Reduktions-Behauptung nicht überprüfbar, weil unklar bliebe, worauf sie sich bezieht.

**Abnahmekriterium Phase 0:** Baseline-Zahlen liegen vor, mit Zeitstempel und Werkzeug-Version, committed in diesem Repo unter `measurements/baseline-<projekt>-<datum>.json` (Rohdaten, keine Behauptung).

## Phase 1 — Hebel A isoliert testen

1. Ein A/B-Lauf (`trial`) auf einer realistischen, wiederholbaren Aufgabe — mit und ohne Betriebsschicht.
2. Der Trial-Report — Vergleich der providerseitig gemeldeten Tokens, nicht nur der lokalen Schätzung.
3. Für jeden Artefakt-Typ (Log, JSON, Diff, Suche), der in der Aufgabe vorkommt, den gemessenen Reduktionswert gegen die in [`CONCEPT.md`](./CONCEPT.md) genannten Zielkorridore prüfen.

**Abnahmekriterium:** Reduktion ist `provider-reported`, nicht nur `inferred`, für mindestens 3 wiederholte Läufe pro Aufgabentyp.

## Phase 2 — Hebel B isoliert testen

1. `subagent-tax`-Report vor und nach MCP-Trimming pro Projekt vergleichen.
2. Prüfen, dass keine für das Projekt tatsächlich genutzte Tool-Funktion verloren geht (Regressionstest: dieselbe Aufgabe muss weiterhin lösbar sein — Qualität geht nie zulasten der Ersparnis, analog zum Auto-Rollback der Basis-Engine, das Änderungen zurücknimmt, wenn sie die Tokens/Turn nicht senken).

**Abnahmekriterium:** Schema-Präfix-Größe sinkt messbar, UND alle bisherigen Tool-Aufrufe der letzten 30 Tage (aus der Session-Statistik) sind mit dem getrimmten Set weiterhin abbildbar.

## Phase 3 — Hebel C messen (der entscheidende Schritt)

1. Cache-Planner aktivieren, Session mit mind. 5 Turns fahren, bei der derselbe Präfix wiederholt auftritt.
2. Provider-Antwort auf `cache_read_input_tokens` / äquivalentes Feld prüfen (Anthropic Usage-Objekt) — das ist die einzige Quelle, die hier zählt, nicht der lokale Schätzer.
3. Effektive Kostenreduktion für diesen Block berechnen: `(voller Preis - (Cache-Write-Anteil × voller Preis + Cache-Read-Anteil × Cache-Preis)) / voller Preis`.

**Abnahmekriterium:** Gemessener Wert ist `provider-reported` und liegt im in [`CONCEPT.md`](./CONCEPT.md) Abschnitt 3 genannten Korridor (~85–95% auf den nach Phase 2 verbliebenen Präfix). Weicht er ab, wird die Zahl in `CONCEPT.md` korrigiert — nicht die Messung angepasst, bis sie passt.

## Phase 4 — Gesamtzahl für die Zielkategorie

1. Aus Phase 1–3 die kumulierte Reduktion für die Zielkategorie „wiederholt gelesene Tokens" berechnen (nicht Gesamt-Session).
2. Gegen die Baseline aus Phase 0 den Anteil dieser Kategorie an der Gesamtrechnung multiplizieren, um die **Auswirkung auf die Gesamtrechnung** zu erhalten (diese Zahl ist typischerweise kleiner als die Reduktion auf die Zielkategorie, weil Kategorie 1 nicht komprimierbar ist — und das ist beabsichtigt ehrlich, siehe `CONCEPT.md` Abschnitt 1).
3. Beide Zahlen getrennt berichten: „X% auf Zielkategorie wiederholt gelesener Tokens" UND „Y% auf Gesamtrechnung dieses Projekts" — nie nur die größere Zahl ohne die kleinere.

## Rollback-Regel

Jede Maßnahme, die in Phase 1–3 die Tokens/Kosten pro Turn nicht senkt (gemessen `provider-reported`), wird zurückgenommen — analog zum Auto-Rollback der Basis-Engine, das genau das automatisiert. FLINT übernimmt dieses Prinzip manuell, bis eine äquivalente Automatisierung für die Renker-Presets existiert (siehe [`ROADMAP.md`](./ROADMAP.md), Phase 4).
