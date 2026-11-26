# Schrottschleuder – Plan & Stand

Live: https://wordenbeck.github.io/schrottschleuder/
Lokal: Startbefehl `schrottschleuder` in `.claude/launch.json` (Port 8070)

## Stand (26.11.2026) – Version 1 (MVP)
- 3D-Schrottplatz (Three.js): Sonne, Schatten, Spiegelungen, Nebel, Kräne, Schrottberge, Entfernungsschilder, Ziel bei 1500 m
- Schleuder: ziehen = Kraft, seitlich = Richtung, Flugbahn-Vorschau mit Landepunkt
- Fahrt: rollen ohne Gas, gedämpftes Lenken (Finger ziehen oder ←/→), Raketen-Knopf (halten oder Leertaste)
- Strecke (immer gleich): Reifenwände, Fässer, Kisten, Wracks, Betonblöcke, Rampen, Boost-Felder, Öl, 3 Teiche mit Brücke, Münzen
- 5 Upgrades, alle sichtbar am Auto: Schleuder (Holz → Gelb → Gold), Räder (Rost → Chrom → Gold), Karosserie (Rahmen → Grundierung → Orange → Rot mit Streifen und Spoiler → Blau-Gold), Rakete (1 → 2 Raketen), Münz-Faktor
- Feedback: WebAudio-Sounds, Staub, Funken, Spritzer, Flammen, Konfetti, Kamerawackeln, Einblendungen, Zeitlupe bei neuem Rekord, Rekordfahne
- Ergebnis-Karte, Garage, Einstellungen (Ton, Autopilot, Fortschritt löschen), Speicherstand im localStorage
- PWA: Manifest, Icons, Service Worker (offline nach dem ersten Laden)

## Messwerte Autopilot (`__ss.sim(200, skill)`)
| Spieler | Runden bis Ziel | Spielzeit | längste Runde |
|---|---|---|---|
| gut (0.85) | 24–26 | 13–14 Min | 71 s |
| mittel (0.6) | 23–25 | 14–17 Min | 77 s |
Erste Runde: ca. 50 m, 4 s.

## Update 26.11. – mehr Münzen
- Münzreihen dichter (349 Münzen statt ca. 250), 13 Münzsäcke à 25 × Faktor (über Rampen, in Lücken, auf jeder Brücke, hinter dem Ziel)
- Optik: größere, hellere Münzen, Lichtsäule über Säcken, leichte Vignette

## Update 26.11. – Sound & Musik
- Neue Sound-Engine: Hall, Echo, Stereo, Kompressor; jeder Effekt mehrschichtig (Crash = Bumms + Metall + Schrott-Klappern, Fass = hohles Blech, Reifen = Gummi-Boing, Kasse beim Kaufen)
- Münz-Serien steigen in der Tonhöhe
- Hintergrundmusik (eigener Loop, Garage ruhig, in der Fahrt mit Beat und Melodie), Musik-Knopf oben rechts
- Rakete: eigener schneller Chiptune-„Turbo“-Jingle (Stern-Gefühl, eigene Melodie), Musik wird solange leiser

## Update 26.11. – mehr Boost-Pfeile
- 31 Boost-Felder statt 7, etwa alle 50 m an freien Stellen, teils als Doppel-Kette (eigener Zufall rng(21), Strecke sonst unverändert)
- Boost wirkt voll bei langsamem Auto, bei sehr hohem Tempo nur noch 25 % (verhindert Endlos-Läufe)
- Ausgleich: höhere Upgrade-Stufen etwas teurer (Wachstum 1,72–1,9), Münzen pro Meter 0,12

## Testwerkzeuge
- `?auto` → Autopilot spielt sichtbar und kauft selbst (speichert nichts)
- `?auto=view` → Testmodus ohne Autopilot-Kreislauf; in der Konsole: `__ss.setLv({...})`, `__ss.go()`, `__ss.shoot(1, 0)`, `__ss.advance(sek)` (spult vor, auch im Hintergrund-Tab)
- `__ss.sim(runden, skill)` → misst Tempo und Schwierigkeit ohne Grafik

## Nächste Schritte
1. Auf dem iPad testen: Bildrate, Lenkgefühl, Ton, Lesbarkeit
2. Musik-Schleife (WebAudio) und ein „Motor-Röcheln“ der Rakete
3. Welt 2 „Wüstenpiste“ und Welt 3 „Eiswerk“ mit neuen Hindernissen (Kakteen, Eisplatten), Auto bleibt erhalten
4. Upgrade „Flügel“ (Gleiten in der Luft) als 6. Karte
5. Tagesziele / kleine Missionen („3 Fässer abräumen“) für Abwechslung
6. Geister-Auto des Rekordlaufs als Vergleich
7. Bei jeder Änderung: `V` in `sw.js` hochzählen, damit das iPad die neue Version lädt
