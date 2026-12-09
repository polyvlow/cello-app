# Cello-Lern-App

Kindgerechte Cello-Lern-App mit elf extra einfachen Liedern (Start immer „Morgen kommt der Weihnachtsmann“): Golden, Hallelujah, Somewhere Over the Rainbow, Schwanensee (Thema), Kanon in D, Stille Nacht, Es ist ein Ros entsprungen, Ringel, Ringel, Reihe, Hört ihr die Drescher und Bluey (Titellied). Die Noten kommen wie bei Guitar Hero auf einer Bühne mit Perspektive-Spuren auf dich zu, das Mikrofon prüft die Tonhöhe.

## Redesign (minimal, mobil zuerst)

- **Spielfeld:** fast schwarze Bühne mit leichtem Bokeh/Glitzer, dünne leuchtende Spurlinien, glänzende ovale Steine in Spurfarben (A cyan, D rot, G gelb, C grün; Fingernummer im Stein), neon-violette Trefferleiste mit den vier Zielen A / D / G / C. Oben links **COMBO ×n**, oben rechts **PUNKTE**, darunter nur zwei runde Knöpfe: Menü und Pause.
- **Effekte:** Funken- und Sternenexplosion bei jedem Treffer, Ring-Welle, Glühen und aufsteigende Funken beim Halten, größere Explosion am Ende eines langen Tons, Konfetti am Ende des Liedes. Der Ring um das Ziel zieht sich zusammen und leuchtet stärker, je näher der gespielte Ton am Zielton ist.
- **Menü (Startbildschirm):** große Lied-Kacheln, darunter Saiten Hoch (D/A) | Tief (C/G), „♫ Noten“ (Notensystem im Bassschlüssel oben im Spiel, wird gemerkt), „🔊 Anhören“ und der große „▶ Spielen“-Knopf. Hoch/Tief: Tief ist bei Liedern, die tiefer als C2 gehen würden, deaktiviert. Hoch/Tief wird nicht gespeichert.
- **Warte-Modus (Kern):** Die Bahn fährt bis zur nächsten Note an die Trefferlinie und wartet dort, bis das Kind den richtigen Ton spielt. Danach geht es sofort weiter. Lange Töne (länger als ein notierter Schlag) müssen so lange gehalten werden, wie in den Noten steht (im Originaltempo, 90 %); der Balken leert sich beim Halten. Hält man kurz nicht, pausiert der Balken (kein Neustart). Pausen im Lied sind nur ein kleiner Abstand. Es gibt keinen Tempo-Regler und keinen Rhythmus-Modus mehr. Das Lied läuft so schnell, wie das Kind spielt. Punkte gibt es für richtige Töne und volle Haltezeiten, Langsamkeit wird nicht bestraft (die Combo reißt nur, wenn ein langer Ton länger als ca. 0,35 s losgelassen wird). Gleicher Ton zweimal hintereinander: neu streichen (kurze Lücke oder neuer Bogenstrich nötig).
- **Strengere Tonerkennung:** Alle Werte stehen oben im Erkennungscode in `DET` und `GATE`.
  - Adaptives Lautstärke-Gate: Der Rauschpegel wird gelernt (schnell nach unten, sehr langsam nach oben, nie während des Spielens). Der Ton muss mindestens 12 dB darüber liegen, mindestens RMS 0.004.
  - Strengeres YIN: Dip-Schwelle 0.10, Mindest-Konfidenz 0.70, Fallback 0.30.
  - Toleranz ±35 Cent beim Anspielen, ±50 Cent beim Halten.
  - 6 übereinstimmende Frames und mindestens 80 ms stabil, dann gilt der Ton als gespielt.
  - Kein Oktav-Snapping mehr: falsche Oktaven zählen nicht. Die YIN-Oktavfehler-Korrektur bleibt, damit ein echtes C2 mit schwachen Grundton nicht als C3 gemeldet wird.
  - Gleicher Ton zweimal hintereinander braucht weiterhin einen neuen Strich.
- **Neustart:** runder ↻-Knopf neben Pause (und „↻ Neustart“ in der Pause). Startet dasselbe Lied mit denselben Einstellungen von vorn, Punkte und Combo auf 0, Mikrofon wird weiterverwendet.
- **Ohne weiße Ränder:** Steine und Ziele sind glänzende Farbe mit weichem gleichfarbigem Schein. Die Spurlinien sind dezent violett getönt. Die Saitennamen A/D/G/C werden zuletzt gezeichnet und bleiben immer sichtbar, auch wenn ein Stein auf dem Ziel liegt.
- **Anhören:** spielt das Lied im Originaltempo mit einem einfachen Synth-Ton ab (ohne Wertung).
- **Einmaliges Tutorial** (`localStorage` `cello_tutorial_seen`), Mikrofon wird einmal pro Sitzung angefragt und wiederverwendet.
- **iOS:** `#app` nutzt `height: 100%` (nicht `100vh`), Safe-Areas, kein Scrollen im Spiel, große Touch-Ziele (≥ 48 px), Hoch- und Querformat.
- Das frühere Stimmgerät und der Rhythmus-Modus sind entfallen (alte Version: `index.prev.html`).

Einfach `index.html` im Browser öffnen. Das Mikrofon braucht https oder localhost.

Tests: `node check-songs.js index.html` (alle Lieder in beiden Oktaven, Pausen, Fingersätze), `node test-pitch.js` (YIN, Fenster, Tonerkennungs-Gate).

## Ruhiger Stil und getrennte Reihen (9. Dez.)

- **Zwei getrennte Reihen unten:** Die Trefferlinie (wo die Noten im Warte-Modus stehen bleiben) liegt eine Reihe über der Reihe mit den Saitennamen A / D / G / C. Die Saitennamen stehen ganz unten in eigenen Feldern. Unterhalb der Trefferlinie wird nichts gezeichnet, und eine gespielte Note löst sich auf der Trefferlinie auf (ca. 0,3 s ausblenden und leicht schrumpfen). So sind Griffe und Saitennamen immer beide sichtbar.
- **Ruhiger Look:** Hintergrund im ruhigen Navy der früheren Version, leicht getönte Spuren in den Spurfarben, dünne Trefferlinie mit farbigen Markierungen je Spur. Keine Neon-Leisten, kein Bokeh/Glitzer, keine Sternen-Explosionen und kein Konfetti; bei einem Treffer nur ein paar kleine Punkte. Combo/Punkte und die runden Knöpfe sind schlichte, dezente Flächen ohne Leuchten.
- Menü, Warte-Modus, Neustart und die Erkennung (DET/GATE) sind unverändert.
