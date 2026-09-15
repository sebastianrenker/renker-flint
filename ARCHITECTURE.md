# ARCHITECTURE.md — Einbettung über alle Renker-Industries-Projekte

**[1. Ein Proxy, viele Presets](#1-ein-proxy-viele-presets) · [2. Warum projekt-spezifisch](#2-warum-projekt-spezifisch-nicht-global) · [3. Zusammenspiel](#3-zusammenspiel-mit-bestehenden-renker-industries-konstrukten) · [4. Betriebsmodell](#4-betriebsmodell)**

---

## 1. Ein Proxy, viele Presets

Der Proxy der Basis-Engine läuft als ein lokaler Prozess pro Maschine (loopback, Provider-Login läuft unverändert durch). Es ergibt keinen Sinn, ihn pro Projekt neu zu installieren — aber jedes Projekt hat einen anderen Tool- und Log-Zuschnitt. FLINT trennt daher **einen gemeinsamen Proxy** von **projektspezifischen Presets**:

```
                ┌─────────────────────────────────────────┐
                │      Basis-Engine-Proxy (eine Instanz)   │
                │      Engine: detect() + compress()       │
                │      Cache-Planner · Trajectory Rewriter │
                └────────────────────┬────────────────────┘
                                     │
        ┌──────────────┬─────────────┼─────────────┬──────────────┐
        ▼              ▼             ▼             ▼              ▼
  RENCORA/LOKARA   RenkerNet    StyleSync AI   Resell-Automat.  JARVIS/CUSTOS
  Log/JSON/Diff    UI/Build-Log Bild-lastig    JSON/API-Polling Voice/System
  MCP: fs + git    MCP: fs+build MCP: fs        MCP: fs + http   MCP: fs+system
```

Jedes Preset in [`config/`](./config/) beschreibt:

- **welche MCP-Server** für dieses Projekt aktiv sind (Hebel B),
- **welche Skill-Intensität** sinnvoll ist (`lite` für Dauerbetrieb, `ultra` nur bei sehr terser Debugging-Phase),
- **ob Pixel-Mode** greift (eher nein bei StyleSync AI, das selbst schon bild-lastig arbeitet und wo zusätzliche Bild-Turns die Vorteile auffressen können).

## 2. Warum projekt-spezifisch, nicht global

Der größte Fehler bei einer globalen „spar-alles"-Konfiguration ist laut den eigenen Warnungen der Basis-Engine: Regelinjektion + Retries + falsches Cache-Accounting können den Verbrauch in die falsche Richtung treiben (ein reales Beispiel dort: 4.3M vs. 1M Tokens, doppelte Wall-Clock-Zeit). Das passiert am ehesten, wenn ein Setup Tools/Regeln lädt, die für das jeweilige Projekt gar nicht relevant sind.

Deshalb: **MCP-Server-Zuschnitt pro Projekt** ist der wichtigste architektonische Entscheid in FLINT, nicht optional. Die `subagent-tax`-Diagnose wird pro Projekt-Kontext ausgeführt (nicht einmal global), weil unterschiedliche Projekte unterschiedliche MCP-Server aktiv haben.

## 3. Zusammenspiel mit bestehenden Renker-Industries-Konstrukten

- **CUSTOS / Guardian-Konzept** (Beweis-basiertes Plugin-Konzept): FLINT liefert CUSTOS potenziell die Mess-Rohdaten (Token-Deltas, Cache-Hit-Raten) als eine der „Beweis"-Quellen, falls das dortige Konzept externe Evidenzquellen vorsieht. Kein Abhängigkeits-Zwang in die andere Richtung.
- **LOKARA / RENCORA AI**: Lokal-first-Anspruch (keine Cloud-Pflicht) passt zur Architektur der Basis-Engine — Proxy läuft lokal, Originale bleiben in lokaler SQLite, kein externer Server im Pfad. Das ist mit dem DSGVO-/Lokal-Anspruch von LOKARA vereinbar, sofern Provider-Wahl (Anthropic/OpenAI/...) ohnehin schon Teil der bestehenden Architektur ist — FLINT ändert daran nichts, es sitzt nur davor.
- **RenkerNet**: Build-/Deploy-Logs sind ein Paradebeispiel für Hebel A (85–95% Zielwert bei Logs) — voraussichtlich das Projekt mit dem größten Einzel-Hebel-A-Ertrag.

## 4. Betriebsmodell

- Ein Proxy-Prozess, projektspezifisch per `FLINT_PROFILE=<projekt>` oder Arbeitsverzeichnis-Erkennung ausgewählt.
- Presets liegen versioniert in diesem Repo ([`config/`](./config/)), nicht in der lokalen Laufzeit-Config der Basis-Engine direkt — letztere wird beim Setup aus dem versionierten Preset generiert, damit Änderungen nachvollziehbar bleiben (git-Historie statt stiller lokaler Drift).
- Kein Renker-Industries-Projekt-Code wird verändert, um FLINT einzusetzen — reine Umgebungs-/Proxy-Ebene, analog zum eigenen Anspruch der Basis-Engine, Config-Dateien nie dauerhaft zu editieren (temporäres `wrap` statt dauerhaftem Wrapping).
