# Buddelfieber – Notizen für Claude

Browser-Grabungsspiel (eigene Variante von „A Game About Digging A Hole“). Alles in **einer Datei**: `index.html` (HTML, CSS, JS, keine Bibliothek außer PeerJS für den Mehrspieler).
Der Nutzer spricht Deutsch; alles, was er sieht, auf Deutsch. Sein PC hat **keine Grafikkarte**: Leistung immer mitdenken.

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
