# MVP-Intro: Szenen 1 bis 4 – Konzeptionsstand

*Dokumentiert durch: Scene-Development-Agent (im Dialog mit dem Bediener)*
*Stand: 2026-12-04*

---

## 1. Übersicht der Szenenfolge (MVP-Einstieg)

Die bisherigen Überlegungen setzen vor den eigentlichen ersten Notruf-Einsatz von Regina eine 4-teilige Einführungssequenz, die Rahmenhandlung, Atmosphäre, Charakter-Hintergrund und die erste spielerische Mechanik (Zeitdruck vs. Emotion/Erinnerung) verbindet:

1. **Szene 1 – Krankenhauszimmer (Kilian):** Rahmenhandlung (Cutscene ohne Interaktion)
2. **Szene 2 – Leitstelle im Betrieb:** Atmosphärischer Übergang (Audio-Collage + Kamerafahrt)
3. **Szene 3 – Umkleide / Spind (Regina, Ego-Perspektive):** Interaktiver Einstieg (Vorbereitung auf Schicht, Blick aufs Handy, Erinnerungs-Optionen unter Zeitdruck)
4. **Szene 4 – Tiefe Erinnerung (RTW & Feuer) & Wecker-Unterbrechung:** Emotionaler Kern / Trauma-Rückblende mit „Snooze"-Entscheidung und Rückkehr zum Spind

---

## 2. Festgelegte Punkte (vom Bediener bestätigt)

### Szene 1: Krankenhauszimmer (Cutscene)
- **Visueller Ablauf:**
  - Ein Krankenhauszimmer. Kilians Gesicht ist zunächst von der linken Seite im Bild zu sehen.
  - Er sitzt auf einem Stuhl und schaut etwas gebückt vor sich auf den Boden ins Leere.
  - **Kamera-Fahrt (Zoom-Out):** Die Kamera zoomt von seinem Gesicht heraus, zeigt zunächst das Fenster und das trübe Wetter draußen (ggf. animierter Regen) und gibt danach den Blick darauf frei, dass hinter ihm ein Krankenbett steht.
  - **Wichtig (Cliffhanger & Multiple Endings):** Der Spieler sieht **nicht**, wer im Krankenbett liegt. Dadurch bleiben multiple Enden für den späteren Spielverlauf offen.
- **Audio / Gesprochener Monolog (Kilian):**
  > „Überwindung, dazu fallen mir ein paar wunderbare Gedanken aus der Bibel ein. Ich könnte eine Predigt darüber schreiben. Das kann ich ziemlich gut. Ich werde schließlich auch dafür bezahlt. Aber die Wahrheit ist, dass es mir unglaublich schwer fällt, mich zu manchen Dingen zu überwinden. Das hat mir Viktor klar und deutlich vor Augen geführt *[lacht verhalten]*. Ich vermute, dass ihm in den letzten Stunden nicht viel anders ergangen ist, nur *[Denk-Pause]* ... *[nachdenklich]* anders..."
- **Dramaturgische Einbettung:**
  - Im späteren Gesamtspiel wird voraussichtlich noch ca. 2-mal zu dieser Krankenhausszene zurückgekehrt, **im MVP jedoch vorerst nicht** (dient im MVP als reiner Opener/Rahmen).
- **Technischer Hinweis (HTML-Prototyp):**
  - Das Herauszoomen der Kamera ist im HTML-Prototyp noch nicht enthalten und muss als Anforderung über die OUTBOX an den HTML-Prototyp-Agenten übergeben werden.

---

### Szene 2: Übergang in die Leitstelle (Cutscene)
- **Funktion:** Zeigt dem Spieler unmittelbar, wo wir uns befinden, und erzeugt eine ernsthafte, spannende Atmosphäre: Man wird akustisch mitten in einen laufenden Notfall hineingezogen und taucht dann wieder heraus in Reginas Arbeitsalltag. Der gehörte Notruf hat **keine spielerische Relevanz** für den weiteren Verlauf.
- **Audio-Ablauf:**
  - Start auf **schwarzem Bildschirm**.
  - Professionelle Männerstimme (Kollege in der Leitstelle): *„Notruf, Rettungsdienst und Feuerwehr. Wo ist der Notfall?"*
  - Anruferin/Anrufer: *„Wir sind hier unterwegs beim Spazieren. Können Sie mich orten?"*
  - Disponent: *„Ja, die GPS-Ortung läuft. Um welchen Notfall handelt es sich?"*
  - Anruferin/Anrufer: *„Meine Nachbarin, sie bekommt plötzlich ganz schlecht Luft. Was können wir denn machen?"*
  - Disponent: *„Ich habe einen Rettungsdienst zu Ihnen geschickt. Ist Ihre Nachbarin ansprechbar?..."*
  - Das Gespräch blendet in den Hintergrund aus und vermischt sich mit Funksprüchen.
