# Buddelfieber – Notizen für Claude

Browser-Grabungsspiel (eigene Variante von „A Game About Digging A Hole“). Alles in **einer Datei**: `index.html` (HTML, CSS, JS, keine Bibliothek außer PeerJS für den Mehrspieler).
Der Nutzer spricht Deutsch; alles, was er sieht, auf Deutsch. Er hat inzwischen eine Grafikkarte (seit 17.12.2026); Mitspieler evtl. nicht. Darum: HD-Weg für Grafikkarten, einfacher Weg muss weiter laufen.

## Nach JEDER Änderung
1. In `index.html` die Version auf dem Startbildschirm hochzählen („Version x.y“).
2. Commit und Push auf `main`. GitHub Pages veröffentlicht automatisch (Branch `main`, Ordner `/`).
3. Dem Nutzer den Link schicken: https://ericgerandi-hub.github.io/buddelfieber/ – Seite mit Strg+F5 neu laden.

## Aufbau (Abschnitte in index.html, Kommentare `// ----------`)
- Welt: Dichtefeld `dens` (56×176×56, Boden bei y = S+1 = 151), Material `mat`. Graben = `rawCarve`/`carve` (Kugel abziehen). Netz per Surface Nets (`buildTerrain`, Stücke à 16).
- Funde: `ores` (Index = ID, deterministisch aus dem Seed), Typen in `ORE` (21 = Stein). Sichtbar nur nahe der Oberfläche (`buildProps`). Freigelegt = eingesammelt, bei vollem Rucksack fallen sie (`settle`).
- Kulisse: `buildScenery` (Zaun mit drei Toren, Schuppen, Pickup, Bauernhaus, Bäume, Blumen, Himmel, Wolken, Berge). Kollision der Modelle über `COLS` (Kästen/Zylinder).
- Spieler-Kollision: `blocked()` tastet den Körper an vielen Punkten ab; Bewegung nur, wenn frei (nie im Boden). Kanten bis ~30 cm werden hochgestiegen. Eingeklemmt → `freeMe`.
- Steuerung: Pointer Lock (erst mit `unadjustedMovement`), Sprünge in der Maus werden gefiltert, Blick begrenzt (±1,45). Shift = Sprint an/aus. Vollbild: `opt.fs` folgt immer dem echten Zustand (`fsChange`), F schaltet um (auch im Pausenmenü), Schalter auf dem Startbildschirm (`#sFS`) und in der Pause (`#fsb`). Wer das Vollbild verlässt, bleibt im Fenster, bis er F drückt. Pausenmenü = Maus frei (Tab schließen geht). Esc verlässt im Browser das Vollbild (außer mit Keyboard Lock, nur Chrome/Edge auf eigener Seite): deshalb P = Pause auf/zu, U = Upgrades auf/zu, Klick ins Bild holt Vollbild + Maus zurück.
- Ton (`// ---------- Ton`): alles live mit WebAudio, keine Dateien. `ac()` startet beim ersten Klick, `audioInit` baut Busse (Master → Kompressor, `sfxB`, `amb`, Hall `send` je nach Tiefe). `sfx(name, …)` spielt Einzelgeräusche, `step()` je nach Boden (`surfAt`), `digSnd()` je nach Werkzeug/Material, `digLoop()` Dauerton für Presslufthammer/Bohrer/Plasma, `audioTick()` Wind/Vögel oben, Brummen/Tropfen/Grollen unten, Fahrtwind. Wichtig: Gain-Knoten immer erst mit `.value=0` anlegen, sonst knackt es. Lautstärke-Regler im Pausenmenü (`opt.vol`).
- Upgrades `UPS` (Taste U überall), Tutorial `TUT` (12 Schritte), Speichern in localStorage (`buddelfieber-v2`).
- Mehrspieler (`NET`, `MP`): PeerJS 1.5.4 von unpkg, Stern-Form wie Lunar Clean, Präfix `buddelfieber-v1-`, Raum-Code 4 Zeichen.
  Gastgeber besitzt Welt, Geld und Upgrades (gemeinsame Kasse); jeder hat seinen eigenen Rucksack. Nachrichten: `hi`, `init` (Seed + Dichte + Funde), `p` (Position, 10/s), `c` (Graben), `g` (Fund weg), `m`/`sell` (Geld), `buy`, `w` (Kasse/Upgrades, 2/s), `say`, `join`/`left`, `heart`.
  Gäste speichern nie. In Claude (Artifact) ist WebRTC gesperrt, daher geht der Mehrspieler nur auf github.io/localhost (`MP_OK`).

