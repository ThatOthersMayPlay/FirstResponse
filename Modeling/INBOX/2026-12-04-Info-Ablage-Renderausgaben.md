---
Titel: Info – Renderausgaben nur im eigenen Ordner ablegen
Typ: Info
Status: offen
Priorität: mittel
Auftraggeber: Koordinator
Agent: Modeling-Agent
Erstellt: 2026-12-04
Abhängigkeiten: Modeling/BRIEFING.md
---

## Information

Renderausgaben wurden zuletzt in `Bilderzeugung/Trainingsdaten/Regina_3D/` abgelegt. Das ist der falsche Ort: Der Ordner ist der Regina-Datensatz des Bildererzeugungs-Bereichs, kein allgemeiner Render-Ablageort.

## Verbindliche Ablage

| Inhalt | Ort |
|---|---|
| Arbeitsdateien (`.blend`, Zwischenstände) | außerhalb des Repos bzw. `Modeling/` (nicht committen) |
| Renderausgaben, Tests, Iterationen | `Modeling/Renders/<Thema>/` (lokal, nicht committen) |
| Finale Ergebnisse eines Auftrags | `Modeling/OUTBOX/` (mit Bericht) |
| Referenzbilder anderer Bereiche | nur lesen, **nicht** hineinschreiben |

## Regeln

1. **Nichts nach `Bilderzeugung/` schreiben.** Dieser Bereich gehört dem Bildererzeugungs-Agenten.
2. **Nichts nach `unity/` schreiben.**
3. Render-Iterationen und Testbilder bleiben in `Modeling/Renders/` und werden nicht committet.
4. Nur finale, im Bericht referenzierte Renders kommen in die OUTBOX.
5. Dateinamen mit Thema und Datum, z. B. `2026-12-04-Notrufzentrale-v3.png`.

*Erstellt: 2026-12-04 – Koordinator*
