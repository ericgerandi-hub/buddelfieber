# Buddelfieber

Ein 3D-Grabungsspiel im Browser. Du hast für einen Euro einen Acker ersteigert und gräbst dich nach unten: Steine, Erze, Edelsteine, Fossilien und Schatzkisten einsammeln, am Laster verkaufen, Upgrades kaufen und ganz unten den Herzkristall finden.

**Spielen:** https://ericgerandi-hub.github.io/buddelfieber/

- Grafik in vier Stufen: „Hoch“ und „Ultra“ nutzen die Grafikkarte (WebGL2: HDR-Licht, Sonnenschatten, Gras im Wind, Himmel mit Wolken, Bloom, SSAO, Sonnenstrahlen); „Niedrig“ und „Mittel“ laufen auch ohne Grafikkarte
- Aufträge am Laster: eine Kreidetafel zeigt, welche Funde gebraucht werden; wer sie abgibt, bekommt einen Bonus, der Laster fährt weg und kommt mit einem neuen Auftrag zurück
- Seilwinde mit echtem Seil: steht oben am Loch, das Seil folgt deinem Grabweg; R zieht dich hoch und lässt dich wieder runter. Upgrade „Eimer“ (2–5 Stück): unten E, die Funde fahren im Eimer hoch in die Eimerkiste, verkauft wird am Laster
- Mehrspieler mit Raum-Code (PeerJS), bis 4 Spieler
- Sounds werden live erzeugt (WebAudio, keine Dateien): Schritte je nach Boden, Springen, Landen, Graben je nach Werkzeug, Funde, Verkauf, Vögel, Wind, Höhlenhall und Tropfen
- Tasten: WASD, Maus, Linksklick halten = graben, Leertaste, Shift = Sprint an/aus, E verkaufen, U Upgrades, R Seilwinde, Q Erzradar, H Hilfe, F Vollbild, T Tutorial überspringen, P Pause
