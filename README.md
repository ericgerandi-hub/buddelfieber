# Buddelfieber

Ein 3D-Grabungsspiel im Browser. Du hast für einen Euro einen Acker ersteigert und gräbst dich nach unten: Steine, Erze, Edelsteine, Fossilien und Schatzkisten einsammeln, am Laster verkaufen, Upgrades kaufen und ganz unten den Herzkristall finden.

**Spielen:** https://ericgerandi-hub.github.io/buddelfieber/

- Grafik in vier Stufen: „Hoch“ und „Ultra“ nutzen die Grafikkarte (WebGL2: HDR-Licht, Sonnenschatten, Gras im Wind, Himmel mit Wolken, Bloom, SSAO, Sonnenstrahlen); „Niedrig“ und „Mittel“ laufen auch ohne Grafikkarte
- Große Grabfläche: unter dem Acker jede Tiefe, unter der ganzen Wiese ab 4 m Tiefe (ca. 50 × 50 m), mit eigenen Erzen, Kisten und Steinen
- Story: Uropa Konrad hat den Herzkristall unter dem Acker vergraben. Beim neuen Spiel erzählt eine Cutscene mit eigenen Sprachaufnahmen und Untertiteln die Geschichte, Leertaste überspringt
- 10 Seiten aus Uropas Tagebuch liegen in steigender Tiefe im Boden, werden beim Finden vorgelesen und sind im Pausenmenü nachlesbar
- Gefahren: Gasblasen (Lampe flackert in der Nähe, drinnen grüne Luft und Schaden) und Wasseradern (der Gang läuft voll, mit der Leertaste schwimmen, Luft anhalten)
- Mehrspieler: Mitspieler mit Linksklick hauen (Schaden je nach Grabwerkzeug, wer umgehauen wird, wacht oben auf und verliert seinen Rucksack)
- Asphaltstraße vom Laster zum Hügel mit Tunnel (Steinportal, Lampen); der Laster fährt hinein und kommt rückwärts wieder heraus
- Aufträge am Laster: eine Kreidetafel zeigt, welche Funde gebraucht werden; wer sie abgibt, bekommt einen Bonus, der Laster fährt weg und kommt mit einem neuen Auftrag zurück
- Seilwinde: oben aufstellen (R), das Seil hängt senkrecht nach unten und wird länger, wenn du darunter tiefer gräbst; R an der Winde = runterlassen, R unten am Seil = hochziehen. Upgrade „Eimer“ (2–5 Stück): unten E, die Funde fahren hoch in die Eimerkiste
- Fallschaden: tiefe Stürze kosten Leben, ein tödlicher Sturz bringt dich nach oben, der Rucksack ist verloren
- Mehrspieler mit Raum-Code (PeerJS), bis 4 Spieler
- Sounds werden live erzeugt (WebAudio, keine Dateien): Schritte je nach Boden, Springen, Landen, Graben je nach Werkzeug, Funde, Verkauf, Vögel, Wind, Höhlenhall und Tropfen
- Tasten: WASD, Maus, Linksklick halten = graben, Leertaste, Shift = Sprint an/aus, E verkaufen, U Upgrades, R Seilwinde, Q Erzradar, H Hilfe, F Vollbild, T Tutorial überspringen, P Pause
- Eimer bringen Funde in eine Kiste neben der Seilwinde; jeder kann sie dort mit E ausräumen und am Laster verkaufen (auch im Mehrspieler)

- **Emotes (Version 3.7):** Tasten 1 bis 8: Winken, Daumen hoch, Jubeln, Tanzen, Lachen, Wütend, Schau mal, Hilfe. Die Figur bewegt sich, über dem Kopf erscheint ein Emoji. G zeigt die Emote-Leiste.
