# Schrottschleuder – Konzept

**Idee in einem Satz:** Du schießt ein rostiges Schrottauto mit einer Riesenschleuder über einen Schrottplatz und baust es Runde für Runde zur Rakete auf Rädern um, bis es das Ziel bei 1500 m erreicht.

## Leitlinien
- Eine Runde dauert 10–40 Sekunden, danach wird sofort aufgerüstet („noch eine Runde“).
- Jedes Upgrade ist **am Auto sichtbar** und **spürbar** in der Weite.
- Fair: keine Werbung, kein Grind am Ende, kein Fortschrittsverlust.
- Hochwertiger Look: 3D mit Sonne, Schatten, Spiegelungen; ruhige, klare Oberfläche.

## Modus
- **Karriere „Schrottplatz“**: eine feste Strecke (immer gleich, damit du sie lernst), Ziel bei 1500 m. Weitere Welten folgen später.

## Ablauf einer Runde (Zielzeiten)
1. Garage: Upgrades kaufen (5–15 s)
2. Zielen: Finger nach unten ziehen = Kraft, seitlich = Richtung, loslassen (2–4 s)
3. Flug + Landung (2–6 s), danach rollen ohne Gas, nur lenken (5–30 s)
4. Ergebnis: Weite, Münzen, Rekord (3 s)
- Ziel nach ca. 15–25 Minuten Spielzeit bzw. 30–45 Runden erreicht.

## Steuerung
- iPad: ziehen und loslassen an der Schleuder; danach Finger seitlich ziehen zum Lenken (gedämpft, nicht zappelig); Raketen-Knopf rechts unten halten.
- Mac: Maus genauso; Lenken auch mit ←/→ oder A/D, Rakete mit Leertaste, Enter = weiter.

## Strecke
Reifenstapel, Ölfässer und Kisten (fliegen weg, bremsen leicht), Autowracks und Betonblöcke (hart, Abprall), Rampen (Sprung), Boost-Felder, Ölpfützen (rutschig, kein Lenken), Teiche mit Brücken (bremsen stark), Münzen.

## Feedback
Gummi-Twang, Blech-Klonk, Münz-Pling (alles mit WebAudio erzeugt), Staub, Funken, Spritzwasser, Raketenflamme, Kamerawackeln, Einblendungen („SPRUNG!“, „RUMMS!“), Zeitlupe beim neuen Rekord, Rekordfahne auf der Strecke.

## Fortschritt
Münzen = Weite + eingesammelte Münzen × Multiplikator. 5 Upgrades: **Schleuder** (Startkraft), **Räder** (rollen weiter), **Karosserie** (Crash-Schutz, vom Rahmen zum Lack mit Spoiler), **Rakete** (Schubzeit), **Münz-Multiplikator**. Gespeichert im localStorage.

## Technik
Eine `index.html`, Three.js per CDN, eigene einfache Physik (feste 120 Schritte/s), PWA mit Service Worker (offline), GitHub Pages. Autopilot: `?auto` zum Zuschauen, `__ss.sim()` misst Runden und Spielzeit bis zum Ziel.

## Bleibt vom Original
Schleuderstart, Rollen ohne Gas, Lenken, Distanz-Münzen, Upgrades Schleuder/Auto/Multiplikator, Raketen, Teiche mit Brücken, sichtbare Verwandlung vom Rostrahmen zum Auto.

## Fällt weg
Werbung, Gems, Käufe, Video für doppelte Belohnung, Auto-Reset pro Welt, sich wiederholende Welten.
