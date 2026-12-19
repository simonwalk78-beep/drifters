# Drifters

Ein browserfähiges Top-Down-3D-Spiel im Stil von GTA 1 – gebaut mit Three.js in einer einzigen HTML-Datei.

## Spielen

`index.html` im Browser öffnen – mehr braucht es nicht (Three.js wird per CDN geladen).

Falls das Repo auf GitHub Pages aktiviert ist, ist das Spiel direkt unter
`https://simonwalk78-beep.github.io/drifters/` spielbar.

## Steuerung

- **Klick** auf die Karte: Figur läuft dorthin (Wegfindung um Hindernisse)
- **WASD**: Figur direkt steuern
- **Leertaste halten + sich bewegen**: einmaliger Sprung (pro Halten nur 1×; offenes Wasser kann nicht übersprungen werden)
- **Runder Sichtbereich (~200 Einheiten, verdoppelt)**: aufgedeckte Bereiche bleiben sichtbar
- **Sichtbereich an den Kartenrand bringen**: die angrenzende Karte lädt automatisch und blendet in 1 Sekunde ein

## Features

- Nahtlos aneinanderliegende 800×800-Einheiten-Karten – beide Karten bleiben aktiv, kein Teleport mehr
- Kamera von oben (leicht geneigt), Spielfigur als 2D-Sprite von oben (GTA-1-Stil), 20 Einheiten breit
- **Fog of War mit rundem Sichtbereich** (~100 Einheiten): aufgedeckte Bereiche bleiben sichtbar
- Neue Karten laden automatisch, sobald der Sichtbereich sie berührt, und blenden in 1 Sekunde ein
- Prozedural generierte Welt: Wald (Bäume), Büsche, Felsen
- Geschwungener Fluss mit 2 Querungen: 1 Holzbrücke und 1 begehbare Untiefe (Trittsteine, dort halbes Tempo)
- A*-Wegfindung (8 Richtungen, feines 5-Einheiten-Gitter) mit Pfadglättung, automatischer Neuplanung bei Festhängen und mehrstufiger Routenführung über Kartengrenzen
- Endlose Welt: jede neue Karte wird dichter bewachsen
