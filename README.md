# Cello-Lern-App

Kindgerechte Cello-Lern-App mit elf extra einfachen Liedern (Auswahl per Dropdown, Start immer „Morgen kommt der Weihnachtsmann“): Golden, Hallelujah, Somewhere Over the Rainbow, Schwanensee (Thema), Kanon in D, Stille Nacht, Es ist ein Ros entsprungen, Ringel, Ringel, Reihe, Hört ihr die Drescher und Bluey (Titellied). Die Noten fallen wie bei Guitar Hero herunter, das Mikrofon prüft die Tonhöhe, und ein Stimmgerät ist eingebaut.

- **Originaltempo und Notenlängen:** Jedes Lied läuft im Tempo des Originals (bzw. der Notenquelle) mit den echten Notenwerten (Punktierungen, Halbe usw.). Pausen sind echte Lücken (im Warte-Modus werden sie übersprungen).
- **Tempo-Regler:** 50 / 60 / 75 / 90 / 100 % vom Originaltempo (Standard 100 %), mit angezeigtem BPM-Wert. Gilt für Rhythmus-Modus und Vorspielen.
- **Haltebalken:** Kurze Töne (höchstens ein Schlag) sind leuchtende Steine. Längere Töne haben einen Balken nach oben, so lang wie der Ton beim aktuellen Tempo. Im Rhythmus-Modus muss der Ton gehalten werden, solange der Balken über die Linie läuft (Balken leuchtet beim Halten, wird beim Loslassen dunkel, Teilpunkte). Im Warte-Modus wartet der Ton an der Linie, und der Balken füllt sich, solange man den Ton hält.
- **Saiten Hoch (D/A) oder Tief (C/G):** Tief spielt das Lied eine Oktave tiefer auf C- und G-Saite (Fingersatz, Notenbild mit Hilfslinien und Tonerkennung folgen). Nur aktiv, wenn alle Töne dann mindestens das tiefe C erreichen; sonst grau mit Hinweis. Standard ist Hoch, die Wahl wird nicht gespeichert.

Einfach `index.html` im Browser öffnen. Das Mikrofon braucht https oder localhost.

Tests: `node check-songs.js index.html` (alle Lieder in beiden Oktaven, Pausen, Fingersätze), `node test-pitch.js`.
