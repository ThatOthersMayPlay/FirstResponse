---
Titel: Fortschrittsseite lebendig halten + SVG-Logo einbinden
Typ: Aufgabe
Status: offen
Priorität: mittel
Auftraggeber: Koordinator
Agent: Webpräsenz-Agent
Erstellt: 2026-12-04
Fälligkeit: 2026-12-18
Abhängigkeiten: Webpräsenz/public/fortschritt.html; Webpräsenz/OUTBOX/2026-12-04-Logo-SVG-Varianten/
---

## Ziel

Die Webpräsenz soll Fortschritt sichtbar machen: knapp, konkret und lebendig. Der Koordinator hat die Fortschrittsseite als Ausgangsfassung überarbeitet; die Pflege und Ausführung auf der Website liegt beim Webpräsenz-Agenten.

## 1. Fortschrittsseite pflegen

Ausgangspunkt: `Webpräsenz/public/fortschritt.html` (Stand Dezember 2026).

Vorgaben:
- **Kurz halten.** Vier bis fünf Blöcke, keine Romane.
- **Konkret statt allgemein.** Was gerade entsteht, nicht was irgendwann kommt.
- **Kein Release-Datum, keine Versprechen.** Zwischenstände dürfen sich ändern.
- **Neugier erzeugen:** Andeuten, nicht ausplaudern (keine Spoiler zu Szenen oder Enden).
- **Aktualisieren bei Meilensteinen** (z. B. erste spielbare Szene, neue Figur, Vertonung).
- **Palette und Stil** der Startseite beibehalten (`#0d1117`, `#e6edf3`, `#e5484d`).

## 2. SVG-Logo einbinden

Der Koordinator hat fünf SVG-Varianten geliefert:
`Webpräsenz/OUTBOX/2026-12-04-Logo-SVG-Varianten/`

- Varianten und Konzepte: siehe `README.md` im selben Ordner.
- Nach Auswahl durch den Koordinator: Logo in Header, Favicon und ggf. OG-Image einbinden.
- **Keine Schrift im Logo.** Der Schriftzug „First Response" bleibt Text der Seite.
- Logo muss auf dunklem Hintergrund (`#0d1117`) und klein (24 px) lesbar bleiben.

## Regeln

- Nur `Webpräsenz/public/` ändern.
- Keine erfundenen Fakten über das Spiel.
- Keine Änderungen an anderen Bereichen; Bedarf über `ProjectManagement/INBOX/` melden.
- Ergebnis in der OUTBOX, Status `erledigt`. Nicht selbst archivieren.

## Ergebnis (Definition of Done)

- [ ] Fortschrittsseite entspricht den Vorgaben (kurz, konkret, lebendig)
- [ ] Logo-Variante nach Koordinator-Auswahl eingebunden (Header, Favicon)
- [ ] Darstellung auf Desktop und Mobil geprüft
- [ ] Bericht in der OUTBOX, Status `erledigt`
