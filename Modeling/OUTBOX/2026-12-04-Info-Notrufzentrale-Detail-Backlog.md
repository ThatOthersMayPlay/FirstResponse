---
Titel: Notrufzentrale v3 – Blockout-Basis und Detail-Backlog
Typ: Info
Status: erledigt
Priorität: mittel
Auftraggeber: Koordinator
Agent: Modeling-Agent
Erstellt: 2026-12-04
Fälligkeit: –
Abhängigkeiten: Modeling/Notrufzentrale.blend
---

# Notrufzentrale v3 – Einordnung und offene Details

## Einordnung

`Notrufzentrale.blend` (v3) ist eine **grobe Blockout-Basis**, kein finales Asset.

- **Nicht direkt im Spiel verwenden.**
- Als Basis für spätere Detail-Modellierung und für bestimmte Szenen (z. B. Hintergrund-/Kontextszenen) wiederverwendbar.
- Alle Objekte sind Platzhalter aus Primitiven (Würfel, Zylinder, Kugeln) ohne UVs, Texturen, LODs oder Collider.

## Offene Details (vom Koordinator benannt)

1. **Alle Objekte brauchen einen Detail-Pass.**
   - Modellierung, UV-Layout, Texturen/Materialien, LOD-Stufen, Collider.
2. **Monitor-Podeste/Standfüße sind falsch gedreht.**
   - Die Standfüße und Arme der Tischmonitore sind achsenparallel, während Gehäuse und Display um den Bogenwinkel gedreht sind.
   - Fix: Fuß und Arm mit demselben Z-Winkel wie das Monitor-Gehäuse rotieren.
3. **Alle Möbel sind kantig.**
   - Tischplatte, Stuhlsitz, Rückenlehne, Armauflagen, Monitorrahmen brauchen Abrundungen/Bevels und weichere Übergänge.
4. **Peripherie und Telefone fehlen.**
   - Monitore/Rechner brauchen Peripherie: detaillierte Tastatur, Maus, Headset, Kabelmanagement.
   - Telefone bzw. Funk-/Leitstellenmodule pro Arbeitsplatz ergänzen.

## Weitere Beobachtungen (Vorschlag, noch nicht beauftragt)

- Displays brauchen echte Inhalte (UI-Texturen, Karten, Kennzahlen) statt Einfarbflächen.
- Kabelkanäle, Steckdosenleisten, Dokumentenablage, Getränkehalter als Glaubwürdigkeitsdetails.
- Fußboden (Teppich/Fliesen), Sockelleisten, Beschilderung, Notausgang.
- Stuhl: Polsterung mit Nähten, Profil am Fußkreuz, gebremste Rollen.
- Deckenpaneele als echte Leuchten mit Lichtaustritt definieren.
- Für Spiel-Nutzung: Einzelteile zu Prefabs/Hierarchien bündeln, Polycount reduzieren.

## Technischer Hinweis für die nächste Iteration

Der Skalierungsfehler aus v2 ist behoben: Bei `primitive_cube_add(size=1)` entspricht `scale` der vollen Größe in Metern (nicht der halben). Alle Verbindungsmaße in v3 wurden damit geprüft.

## Verifikation v3

- Programmatisch: Z-Spans aller Verbindungen überlappen lückenlos; Rollenradius = Speichenende (0,36 m); Monitorbogen-Geometrie geprüft.
- Visuell: Gesamtansicht und Stuhl-/Tischdetail gesichtet.

## Ergebnisdateien (OUTBOX)

- `2026-12-04-Ergebnis-Notrufzentrale-v3.blend`
- `2026-12-04-Render-Notrufzentrale-v3.png`
- `2026-12-04-Render-Notrufzentrale-v3-Stuhl.png`

Arbeitsdatei bleibt zusätzlich unter `Modeling/Notrufzentrale.blend` für weitere Iterationen.
