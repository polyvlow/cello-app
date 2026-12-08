# Cello-Lern-App

Kindgerechte Cello-Lern-App mit elf extra einfachen Liedern (Start immer „Morgen kommt der Weihnachtsmann“): Golden, Hallelujah, Somewhere Over the Rainbow, Schwanensee (Thema), Kanon in D, Stille Nacht, Es ist ein Ros entsprungen, Ringel, Ringel, Reihe, Hört ihr die Drescher und Bluey (Titellied). Die Noten kommen wie bei Guitar Hero auf einer Bühne mit Perspektive-Spuren auf dich zu, das Mikrofon prüft die Tonhöhe.

## Redesign (minimal, mobil zuerst)

- **Spielfeld:** fast schwarze Bühne mit leichtem Bokeh/Glitzer, dünne leuchtende Spurlinien, glänzende ovale Steine in Spurfarben (A cyan, D rot, G gelb, C grün; Fingernummer im Stein), neon-violette Trefferleiste mit den vier Zielen A / D / G / C. Oben links **COMBO ×n**, oben rechts **PUNKTE**, darunter nur zwei runde Knöpfe: Menü und Pause.
- **Effekte:** Funken- und Sternenexplosion bei jedem Treffer, Ring-Welle, Glühen und aufsteigende Funken beim Halten, größere Explosion am Ende eines langen Tons, Konfetti am Ende des Liedes. Der Ring um das Ziel zieht sich zusammen und leuchtet stärker, je näher der gespielte Ton am Zielton ist.
- **Menü (Startbildschirm):** große Lied-Kacheln, darunter Saiten Hoch (D/A) | Tief (C/G), „♫ Noten“ (Notensystem im Bassschlüssel oben im Spiel, wird gemerkt), „🔊 Anhören“ und der große „▶ Spielen“-Knopf. Hoch/Tief: Tief ist bei Liedern, die tiefer als C2 gehen würden, deaktiviert. Hoch/Tief wird nicht gespeichert.
- **Warte-Modus (Kern):** Die Bahn fährt bis zur nächsten Note an die Trefferlinie und wartet dort, bis das Kind den richtigen Ton spielt. Danach geht es sofort weiter. Lange Töne (länger als ein notierter Schlag) müssen so lange gehalten werden, wie in den Noten steht (im Originaltempo, 90 %); der Balken leert sich beim Halten. Hält man kurz nicht, pausiert der Balken (kein Neustart). Pausen im Lied sind nur ein kleiner Abstand. Es gibt keinen Tempo-Regler und keinen Rhythmus-Modus mehr. Das Lied läuft so schnell, wie das Kind spielt. Punkte gibt es für richtige Töne und volle Haltezeiten, Langsamkeit wird nicht bestraft (die Combo reißt nur, wenn ein langer Ton länger als ca. 0,35 s losgelassen wird). Gleicher Ton zweimal hintereinander: neu streichen (kurze Lücke oder neuer Bogenstrich nötig).
- **Schnellere Tonerkennung:** Analyse bei jedem Animations-Frame (mindestens alle 8 ms), YIN mit festem Integrationsfenster und frühem Abbruch, Fenster 2048 Samples nur für die tiefen Ziele (unter 100 Hz, C-Saite), sonst 1536. Ein Ton gilt nach 3 übereinstimmenden Frames (ca. 35 ms stabil) als gespielt, einzelne Ausreißer-Frames und kurze Aussetzer (170 ms) beim Halten werden toleriert. Toleranz ±65 Cent beim Anspielen, ±90 Cent beim Halten; Oktavfehler werden zum Zielton korrigiert.
- **Anhören:** spielt das Lied im Originaltempo mit einem einfachen Synth-Ton ab (ohne Wertung).
- **Einmaliges Tutorial** (`localStorage` `cello_tutorial_seen`), Mikrofon wird einmal pro Sitzung angefragt und wiederverwendet.
- **iOS:** `#app` nutzt `height: 100%` (nicht `100vh`), Safe-Areas, kein Scrollen im Spiel, große Touch-Ziele (≥ 48 px), Hoch- und Querformat.
- Das frühere Stimmgerät und der Rhythmus-Modus sind entfallen (alte Version: `index.prev.html`).

Einfach `index.html` im Browser öffnen. Das Mikrofon braucht https oder localhost.

Tests: `node check-songs.js index.html` (alle Lieder in beiden Oktaven, Pausen, Fingersätze), `node test-pitch.js` (YIN, Fenster, Tonerkennungs-Gate).
