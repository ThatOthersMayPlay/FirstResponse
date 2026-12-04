---
Titel: Kilian – Schuhe versäubert, Grundlinie angepasst, Mesh bereinigt
Typ: Bericht
Status: erledigt
Priorität: mittel
Auftraggeber: Koordinator
Agent: Modeling-Agent
Erstellt: 2026-12-04
Fälligkeit: –
Abhängigkeiten: Modeling/Kilian_Fuesse_noch_nicht_gefixt.blend
---

# Kilian – Schuhe versäubert, Grundlinie angepasst, Mesh bereinigt

## Ausgangslage

`Kilian_Fuesse_noch_nicht_gefixt.blend` enthielt den Charakter nach dem Abschneiden des Sockels. Die Schuhunterseiten waren offen (hohle Schuhe) und hatten einen ausgefransten, weißlichen Rest des Sockels am unteren Rand. Zusätzlich stand Kilian 15,35 cm höher als die übrigen Basen und das Mesh hatte Scan-Artefakte (offene Kanten, Non-Manifold-Kanten).

## Durchgeführt

### 1. Schuhunterseiten

1. **Sauberer Schnitt** bei Welt-Z = −0,7965 m (knapp oberhalb der Sockelreste, die bis Z = −0,798 reichten). Alles darunter wurde entfernt.
2. **Löcher geschlossen:** Beide Schuhöffnungen mit je einer Kappe gefüllt, trianguliert (669 Dreiecke).
3. **Sohlenmaterial** `Kilian_Sohle` (dunkles Gummi, rau) auf die Kappen – kein verzerrtes Schuh-Textur-Sampling.
4. **Flat-Shading** auf den Sohlenflächen, Normals neu berechnet.

### 2. Grundlinie

- Das gesamte Mesh um **−0,1535 m** in Z verschoben.
- Unterkante jetzt **Z = −0,9500 m** – identisch mit Lukas, Milon, Norman, Viktor (Stefania: −0,9422 m).
- Objekt-Transform bleibt sauber: Location (0,0,0), Rotation 0, Scale 1.

### 3. Mesh-Bereinigung

| Schritt | Offene Kanten | Non-Manifold | Nullflächen |
|---|---|---|---|
| Ausgangszustand | 38 | 66 | 0 |
| Duplikat-Flächen entfernt | 38 | 66 | 0 |
| Schweißen (2–6 mm, gezielt) | 0 | 0 | 0 |
| Finale Kontrolle | **0** | **0** | **0** |

- Geschweißt wurde nur an den Problemstellen (Hände/Finger, Gürtel/Bund), nicht global.
- Keine sichtbaren Schäden: Hände, Gürtel, Füße und Ganzkörper visuell geprüft.

## Ergebnis

- **Wasserdichtes Mesh:** 95.453 Vertices, 190.584 Dreiecke, 0 offene Kanten, 0 Non-Manifold-Kanten, 0 Nullflächen.
- **Welt-Z:** −0,95000 .. 0,79472.
- **Materialien:** `Material_0` (Original-Textur) + `Kilian_Sohle` (Sohlenkappen).
- **Origin:** (0,0,0), keine Modifier, keine Shape Keys, keine Vertex Groups (reines Statik-Mesh).

## Wichtiger Hinweis zur Körpergröße

Kilian ist mit dieser Grundlinie **1,745 m** groß (Kopfoberkante Z = 0,7947). Die anderen Basen sind ca. **1,90 m** groß. Grund: Kilians Scan-Füße standen auf einem Sockel, dessen Oberkante bei ca. Z = −0,78 m lag – seine Körperhöhe im Scan ist also tatsächlich geringer.

- Für eine reine Szenen-Platzierung ist die gemeinsame Grundlinie ausreichend.
- Falls Kilian **exakt dieselbe Körpergröße** wie die anderen haben soll: uniform um Faktor **1,088** skalieren (nur auf Wunsch, nicht automatisch gemacht).

## Dateien (OUTBOX)

| Datei | Inhalt |
|---|---|
| `2026-12-04-Ergebnis-Kilian-Base.blend` | Finales, bereinigtes und ausgerichtetes Mesh |
| `2026-12-04-Render-Kilian-Ganzkoerper.png` | Ganzkörper frontal |
| `2026-12-04-Render-Kilian-Ganzkoerper-3Viertel.png` | Ganzkörper 3/4-Ansicht |
| `2026-12-04-Render-Kilian-Hand-Links.png` | Hand-Detail (ehemalige Non-Manifold-Stelle) |
| `2026-12-04-Render-Kilian-Hand-Rechts.png` | Hand-Detail (ehemalige Non-Manifold-Stelle) |
| `2026-12-04-Render-Kilian-Guertel.png` | Gürtel/Bund-Detail (ehemalige Non-Manifold-Stelle) |
| `2026-12-04-Render-Kilian-Fuesse.png` | Füße mit geschlossenen Sohlen |
| `2026-12-04-Render-Kilian-Fuesse-Detail.png` | Sohlen-Nahaufnahme |
| `2026-12-04-Render-Kilian-Fuesse-Unterseite.png` | Sohlen von unten |

## Arbeitsdateien

- `Modeling/Kilian_Base.blend` – finaler Stand (identisch mit OUTBOX-Datei)
- `Modeling/Kilian_Fuesse_gefixt.blend` – Zwischenstand (nur Schuhfix, noch nicht ausgerichtet/bereinigt)
- `Modeling/Kilian_Fuesse_noch_nicht_gefixt.blend` – Original unverändert
- `Modeling/ARCHIV/Kilian_Base.blend` – alte Version mit Sockel, unverändert