## Testen
- Sounds prüfen: `OfflineAudioContext` anlegen, `__bf.audioInit(ctx)`, `__bf.sfx(...)`, rendern und Spitze/RMS messen.
- `python3 -m http.server` im Repo, Seite mit `?test` öffnen: keine Spielschleife, `window.__bf` steuert (update, render, carve, collect, …).
- Mehrspieler ohne Internet: zwei Seiten mit `?test&net=bc` (BroadcastChannel), Code vorgeben über `window.__mpCode`.
- Chromium mit `--use-angle=swiftshader --enable-unsafe-swiftshader` macht echte Bilder ohne GPU.

## Grafik (seit Version 2.0)
- `QUAL`: Niedrig/Mittel = alter WebGL1-Weg (`render0`, Shader TP/RP/BP/PP/UPg), Hoch/Ultra = HD-Weg (`hdRender`, Block `// ================= HD-Grafik`). `hdLevel()` gibt 0/1/2.
- HD braucht WebGL2 + EXT_color_buffer_float. Shader-Fehler → `HD.fail`, Toast, automatisch alter Weg. Software-Renderer (`SOFTGL`) starten nicht auf Ultra.
- Ablauf: 2 Schattenkaskaden (Sonne `SUN`, Tiefentexturen, 16-fach PCF) → Szene in MSAA-HDR-Puffer (RGBA16F) → Himmel (Shader, Wolken aus Detailtextur) → Teilchen/Staub → Auflösen → SSAO (nur Ultra) → Bloom (6 Stufen) → Sonnenstrahlen → ACES-Tonemapping + Farblook.
- Boden: Material steckt im letzten Vertex-Wert (`e + mat*2`, nur wenn `hdBuild`), im HD-Shader `flat`. Detailtextur `hdDetail()` (R Rauschen, G Risse, B Korn, A Kiesel), Bump über Bildschirm-Ableitungen.
- Gras: Halme instanziert, pro Chunk aus Gras-Dreiecken (`grassChunk`), außen `grassRing`. Wind + Ausweichen vor dem Spieler im Vertex-Shader. Dichte `GRASS_DEN`.
- Wichtig: In GLSL nie `pow` mit negativer Basis (NaN → schwarze/weiße Punkte), nie Namen mit `gl_`. Test: `__bf.hdNaN()` zählt ungültige Pixel.
- Wechsel zwischen HD und einfach: `hdApply()` baut den Boden neu.

## Seilwinde und Eimer (seit Version 2.6 senkrecht)
- `st.wp={px,pz,gy,dx,dz,x,z}`: Winde mit R oben aufstellen (`placeWinch`), Pfosten wo man steht, Arm in Blickrichtung, Seil hängt bei (x,z) senkrecht nach unten. `ropeBottom()` sucht alle 0,25 s den freien Weg nach unten (`ropeBot`), dadurch wird das Seil beim Tiefergraben länger.
- R an der Winde (`nearWinch`) = runterlassen, R unten am Seil (`nearRope`, 1,45 m) = hochziehen (`startRide`, ohne Kollision, Ausstieg hinter dem Pfosten). Leertaste lässt los (dann gilt Fallschaden).
- Eimer fahren senkrecht am Seil hoch, liefern in `st.store` und bleiben dann oben stehen (`st.bkTop`), bis man sie an der Winde mit E holt (`takeBuckets`). Dabei: `bkWith()` = alle − oben − unterwegs. `sell()` verkauft Rucksack + Eimerkiste.
- Fallschaden: `fallHurt(v)` bei der Landung, sichere Höhe max(3,6 m, Sprunghöhe+1,2), 14 Leben pro Meter darüber. `die()`: oben aufwachen, Rucksack weg. Leben `hp` lädt nach 4 s wieder auf, Balken `#hpbox`, roter Rand `#hurt`.