- **Visueller Ablauf:**
  - Die Kamera entfernt sich vom Schreibtisch (des Kollegen).
  - Regina läuft im Vordergrund vorbei (in 3D bzw. entsprechender Darstellung), man hört ihre Schritte.

---

### Szene 3: Am Spind – Umkleide (Interaktiv)
- **Perspektive:** Direkter Anschluss an Szene 2. Wechsel in die **Ego-Perspektive von Regina**, die ihren Spind öffnet.
- **UI-Einführung:**
  - Die **Agenda-UI** wird aktualisiert mit der Anweisung: **„Behalte die Zeit im Auge!"**
  - Eine **ablaufende Uhr / Zeitanzeige** (mit realem zeitlichen Bezug zum später klingelnden Handy-Wecker für ihren Schichtbeginn) macht Zeit als Ressource sichtbar.
- **Basis-Handlungen am Spind:**
  - *„Uniform anziehen."*
  - *„Persönliche Gegenstände ablegen."*
  - *„Handy ablegen."* → Öffnet den Handlungsstrang auf dem Smartphone.
- **Handlungsstrang „Handy ablegen":**
  - Kamera (Reginas Kopf) neigt sich leicht nach unten auf das Handy in ihrer Hand.
  - Auf dem Display ist eine vom Betriebssystem automatisch anhand des Datums generierte Foto-Erinnerung zu sehen: **„Erinnerung vor drei Jahren"** – ein Bild von **Regina und Viktor beim Rettungsdienst**.
  - Drei Optionen erscheinen am Handy:
    1. **„Viktor":** Kurzer innerer/gesprochener Monolog von Regina:
       > *„Das war schon immer ein Abenteuer mit Viktor [lacht sentimental]. Ein bisschen vermisse ich ihn schon. [Seufzen]"*
    2. **„Umschulung":** Das Bild verschwimmt (als ob Regina verträumt in die Ferne starrt). Ein Erinnerungs-Dialog mit Viktor ist zu hören:
       > **Regina** *[reserviert, leicht bedrückt]*: „Ich werde wechseln, zur Leitstelle. Am Samstag ist die letzte Schulung." *[Pause]*
       > **Viktor** *[verwundert, reserviert]*: „Verstehe."
    3. **„Erinnerung":** Leitet den Szenenwechsel in Szene 4 ein.

---

### Szene 4: Tiefe Erinnerung & Wecker-Konflikt (Interaktiv / Audio-Szene)
- **Teil 1 – RTW-Erinnerung:**
  - Das bereits verschwommene Szenenbild blendet komplett zu einem **schwarzen Bildschirm** aus (signalisiert, dass Regina noch tiefer in ihre Erinnerung versinkt).
  - **Audio-Szene:** Sirene im Hintergrund. Viktor sitzt auf dem Beifahrersitz (Regina fährt den RTW):
    > **Viktor:** „Nicht schlecht. Aber es geht noch ein bisschen schneller, oder?"
    > **Regina:** „Hey. Willst du etwa da hinten liegen?"
    > **Viktor:** „Warum nicht? Bei deinem Fahrstil könnte ich auf jeden Fall ein Nickerchen machen."
    > *[Türen öffnen sich und werden zugeschlagen]*
- **Unterbrechung 1 – Der Wecker & die „Snooze"-Wahl:**
  - Die Erinnerung wird unterbrochen: Reginas Handy wird eingeblendet (ihr gestellter Wecker/Timer für den pünktlichen Schichtbeginn klingelt).
  - Da der Spieler zuvor in der Agenda die Warnung *„Behalte die Zeit im Auge!"* erhalten hat und sieht, wie wenig Zeit durch das Betrachten der Optionen übrig ist, entsteht ein spürbares Dilemma (*„Frosch im Hals"*): Drückt man trotzdem auf **„Snooze"** (Handlungsoption als Button), um der Erinnerung weiter nachzuhängen?
