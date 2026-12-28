# Gruppe „Zoom“
<!-- id: stereosat.group.zoom -->
<!-- origen: 131746915b510d1810c54ffe76d243166e4c7b2c -->

Die Gruppe „Zoom“ auf der Registerkarte „Start“ ändert den Bildmaßstab. Alle vier Schaltflächen benötigen
ein geöffnetes Bild oder Stereopaar. Der Ansichtswechsel wird animiert.

| Schaltfläche | Tastenkombination | Aktion |
|---|---|---|
| „Vergrößern“ | Bild ab | Multipliziert den Maßstab mit 2 |
| „Verkleinern“ | Bild auf | Multipliziert den Maßstab mit 0,5 |
| „Zoom auf Ausdehnung“ | F3 | Passt die Ansicht an das Fenster an |
| „Zoom 1x1“ | F4 | Stellt ein Bildpixel auf der Fläche eines Bildschirmpixels dar |

Wenn Sie Bild ab oder Bild auf gedrückt halten, wird der Zoom wiederholt.

## Zoomzentrum

- Bei einem Stereopaar bleibt beim Zoomen die Mitte jeder Augenansicht fest, an der sich die Marke befindet.
- Bei einem einzelnen Bild bleibt die Position unter dem Mauszeiger fest. Ist die Maus eingefangen oder
  befindet sich der Zeiger außerhalb des Bildes, bleibt die Mitte des Bildbereichs fest.

## Zoom auf Ausdehnung

Bei einem einzelnen Bild zentriert „Zoom auf Ausdehnung“ das Bild mit dem größtmöglichen Maßstab, bei dem
es vollständig im Fenster sichtbar ist. Bei einem Stereopaar passt die Funktion den von der linken Aufnahme abgedeckten
Bereich an das Fenster an und setzt den Cursor in dessen Mitte, auf die Höhe des Modellursprungs
(die Referenzhöhe der rationalen Polynomkoeffizienten, RPC). Die Korrektur der vertikalen Parallaxe bleibt erhalten.

## Zoom 1x1

Bei einem Stereopaar berechnet „Zoom 1x1“ den Maßstab anhand des linken Bildes an der Cursorposition.
Verwenden Sie diese Funktion, um die Pixel ohne Vergrößerung oder Verkleinerung zu sehen.

## Zoom mit der Maus

Das Mausrad ändert den Zoom: Jede Rastung multipliziert oder dividiert den Maßstab mit 2. Bei einem
Stereopaar und einer XYZ-Maus ändern Sie den Zoom mit Umschalt + Mausrad
(siehe [„Mäuse“](../configuracion/ratones.md)). Ein Doppelklick passt die Ansicht an das Fenster an.
Siehe [Gruppe „Maus“](raton.md).