## Aufträge am Laster (seit Version 2.5)
- `st.order={n,items,got,bonus}`, `newOrder()` wählt 2–3 Fundarten aus dem, was bis zur erreichten Tiefe `st.maxD` (+6 m) vorkommt (`ORE_D0`, Mengen `ORDER_Q`). Bonus ≈ 60–100 % des Warenwerts + 25 €.
- `sell()` zählt verkaufte Funde (Rucksack + Eimerkiste) per `orderDeliver` zum Auftrag. Fertig → Bonus, `truckGo()`.
- Laster: eigener Puffer (`truckBuf`, lokal `truckLocal`), `truckTick` fährt nach +z über den Hügel weg (Neigung aus dem Gelände) und rückwärts piepend zurück, Hupe, neuer Auftrag. Kollisionskasten `truckCol.off`, solange er weg ist (`colsNear` überspringt `off`).
- Tafel: Canvas-Textur `boardCanvas()` bei x=15.6 neben dem Laster, neu zeichnen über `boardDirty`. HUD-Liste `#ordl`.

## Grabzone (seit Version 2.7)
- `DX0..DX1`/`DZ0..DZ1` (3..52): unter dem Acker jede Tiefe, sonst nur unterhalb `CRUST[x+z*W]` = Geländehöhe − 4 m (Wiese, Schuppen, Haus bleiben heil). `canDig(x,y,z)` prüft das, `rawCarve` hält sich daran.
- Funde unter der Wiese kommen aus einem zweiten Zufall (`seed^0x5bd1e995`) und werden hinten angehängt, damit die Nummern der alten Funde (`st.got`) gleich bleiben. Abstandsprüfung dort über ein Raster (`hash`), sonst wäre es zu langsam.
- Speichern: `packDens()` = ganze Zone, lauflängen-kodiert mit Präfix `R2:` (typisch wenige KB). `unpackDens` liest auch das alte Format (nur Acker, feste Länge `RN`).

## Straße und Tunnel (seit Version 2.9)
- Straße bei `RX=11` von z≈20 bis zum Tunnelmund `RZT=52.5`. `groundH` schneidet davor einen Graben (flach S+1, Böschung 0,85) und baut dahinter einen Hügel (S+6,3). Oberfläche Material 11 (Asphalt, im HD-Shader mit Mittel- und Randlinien).
- `applyRoad()` erzwingt Graben und Tunnel-Hohlraum (z≥53) in den Voxeln, auch nach `unpackDens` (alte Spielstände).
- Tunnel: Portal + Röhre bis z=RZT+75 mit Lampen in der Szene. Ferne Landschaft wird in der Box `TB` fein unterteilt (`farTri`): im Gitter unter dem Gelände, außen über dem Tunnel gewölbt, im Tunnelmund ausgespart (`hole`).
- Laster fährt eben (y=0) bis s=90 in den Tunnel, kommt nach 14 s rückwärts zurück.

## Mitspieler hauen (seit Version 3.0)
- `aimPlayer()` prüft jeden Frame, ob das Fadenkreuz einen Mitspieler (Zylinder r=0,42, Höhe 1,9) innerhalb `PVP_R=3.3` m trifft, bevor Erde oder ein Fund getroffen wird. Dann wird nicht gegraben, das Fadenkreuz wird rot (`#cross.pvp`) und das Ziel-Schild zeigt „Name · Linksklick: hauen“.
- Linksklick oder Halten: alle 0,5 s ein Treffer (`pvpHit`), Schaden `pvpDmg()` = 15 + 5 × Werkzeugstufe (Spaten 15 … Plasmabohrer 35), mit Rückstoß.
- Nachricht `{t:'hit',i,to,dmg,kx,kz}`: Gast schickt an den Host, der Host leitet an alle anderen weiter. Wer `to` ist, nimmt den Schaden (`pvpTake`), alle anderen lassen die Figur rot aufblitzen (`p.hitT`).
- Bei 0 Leben: `die(name)` (Rucksack weg, oben aufwachen, 3 s Schutz `prot`) und Nachricht `{t:'ko',i,by}` an alle (`pvpKo`: „Du hast X umgehauen!“ bzw. „X wurde von Y umgehauen!“).
- Test: `test/t55.py` (drei Spieler über BroadcastChannel).