- **Teil 2 – Feuer-Erinnerung & Entschluss:**
  - Ein Feuer ist zu hören.
    > **Viktor** *[ernst, ermutigend]*: „Du hast alles gegeben, Regina. Es war einfach nicht mehr drin."
    > **Regina** *[wiederholt flüsternd]*: „Ich habe nicht alles gegeben."
  - Ab hier werden die Hintergrundgeräusche (Feuer) ausgeblendet, während Reginas Stimme gleich nah/hörbar bleibt:
    > **Regina:** „...[sehr leise] Nicht [normal geflüstert] alles gegeben."
    > **Regina** *[klar und deutlich hörbar, entschieden, aber noch geflüstert]*: „Alles geben!"
- **Rückkehr in die Realität (Spind):**
  - Das Schwarz verschwindet, das verschwommene Bild des Spinds wird wieder eingeblendet und klart zur interaktiven Szene auf.
  - Der Wecker klingelt erneut. Regina schaltet schnell den Flugmodus ein, legt das Handy in den Spind und schließt ihn.

---

## 3. Offene Fragen, Mechanik-Feinschliff & mögliche Erweiterungen

### A. Design der Entscheidungen in Szene 3 & 4 (Keine „hohlen" Zwischenentscheidungen)
*Anforderung:* Berücksichtigung von **Choice & Consequence**, **Uncertainty & Predictability**, **Variety & Coherence** und **Satisfaction**. Jede Wahl muss Gewicht haben; auch das **Nicht-Treffen** oder **Hinauszögern** einer Entscheidung braucht eine spürbare Folge.

1. **Wie funktioniert die ablaufende Uhr am Spind genau?**
   - **Variante A (Echtzeit-Timer):** Die Uhr läuft tatsächlich in Sekunden ab. Wer lange zögert oder alle Erinnerungs-Optionen (`Viktor`, `Umschulung`) anhört, sieht live, wie der Countdown vor dem Wecker schmilzt.
   - **Variante B (Aktion = Zeitkosten / Runden-Uhr):** Jede geklickte Option am Spind/Handy kostet z. B. 1 Minute auf der Uhr (predictable). Wenn man sich erst `Viktor` und `Umschulung` anschaut, rückt die Uhr bedrohlich nah an den Schichtbeginn heran, noch bevor man auf `Erinnerung` klickt.
   - *Offene Frage:* Welche Variante passt besser zum Spielgefühl (und zum HTML-Prototyp)? (Oder eine Kombination: Runden-Uhr für Aktionen + der Wecker klingelt nach einer festen Anzahl von Beats?)
