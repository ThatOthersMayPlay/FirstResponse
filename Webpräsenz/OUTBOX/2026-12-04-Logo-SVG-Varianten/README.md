# Logo-Varianten – SVG

**Erstellt:** 2026-12-05 · Koordinator
**Status:** Entwurf, Auswahl offen

Vier Logo-Konzepte für First Response, als Vektor. Kein Bildgenerator, keine Schrift im Bild.

## Dateien

| Datei | Zweck |
|---|---|
| `logo-a-puls-kreuz.svg` | Variante A für dunklen Grund |
| `logo-a-puls-kreuz-mono.svg` | Variante A einfarbig hell (dunkler Grund) |
| `logo-a-puls-kreuz-mono-dark.svg` | Variante A einfarbig dunkel (heller Grund) |
| `logo-b-schild-puls.svg` | Variante B, funktioniert auf hellem und dunklem Grund |
| `logo-c-signal.svg` | Variante C für dunklen Grund |
| `logo-c-signal-lightbg.svg` | Variante C für hellen Grund |
| `logo-d-balken-kreuz.svg` | Variante D für dunklen Grund |
| `logo-d-balken-kreuz-lightbg.svg` | Variante D für hellen Grund |
| `preview.html` | Übersicht: alle Varianten, beide Hintergründe, 120/40/24 px |

## Konzepte

**A – Puls-Kreuz (Empfehlung).** Ein Kreuz aus zwei Achsen; in die waagerechte Achse ist ein Herzschlag geschnitten. Erste Hilfe und der Moment, in dem es zählt, in einem Zeichen. Der Schnitt ist eine echte Aussparung, kein aufgelegter Strich – dadurch funktioniert es auf jedem Untergrund.

**B – Schild mit Puls (Empfehlung).** Ein geometrisches Schild als Gestaltungselement, kein Wappen, keine Heraldik. Der Puls ist ausgespart. Robust, ruhig, sehr gut klein lesbar; braucht keine Zweitfassung.

**C – Signal (Alternative).** Drei Wellen gehen von einem Kreuz aus: ein Notruf verlässt die Leitstelle. Stark auf dunklem Grund, bei 24 px werden die Wellen dünn.

**D – Balken-Kreuz (Alternative).** Zwei Balken, zwei Farben. Die ruhigste und robusteste Variante, aber am wenigsten eigenständig.

## Farben

| Rolle | Wert |
|---|---|
| Akzent | `#e5484d` |
| Hell | `#e6edf3` |
| Dunkel | `#0d1117` |

## Technik

- `viewBox="0 0 512 512"`, quadratisch, transparenter Hintergrund.
- Reines SVG, keine eingebetteten Rasterbilder, keine Schriften.
- Skaliert verlustfrei; geprüft bis 24 px.
- Für helle Hintergründe die `-lightbg`-Fassung bzw. `mono-dark` verwenden.

## Empfehlung

**A als Primärmarke**, `mono` als Fallback für Favicon und einfarbige Anwendungen.
**B** als Alternative, falls das Zeichen ruhiger und „behördlicher" wirken soll.

## Nächste Schritte

1. Auswahl durch den Koordinator.
2. Favicon-Satz erzeugen (16/32/180 px) und in `Webpräsenz/public/` einbinden.
3. OG-/Social-Bild mit Logo und Schriftzug als Text (nicht im Logo).
4. Blender-Datei bleibt separat als 3D-/Hero-Variante für die Website.