## Story, Cutscene, Tagebuch, Gefahren (seit Version 3.1)
- Story: Uropa Konrad (Bergmann) fand den Herzkristall, vergrub ihn unter dem Acker, verlor den Acker; das Tagebuch zerfiel, die Seiten liegen im Boden. Heute hat der Spieler den Acker für 1 € zurückgekauft.
- Cutscene `CINE` (7 Zeilen, je Kamera-Funktion `cam(u)` → Auge + Blickziel): startet in `startPlay(isNew)` bei neuem Spiel (nicht im Test, nicht als Gast), auch über Pausenmenü „Story ansehen“. Rückblende mit CSS-Sepia `#c.sep`, Balken/Untertitel in `#cine`. Uropa = `avatarGeom` mit `OPA`, Herzkristall = `oreGeom(HEART_O…)`, beides über `extraGeom()` im Zeichenschritt der Mitspieler (`mpRender` zeichnet jetzt auch ohne Mehrspieler). `cineEnd` stellt die Spielerposition wieder her, `save()` speichert währenddessen `cine.home`.
- Stimmen (seit 3.3): Erics eigene Aufnahmen in `voice/c1.mp3` … `c7.mp3` (Cutscene). `VOX_HAVE` listet die vorhandenen Aufnahmen; Tagebuchseiten (`p1`…`p10`) sind noch nicht aufgenommen und laufen nur mit Text. Bearbeitung: Zeilen aus einer langen Aufnahme geschnitten (bei Versprechern der letzte saubere Versuch), Stimme erwachsener gemacht (Erzähler: Tonhöhe ×0,83, Formanten ×0,95; Uropa: Tonhöhe ×0,75, Formanten ×0,91, 5 % langsamer, wärmer), EQ, Kompressor, −16 LUFS. Die Cutscene richtet die Zeilenlänge nach der echten Aufnahmedauer. Kamerahöhe am Tor wird einmal gemessen (`cine.gh`), sonst ruckelt es.
- Tagebuch: Fund-Typ 22 (`k:'page'`), 10 Stück in `PAGE_D`-Tiefen mit eigenem Zufall hinten an `ores` angehängt (alte Spielstände bleiben gültig). Seite 1 liegt im angefangenen Loch. `collect` → `pageFound(o.pg)` → Menü `diary`, wird vorgelesen. `st.pages` speichert die gefundenen.
- Gefahren: `GAS` (10 Blasen 48–126 m) und `WAT` (8 Adern 28–74 m) mit eigenem Zufall in `gen`, erledigte in `st.gasDone`/`st.watDone`. `hazardTick`: Gas lässt in der Nähe die Lampe flackern (`lampK` × Lampenreichweite in beiden Renderwegen), drinnen grüne Luft `#gasfx`, Husten, 10 Leben/s; Blase verfliegt 40 s nach dem Öffnen. Wasser: `veinCheck` in `carve`/`remoteCarve` → `startFlood` (Fläche 12×12 m, steigt 6 s um ~4 m, bleibt 18 s, läuft 10 s ab), `waterGeom` zeichnet die Oberfläche, im Wasser langsamer, Leertaste schwimmt hoch, Luft 10 s (`#airbox`), danach 14 Leben/s. `die({why:'gas'|'water'|by})` gibt passende Meldungen.
- Tests: `test/t56.py` (Cutscene, Seiten, Wasser, Gas), `t57.py` (alter Spielstand lädt mit gleichen Fund-Nummern).