2. **Was sind die Alternativen zu „Snooze" (Unterbrechung in Szene 4)?**
   - Wenn beim ersten Klingeln des Weckers **nur** ein `Snooze`-Button da wäre, wäre es keine echte Entscheidung (Choice).
   - **Mögliche Gegen-Option:** Neben `Snooze (Erinnerung zulassen)` gibt es sofort `Wecker ausschalten / Flugmodus & Spind schließen (Pflicht zuerst)`.
   - **Konsequenz-Design dieses Dilemmas:**
     - **Wählt der Spieler `Pflicht zuerst` (Abbruch vor dem Feuer-Flashback):** Regina ist pünktlich und kontrolliert an ihrem Platz (Stärkung ihrer „Professionellen Fassade" / Struktur), **aber** sie hat den emotionalen Leitsatz *„Alles geben!"* nicht durchlebt (ihre emotionale Barriere bleibt hoch; ggf. fehlt ihr später im Gespräch mit Stefania eine empathische Option oder innere Entschlossenheit).
     - **Wählt der Spieler `Snooze` (Feuer-Flashback durchleben):** Sie fasst den tiefen Entschluss *„Alles geben!"* (schaltet innere Entschlossenheit/Empathie-Ressource frei), **aber** sie opfert ihre Pünktlichkeit/Kontrolle und startet gehetzt in die Schicht.
3. **Was passiert bei den ersten Spind-Aktionen (`Uniform anziehen`, `Persönliche Gegenstände ablegen`, `Handy ablegen`)?**
   - Damit auch diese 3 Buttons am Anfang keine reinen Pflicht-Klicks ohne Bedeutung sind:
   - *Idee 1:* Wenn man sofort `Handy ablegen` wählt, **bevor** man die Uniform angezogen hat, ertönt der Wecker am Ende von Szene 4, während Regina noch nicht einmal umgezogen ist → noch höherer Zeitdruck!
   - *Idee 2:* `Uniform anziehen` und `Persönliche Gegenstände ablegen` laufen automatisch während des Öffnens ab (oder sind Teil eines einzigen Einstiegs), sodass die **erste echte Spieler-Entscheidung** sofort am Handy beginnt.
4. **Was passiert, wenn der Spieler sich der Entscheidung am Handy gar nicht stellt?**
   - Wenn der Spieler beim Blick aufs Handy (`Viktor` / `Umschulung` / `Erinnerung`) zu lange nichts tut oder das Handy direkt weglegt, ohne in die Erinnerung zu gehen: Klingelt der Wecker dann von selbst und reißt sie aus den Gedanken?

---

### B. Spürbare Konsequenz der Verspätung / Reginas innerer Konflikt
- **Vorschlag / Erweiterung (vom Bediener positiv aufgenommen):**
  - Wenn Regina durch das Verweilen in den Erinnerungen bzw. durch `Snooze` Zeit verliert und nach dem zweiten Wecker-Klingeln noch einmal auf die Uhr blickt, reagiert sie hörbar gestresst:
    > *„Ach, ich hasse es, auf den letzten Drücker zur Arbeit zu kommen!"* – und **knallt die Spindtür laut zu**.
  - **Mehrwert für Charakter & Kohärenz:** Das macht Reginas Kernkonflikt (*Struktur/Korrektheit/Kontrolle vs. eigene Emotionen/Trauma*) direkt körperlich und akustisch erlebbar, noch bevor sie das erste Wort am Notruf-Headset spricht.
- **Folgewirkung für die nächste Szene (Am Leitstellen-Platz / Notruf):**
  - *Offene Frage:* Wie wirkt sich das Zuspätkommen in der unmittelbar folgenden Szene am Schreibtisch aus? (z. B. erhöhter Startwert für `pressure` / Stress; ein kurzer Kommentar eines Kollegen; oder der erste Notruf klingelt bereits, noch während sie sich das Headset aufsetzt?)

---

### C. Dauerhaftes UI-Element „Uhr" bei Regina
- **Überlegung:** Die Uhr als **dauerhaftes Element** im UI zu etablieren, wann immer man Regina spielt.
- **Frage zur Ausgestaltung:** Soll die Uhr in Reginas späteren Leitstellen-Szenen ebenfalls sichtbar weiterlaufen (z. B. als Schicht-Uhr / Einsatz-Timer, der zeigt, wie viele Minuten seit Notruf-Eingang vergangen sind)? Das würde das Thema *„Zeit im Auge behalten"* nahtlos vom Spind in die Notruf-Koordination übertragen.

---

### D. Übergaben & Auswirkungen auf andere Bereiche (Vormerkung)
Sobald wir das Konzept für Szenen 1–4 festgezurrt haben, ergeben sich folgende Übergaben (über Koordinator / OUTBOX):
1. **An `HTML-Prototype/`:**
   - Kamera-Zoom-Out-Effekt (bzw. Keyframe-Zoom auf Canvas/Bild) für Szene 1 (und ggf. Szene 2).
   - Darstellung von Unschärfe (Blur-Effekt für Szene 3 „Umschulung") und Überblendung zu Schwarzbild (Szene 4).
   - Dauerhaftes Uhr-UI-Element + Agenda-UI (*„Behalte die Zeit im Auge!"*).
2. **An `Character-Development/` & `ProjectManagement/Wiki/`:**
   - Ergänzung von Reginas Backstory: Vor 3 Jahren noch aktiv mit Viktor auf dem RTW gefahren → traumatischer Feuer-Einsatz (*„Ich habe nicht alles gegeben"*) → Umschulung zur Leitstelle (*„Am Samstag ist die letzte Schulung"*).
3. **An `Spielmechanik/` & `Story-Development/`:**
   - Einpassung von Szene 3/4 als „Prolog/Onboarding-Loop" vor dem eigentlichen Notruf-Einsatz (Choice & Consequence zwischen Pünktlichkeit/Ruhe und emotionaler Verarbeitung/Entschluss *„Alles geben!"*).
