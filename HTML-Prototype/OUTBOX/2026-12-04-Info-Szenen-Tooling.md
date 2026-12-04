---
Titel: Szenen-Tooling & Mapping – Architektur-Kurzfassung + Stand
Typ: Info
Status: erledigt
Priorität: hoch
Auftraggeber: Koordinator
Agent: HTML-Prototyp-Agent
Erstellt: 2026-12-04
Fälligkeit: –
Abhängigkeiten: `HTML-Prototype/notrufzentrale/index.html` (Commit 8da168d)
---

# Szenen-Tooling & Mapping – Stand 2026-12-04

## 1. Was geliefert wurde

- **Dokumentation (HTML):** `HTML-Prototype/notrufzentrale/ARCHITEKTUR.html`
  (eigenständig, offline lesbar, dunkles Layout wie der Prototyp).
- **Keine Code-Änderungen** in diesem Schritt – reine Planung/Dokumentation.

## 2. Ausgangslage

`notrufzentrale/index.html` (aus Commit `8da168d`, per Fast-Forward gepullt) ist ein
funktionierendes **Authoring-Tool**: Hintergrund laden, **fix 5 Monitore** per
Eckpunkten mappen, JSON speichern/laden, Live-Ansicht per Snapshot + Mesh-Warp
(Canvas) bzw. WebGL-Pfad.

## 3. Beschlossene Zielarchitektur (Kurzfassung)

| Punkt | Entscheidung |
|---|---|
| Mapping | **N Regionen pro Szene** statt fix 5 (Add/Remove/Duplicate, in Save/Load enthalten) |
| Laufzeit | **Vorgerenderte Assets** (Video/Bild/Canvas) – keine Live-iframes, keine Capture-Schleife |
| Editor | **Eine** Quellen-Abstraktion + **ein** Bake-Schritt (einheitliche Erzeugung) |
| Formate | Designfläche (1920×1080) + **Crop-Profile** (PC 16:9 / Phone 9:16), Editor zeigt Beschnitt |
| Ebenen | Hintergrund → 3D-Charakter → Vordergrund-Cutout (Alpha) → Okklusion ohne Tiefenpuffer |
| Datenmodell | **Ein** `scene.json` (v2) für Ebenen, Regionen, Masken, Gameplay, Timing |
| Sonderfälle | Siehe Abschnitt 4 – müssen im Tool zentralisiert erhalten bleiben |

Details, Diagramme und JSON-Schema: siehe `ARCHITEKTUR.html`.

## 4. Sonderfälle der Monitore (Inventar, darf nicht verloren gehen)

| # | Fall | Ist-Wert | Konsequenz |
|---|---|---|---|
| 1 | Blinken | 1 s, `steps(2)` → 500 ms | zentrale Periodendefinition |
| 2 | Puls | 1,2 s, Schritt 150 ms | fps muss Phasenschritt treffen |
| 3 | Phasen-Overlays | Badge/Ring separat gerendert | procedural + Timing aus Manifest |
| 4 | Deterministische Zeit | `virtualNow` | reproduzierbares Bake |
| 5 | Seeded RNG | `seedRng()` | reproduzierbare Einsätze |
| 6 | Qualitäts-Presets | 240/360/480 px, mesh 4/6/8, dpr 1–1.5 | aktuell doppelt (`QUALITY`, `GPU_QUALITY`) → zusammenführen |
| 7 | Pre-Render-Pfad | `PRE{frameMs:33, loopMs}` | vorhandene Basis für Bake |
| 8 | Kartenkacheln | OSM online | beim Bake einbrennen (offline) |

**Invariante:** Loop = gemeinsames Vielfaches der Perioden. Blink 1000 ms + Puls 1200 ms
→ LCM 6000; empfohlen **12000 ms** bei **20 fps** (50 ms; Puls-Schritt 150 ms = 3 Frames).
Der Bake muss diese Regel prüfen und bei Verstoß abbrechen.

## 5. Modulstruktur (Vorschlag)

```
notrufzentrale/
  core/            clock, rng, phases, monitors/, capture, projection, quality, bake
  scenes/<szene>/  scene.json + content/
  studio.html      Editor mit Szenenauswahl (mappen + baken)
  runtime/player.js
```

## 6. Phasenplan

| Phase | Inhalt | Status |
|---|---|---|
| A | Schema v2 + dynamische Regionsliste + Crop-Overlay + Migration der 5-Monitor-JSON | offen |
| B | Bake-Pipeline (Quellen → Frames → ffmpeg → Manifest) | offen |
| C | Runtime-Kompositor (Quads, Blends, Ebenen, Charakter, Okklusion) | offen |
| D | Masken-Modus im Editor (Graustufen → Alpha-Cutout) | offen |

## 7. Offene Entscheidungen (bitte bestätigen)

1. **Start mit Phase A** wie vorgeschlagen (Schema v2 + Regionsliste + Crop-Overlay)?
2. **Bake-fps 20** (saubere Phasen) oder 30 fps mit angepasstem Puls-Schritt (z. B. 166,7 ms)?
3. **Regression:** bleibt die 5-Monitor-Ansicht als Szenen-Variante erhalten (Migration) oder wird sie ersetzt?
4. **Ablage:** `core/` unter `notrufzentrale/core/` – oder als eigenständiger Bereich `Tooling/`?

## 8. Sonstiger Stand im Bereich

- Aufgabe `Audio-Musik-Klicksound` und `Beispielszene-Szene1` sind `erledigt` (liegen in der OUTBOX).
- `notrufzentrale/` ist lokal vorhanden (nur `index.html`, Stand Remote).
- Lokal unverändert offen (nicht vom Agenten angefasst): 39 Löschungen + 4 Änderungen in
  `Bilderzeugung/Trainingsdaten/Regina_3D/`, untracked `Modeling/` – Klärung durch Koordinator.

---

*Verfasst: 2026-12-04 · HTML-Prototyp-Agent*
