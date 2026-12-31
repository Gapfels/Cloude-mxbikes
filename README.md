# Motocross Wohlen (Hilfikon)

Inoffizieller Nachbau der Motocross-Piste Wohlen in Hilfikon (AG, Schweiz), Stand 2026. Rundenlänge rund 1430 m. Es gibt die Piste für zwei Spiele:

| Spiel | Datei |
| --- | --- |
| MX Bikes | `wohlen_hilfikon.zip` |
| MX vs. ATV Supercross Encore (PC, Steam) | `Motocross_Wohlen_Encore.zip` |

Zum Herunterladen die Datei oben in der Liste anklicken, dann "Download raw file". Der Knopf "Code" mit "Download ZIP" geht nicht, dort kommen nur leere Platzhalter mit.

## MX Bikes

### Installation

1. `wohlen_hilfikon.zip` herunterladen und entpacken.
2. Den Ordner `wohlen_hilfikon` nach `Dokumente\PiBoSo\MX Bikes\mods\tracks\motocross` kopieren.
3. MX Bikes starten, Testing, "Motocross Wohlen (Hilfikon)" wählen.

Update von einer älteren Version: den alten Ordner ersetzen, danach im Spiel einmal Testing starten und links unten "Reset Track" drücken. Das Spiel merkt sich die Fahrspuren, und die alten passen nicht zur neuen Piste.

### Stand

Version 7, angepasst an die Piste von 2026. Neu gegenüber Version 6: weniger, dafür tiefere und breitere Spuren in den Kurven, und der grosse Stall steht am richtigen Ort.

- Verlauf, Höhen und Querneigung der Piste aus der Laservermessung vom 20. März 2026, abgeglichen mit einem Luftbild vom Renntag (12. April 2026).
- Absprünge mit scharfer Kante statt abgerundet. Das Geländeraster ist dafür viermal feiner geworden (12.5 cm statt 50 cm).
- Spurrillen in den Kurven (2 bis 3 pro Kurve, 22 bis 32 cm tief, 54 bis 68 cm breit), Längsrillen auf den Geraden, Brems- und Beschleunigungswellen, lockere Erde am Rand. Vorbild sind Onboard-Videos vom Renntag. Die Laservermessung zeigt die frisch abgezogene Piste, darum sind Lage und Tiefe der Rillen nachempfunden und nicht gemessen.
- Hof mit den Gebäuden, die dort wirklich stehen (Umriss und Höhe aus der Laservermessung), dazu Tank, Säcke, Kabelrollen und Anhänger.
- Farbe der Erde nach dem Luftbild vom Renntag, mit Krümeln, Schollen und hellen Steinen.
- Echtes Gelände bis rund 500 m um die Piste, dahinter Hügel. Das Spiel zeichnet nur 1000 m weit, darum war in älteren Versionen am Horizont stellenweise ein weisser Streifen zu sehen. Der ist weg.
- Startplatz näher am Gatter, damit die Aussenkamera nicht in der Startwand steckt.

Im Spiel getestet: Ein Autopilot fährt ab dem Startgatter eine ganze Runde ohne Sturz.

## MX vs. ATV Supercross Encore

### Installation

1. `Motocross_Wohlen_Encore.zip` herunterladen und entpacken.
2. Den Ordner `DLCBeta` in den Spielordner kopieren, normalerweise `C:\Program Files (x86)\Steam\steamapps\common\MX vs ATV Supercross Encore Edition`.
3. Spiel starten, "Single Race" wählen, dann "Free Ride" (alleine) oder "National" (Rennen). "Motocross Wohlen" steht zuoberst in der Liste.

Gibt es im Spielordner schon einen Ordner `DLCBeta`, liegt darin die letzte Teststrecke aus dem Editor. Die wird dabei ersetzt. Zum Entfernen den Ordner `DLCBeta` löschen.

### Stand

Erste Version, gebaut mit dem offiziellen Editor mXcavator.

- Verlauf, Höhen und Sprünge aus denselben Messdaten wie bei MX Bikes.
- Auch hier wenige, tiefe Spuren in den Kurven. Der Boden ist in Encore gröber gerastert (30 cm), darum sind die Rillen etwa doppelt so breit wie bei MX Bikes.
- Bäume, Banden, Zelte, Fahrzeuge und Bodentexturen stammen aus der Sammlung des Spiels. Die Farben richten sich nach dem Luftbild.
- Eine Karte ist in Encore nur 624 m breit. Die Hügel ganz aussen sind darum erfunden.
- Bei "Free Ride" startet man immer in der Kurve nach dem Ziel, das gibt der Editor so vor. Im Rennen startet man am Gatter.
- Das Projekt für den Editor liegt mit im Zip (`Projekt\wohlen`). Wie man es öffnet, steht in `LIESMICH.txt`.

Im Spiel getestet: Das Startgatter funktioniert, und in einem Rennen mit 12 Fahrern sind die Computerfahrer alle drei Runden durchgefahren.

## Quellen

Gelände (swissALTI3D, swissSURFACE3D 2026) und Luftbild: Bundesamt für Landestopografie swisstopo. In der MX-Bikes-Fassung sind die Texturen für Erde und Wiese mit KI (Higgsfield) erstellt und die Banner erfunden.
