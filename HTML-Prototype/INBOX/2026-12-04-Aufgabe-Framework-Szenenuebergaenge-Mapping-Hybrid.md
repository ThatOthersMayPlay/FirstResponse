---
Titel: Framework-Ausbau – Szenen-Übergänge, Flächen-Mapping/Bake, Hybrid-Overlay
Typ: Aufgabe
Status: offen
Priorität: hoch
Auftraggeber: Koordinator
Agent: HTML-Prototyp-Agent
Erstellt: 2026-12-04
Fälligkeit: 2026-12-18
Abhängigkeiten: HTML-Prototype/OUTBOX/2026-12-04-Info-Szenen-Tooling.md; HTML-Prototype/notrufzentrale/ARCHITEKTUR.html; Scene-Development/MVP-Intro-Szenen-1-bis-4/Stand.md; HTML-Prototype/INBOX/2026-11-06-Aufgabe-Prototyp-Spielbar-mit-Hintergruenden.md
---

## Ziel

Der HTML-Prototyp ist der wichtigste Bereich des Projekts: Dort wird das Spiel sichtbar. Diese Aufgabe bündelt den **Framework-Ausbau** und legt die Reihenfolge innerhalb des Prototyps fest.

## Klarstellung (verbindlich)

- **Es gibt keine interaktive Notrufzentrale.** Verbindlich sind die **Szenen wie in `Scene-Development/` festgelegt**.
- Die **Monitor-Darstellung der Notrufzentrale ist ein ausgelagertes Tool** (`HTML-Prototype/notrufzentrale/`, Autorings-Tool). Sie ist **nicht** das Spiel.
- Die **Mapping-Funktionalität** (Flächen definieren → Inhalte backen → auf Flächen mappen) gehört dagegen **in das Grundframework** des Prototyps. Alles wird gebacken und dann auf festgelegte Flächen gemappt.

## Priorisierung innerhalb des Prototyps

Reihenfolge ist verbindlich. Punkt 2 und 3 sind wichtiger als Voicing und weitere Hintergründe.

### 1. Spielbarer Durchlauf mit echten Bildern (P1)
- Echte Szenen-Hintergründe einbinden (Platzhalter ersetzen, sobald geliefert).
- Gedanken-Agenda-Leiste funktionsfähig machen (toter 404-Verweis auf `js/gedanken.js`).
- Durchspiel-Test ohne Konsolenfehler.

### 2. Szenen-Übergänge / Fading-System (P1)
Wiederverwendbare Übergangs-Bibliothek, pro Szene konfigurierbar (Typ, Dauer, Kurve, Reihenfolge). Benötigt werden mindestens:
- **Unschärfe aus-/einblenden** (Blur-Fade, z. B. Szene 3 „Umschulung").
- **Schwarz aus-/einblenden** (Fade to black / from black, z. B. Szene 4).
- **Zoom herein / heraus** (Keyframe-Zoom auf Bild/Canvas, z. B. Szene 1 Kamera-Zoom-Out).
- Übergänge müssen mit Szenenwechsel, Audio und Choice-Anzeige kombinierbar sein (kein Flackern, keine blockierte Interaktion).
- Konfiguration im Szenen-Manifest, nicht im Code verstreut.

### 3. Flächen-Mapping + Bake (P1)
Grundlage: `notrufzentrale/ARCHITEKTUR.html`.
- **N Regionen pro Szene** statt fix 5 (hinzufügen/entfernen/duplizieren, in Save/Load).
- **Ein Bake-Schritt:** Quelle → Frames/Video → Manifest. Vorgerenderte Assets zur Laufzeit, keine Live-iframes, keine Capture-Schleife.
- **Runtime-Kompositor:** Quads, Blends, Ebenen (Hintergrund → 3D-Charakter → Vordergrund-Cutout), Okklusion über Reihenfolge.
- **Crop-Profile** (PC 16:9 / Phone 9:16).
- Monitor-Sonderfälle (Blinken, Puls, Phasen-Overlays, deterministische Zeit, Seeds) müssen erhalten bleiben.

### 4. Hybrid-Overlay (P1/P2)
- 3D-Charakter als transparente Ebene über 2D-Hintergrund.
- Kamera-Vorgabe: streng horizontal, Körper nicht vollständig sichtbar, keine Lauffläche (siehe `Modeling/INBOX/2026-11-06-Aufgabe-Hybrid-Kamera-Perspektive.md`).
- Vordergrund-Cutout (Alpha) für Okklusion ohne Tiefenpuffer.

### 5. Gedanken-Agenda-Leiste (P2)
Siehe `INBOX/2026-11-05-Aufgabe-Gedanken-Agenda-Anzeige.md`.

## Regeln

- Keine Story-Logik im HTML (`ProjectManagement/HTML-Ink-Schnittstelle.md` §5).
- Keine Änderungen außerhalb von `HTML-Prototype/`. Ausnahmen nur über `ProjectManagement/INBOX/`.
- Ergebnis in der OUTBOX, Status `erledigt`. Nicht selbst archivieren.

## Ergebnis (Definition of Done)

- [ ] Übergangs-Bibliothek mit Blur-, Schwarz- und Zoom-Übergängen, pro Szene konfigurierbar
- [ ] Flächen-Mapping mit N Regionen, Bake-Schritt und Runtime-Kompositor
- [ ] Hybrid-Overlay (transparenter 3D-Charakter über Hintergrund) technisch nachgewiesen
- [ ] Gedanken-Agenda-Leiste funktionsfähig
- [ ] Ein Szenen-Durchlauf ohne Konsolenfehler
- [ ] Bericht in der OUTBOX, Status `erledigt`
