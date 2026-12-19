# Drifters

Ein browserfähiges Top-Down-3D-Spiel im Stil von GTA 1 – gebaut mit Three.js in einer einzigen HTML-Datei.

## Spielen

`index.html` im Browser öffnen – mehr braucht es nicht (Three.js wird per CDN geladen).

Falls das Repo auf GitHub Pages aktiviert ist, ist das Spiel direkt unter
`https://simonwalk78-beep.github.io/drifters/` spielbar.

## Steuerung

- **Klick** auf die Karte: Figur läuft dorthin (Wegfindung um Hindernisse)
- **WASD**: Figur direkt steuern
- **Kartenrand erreichen**: es wird ein neues, prozedural generiertes Gebiet geladen (jedes Gebiet dichter bewachsen)

## Features

- 800×800 Einheiten große Map, Kamera von oben (leicht geneigt)
- Spielfigur als 2D-Sprite von oben (GTA-1-Stil), 20 Einheiten breit, dreht sich in Laufrichtung
- Prozedural generierte Welt: Wald (Bäume), Büsche, Felsen
- Geschwungener Fluss mit genau 2 Holzbrücken als einzige Querungen
- A*-Wegfindung (8 Richtungen) mit Pfadglättung; Kollision mit Bäumen, Felsen und Wasser
- Endlose Kartenkette: jeder Randübergang erzeugt ein neues Gebiet
