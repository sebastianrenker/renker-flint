# ROADMAP.md

## Phase 0 — Baseline (kein Risiko, keine Änderung am Setup)
- [ ] Token-Sink-Analyse (`learn`) auf RENCORA/LOKARA-Projektverzeichnis laufen lassen
- [ ] `subagent-tax`-Diagnose (isoliert + real) laufen lassen
- [ ] Session-Statistik (`stats`) für bestehende Sessions exportieren
- [ ] Ergebnisse in `measurements/baseline-*.json` committen

## Phase 1 — Installation, minimal-invasiv
- [ ] Skill-Ebene der Basis-Engine installieren — Effekt: klein, aber ohne Proxy-Risiko, guter erster Testpunkt
- [ ] CLI der Basis-Engine installieren, Proxy einmal per temporärem `wrap` (nicht dauerhaft) testen
- [ ] Phase 1 aus `MEASUREMENT.md` für Hebel A durchlaufen

## Phase 2 — Projekt-Presets
- [ ] Für jedes aktive Projekt (RENCORA/LOKARA, RenkerNet, StyleSync AI, Resell-Automatisierung, JARVIS) ein Preset in `config/` ableiten
- [ ] MCP-Server-Zuschnitt pro Projekt (Hebel B) umsetzen
- [ ] Phase 2 aus `MEASUREMENT.md` durchlaufen, Regressionstest pro Projekt

## Phase 3 — Caching + lange Sessions
- [ ] Cache-Planner aktivieren, auf Anthropic-Sessions verifizieren (`provider-reported`)
- [ ] Trajectory Rewriter für RENCORA/LOKARA-Langsessions aktivieren (Threshold konservativ starten)
- [ ] Phase 3 aus `MEASUREMENT.md` durchlaufen

## Phase 4 — Dauerbetrieb + Regressions-Guard
- [ ] Dauerhaftes Wrapping erst nach bestandener Phase 1–3, nicht vorher
- [ ] Wiederkehrenden Auto-Rollback-Lauf (z. B. wöchentlich) etablieren
- [ ] Einfacher Vergleichs-Check: letzte N Sessions vs. Baseline aus Phase 0, Abweichung nach unten löst Review aus (nicht automatisches Abschalten — erst verstehen, dann entscheiden)
- [ ] `CONCEPT.md` Abschnitt 5 mit den dann `verified` gewordenen Zahlen aktualisieren

## Nicht-Ziele (bewusst ausgeklammert)
- Kein Fork der Basis-Engine, kein eigener Proxy-Code — FLINT bleibt Konfigurations-/Mess-Ebene.
- Keine automatische Skill-Ultra-Aktivierung ohne projektbezogene Prüfung — Skill-Intensität ist ein UX-Entscheid pro Projekt, kein globaler Schalter.
- Keine Reduktions-Behauptung auf die Gesamtrechnung, solange Phase 4 aus `MEASUREMENT.md` nicht gezeigt hat, wie groß Kategorie 2 tatsächlich am jeweiligen Projekt ist.