## Seilwinden im Mehrspieler (seit Version 3.4)
- Jeder Spieler hat seine eigene Winde (`st.wp`). Sie wird jede Sekunde und sofort nach dem Aufstellen im Positionspaket `p` als `w:[px,pz,gy,dx,dz]` mitgeschickt (`wpPack`/`wpGot`), der Host leitet weiter. Fremde Winden liegen in `MP.wps[id]` ({w, bot, chk}); die Seillänge rechnet jeder selbst aus (`remoteRopeTick`, gleiche Erde).
- `wEntries()` liefert alle Winden (eigene = `OWNW`), `winchAt()` die nächste Winde (oben am Pfosten, unten am Seil). R fährt an jeder Winde, `ride.e` merkt sich welche. Eimer gehen nur an der eigenen Winde. `winchGeom` zeichnet alle Winden über `winchOne`. Verlässt jemand das Spiel, verschwindet seine Winde.
- Test: `test/t60.py`.

## Spielerliste und Rauswerfen (seit Version 3.5)
- Taste M (nur im Mehrspieler) oder Pause → Mehrspieler öffnet das Menü `mpm` mit „Wer spielt mit“ (`mpList`): Farbe, Name, Gastgeber, du. Die Beitreten/Eröffnen-Karten sind im Mehrspieler ausgeblendet.
- Nur der Gastgeber sieht „Rauswerfen“ (zweimal klicken: „Wirklich?“). `mpKick(id)` schickt `{t:'kick',by}` an den Gast, trennt nach 0,6 s die Verbindung (`NET.drop`), entfernt die Figur und meldet `{t:'left',i,kick:1}` an alle anderen („X wurde aus dem Spiel geworfen“).
- Der Gast zeigt eine Meldung und lädt nach 3,5 s neu (zurück zum Startbildschirm, sein eigener Spielstand bleibt unberührt). Kein Sperren: er kann mit dem Code wieder beitreten.
- Test: `test/t61.py`.

## Eimer an jeder Winde, Kiste neben der Winde (seit Version 3.6)
- Eimer gehen an jeder Seilwinde (eigene oder fremde). Kein „Eimerkiste“-Lager mehr, das beim Verkaufen automatisch mitverkauft wurde: Was ein Eimer hochbringt, liegt sichtbar in einer Holzkiste neben dieser Winde (`CR[Besitzer-ID]`, `crateGeom`). Oben an der Winde nimmt E die Funde (so viele in den Rucksack passen) und die eigenen leeren Eimer mit; verkauft wird nur noch der Rucksack.
- Leere Eimer: `st.bkAt[Winden-ID]` = Anzahl, die bei dieser Winde stehen (gehören dem Absender). Werden im Positionspaket als `bk` mitgeschickt (`MP.bkOf`), damit alle sie an der Winde sehen.
- Mehrspieler: Der Gastgeber verwaltet alle Kisten. Gäste schicken `cr+` (Eimer kommt an) und `cr-` (ausräumen, mit freiem Platz), der Gastgeber antwortet `crg` und schickt jede Änderung als `cr` an alle. `init` enthält `cr`. Aufsteigende Eimer werden als `bk` an alle gemeldet und nur angezeigt. Geht ein Gast, wandert seine Kiste zum Gastgeber.
- Alte Spielstände: `st.store` (Eimerkiste) und `st.bkTop` werden in die Kiste bzw. `st.bkAt` übernommen. Gespeichert wird die eigene Kiste als `st.crate`.
- Test: `test/t62.py`.



## Emotes (seit Version 3.7)
- `EMO` (8 Einträge, Tasten 1–8), `EMO_DUR=2.8` s, Abklingzeit `emoCD` 1,1 s.
- `emote(k)` zeigt das eigene Pop `#myEmo`, spielt `sfx('emote')` und schickt im Mehrspieler `{t:'emo',i,e}`. Der Gastgeber leitet `emo` wie `p/c/g/bk` weiter.
- Empfang: `emoGot(id,k)` setzt `p.emo`, `p.emoT=0`, hängt `.emo` ans Namensschild (`emoTag`). `mpUpdate` zählt `p.emoT` hoch.
- Pose: `emoPose(p)` liefert Höhenversatz `yo`, Drehung `yw`, Armrichtungen `la/ra` (Figur-Koordinaten) und `ns` (Schaufel ausblenden). Wird in `avatarGeom` verwendet.
- Taste G blendet die Leiste `#emoBar` ein und aus. Test: test/t64.py.
