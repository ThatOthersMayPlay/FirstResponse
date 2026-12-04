---
Titel: Notrufzentrale v3 – Ergebnis und Übergabe
Typ: Bericht
Status: erledigt
Priorität: mittel
Auftraggeber: Koordinator
Agent: Modeling-Agent
Erstellt: 2026-12-04
Fälligkeit: –
Abhängigkeiten: Modeling/Notrufzentrale.blend
---

# Bericht – Notrufzentrale v3

## Ergebnis

Die Notrufzentrale liegt als grobe, in sich stimmige Blockout-Basis vor. Sie ist **nicht direkt im Spiel einsetzbar**, kann aber später für bestimmte Szenen herangezogen werden. Alle Objekte benötigen noch einen Detail-Pass.

Details und offene Punkte: siehe `2026-12-04-Info-Notrufzentrale-Detail-Backlog.md`.

## Umgesetzt (letzte Feedback-Runde)

1. **Raumteiler komplett entfernt.**
2. **Wandmonitore:** 3,0 × 1,6 m, Unterkante Z = 0,05 m (bodennah), 0,1 m Abstand zueinander, 3D-Rahmen (0,12 m Tiefe) + Wandhalterungen.
3. **Tischmonitore lückenlos:** Fuß 0,75–0,77 → Arm 0,75–0,90 → Gehäuse 0,90–1,20.
4. **Monitorbogen:** 4 Monitore à 0,5 m, 0,027 m Abstand, Bogen um den Bürostuhl zentriert (Radius 1,15 m, ±40°/±13,5°), Displays zeigen zum Stuhl.
5. **Schreibtisch:** D-Form (gerade Kante zum Stuhl, Halbrund zum Monitorbogen), 2,4 × 1,0 m, T-Fuß-Gestell vollständig unter der Platte.
6. **Stuhl:** Gasfeder, Sitz, Rückenlehne mit L-Bügel, Armlehnen mit Montageplatte + Stütze, 5 Speichen im Zentralstück, Rollen über Stiele an den Speichenenden, Rollen auf dem Boden.
7. **Touchscreen** mit Sockel auf der Platte.
8. **Raum:** 16 × 18 m, Wände bündig am Boden, Decke mit 9 Leuchtpaneelen.

## Verifikation

- Programmatisch: Z-Spans aller Verbindungen überlappen lückenlos; Rollenradius = Speichenende (0,36 m); Monitorbogen-Geometrie geprüft.
- Visuell: Gesamtansicht und Stuhl-/Tischdetail gesichtet.

## Dateien in dieser OUTBOX

| Datei | Inhalt |
|---|---|
| `2026-12-04-Ergebnis-Notrufzentrale-v3.blend` | Handover-Snapshot der Szene (236 Objekte) |
| `2026-12-04-Render-Notrufzentrale-v3.png` | Gesamtansicht, alle 4 Arbeitsplätze |
| `2026-12-04-Render-Notrufzentrale-v3-Stuhl.png` | Detail Stuhl/Tisch/Monitorbogen |
| `2026-12-04-Info-Notrufzentrale-Detail-Backlog.md` | Offene Details, nicht game-ready |

Arbeitsdatei bleibt unter `Modeling/Notrufzentrale.blend`.

## Nächster Schritt

- Detail-Pass gemäß Backlog (Podeste-Drehung, Bevels, Peripherie/Telefone).
- Danach: Regina auf einen Stuhl setzen und belegte Szene rendern.
