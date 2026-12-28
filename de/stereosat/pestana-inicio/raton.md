# Gruppe „Maus“
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

Die Gruppe „Maus“ auf der Registerkarte „Start“ steuert, wie Sie das Bild verschieben und die Cursorhöhe
ändern. Der Cursor ist der Geländepunkt, auf den die feste Marke in der Mitte des Bildbereichs zeigt.

## Bild mit Maus verschieben

Dieser Modus fängt die Maus ein: Der Mauszeiger verschwindet, und die Mausbewegung verschiebt das Bild.
Die zugehörige Tastenkombination ist die Leertaste.

1. Klicken Sie auf „Bild mit Maus verschieben“ oder drücken Sie die Leertaste.
2. Bewegen Sie die Maus. Die Marke bewegt sich in Richtung der Mausbewegung über das Bild.
3. Drücken Sie die Leertaste oder Esc, um den Mausfang zu deaktivieren.

| Aktion bei eingefangener Maus | Ergebnis |
|---|---|
| Mausrad drehen | Ändert den Zoom; bei einem Stereopaar und einer XYZ-Maus die Cursorhöhe |
| Umschalt + Mausrad bei einem Stereopaar | Ändert die Cursorhöhe; bei einer XYZ-Maus den Zoom |
| Strg gedrückt halten | Gibt die Maus vorübergehend frei |
| Linke Maustaste, während eine Erweiterung einen Punkt anfordert | Misst den Punkt an der Cursorposition |

Solange der Modus aktiv ist, zeigt StereoSat über dem Bild die Meldung „Mausfang aktiviert.
Drücke … oder Esc, um den Mausfang zu deaktivieren. Halte Strg gedrückt, um die Maus vorübergehend
freizugeben.“ an. Anstelle der Auslassungspunkte steht die Tastenkombination. Sie können die Meldung im
Abschnitt [„Mäuse“](../configuracion/ratones.md) ausblenden. Dort legen Sie auch fest, ob das Rad die Höhe
ändert („XYZ-Maus“), oder weisen diese Funktion einer zweiten Maus oder einem Trackball zu.

Ohne die Maus einzufangen, können Sie das Bild mit gedrückter linker oder mittlerer Maustaste ziehen, mit
dem Mausrad den Zoom ändern, mit Umschalt + Mausrad die Höhe ändern (bei einem Stereopaar) und die Ansicht
per Doppelklick anpassen. Bei einer XYZ-Maus und einem Stereopaar ändert das Rad die Höhe und
Umschalt + Mausrad den Zoom.

## Geschwindigkeit

Die Schaltfläche „Geschwindigkeit“ öffnet zwei Schieberegler mit einem Faktor von jeweils 0,1 bis
einschließlich 10. Der Faktor 1 lässt die Geschwindigkeit unverändert.

| Regler | Multipliziert |
|---|---|
| „XY-Geschwindigkeit“ | Die Bildverschiebung bei eingefangener Maus |
| „Z-Geschwindigkeit“ | Die Änderung der Cursorhöhe mit dem Mausrad, den Z-Mäusen und Umschalt + Mausrad |

1. Stellen Sie mit dem Schieberegler den gewünschten Faktor ein. Der Bereich zeigt den Wert an, zum Beispiel ×1,00.
2. Klicken Sie auf „Zurücksetzen“, um beide Faktoren wieder auf 1 zu setzen.

StereoSat speichert beide Faktoren. Sie haben keinen Einfluss auf das Ziehen mit dem Mauszeiger, den Zoom
oder die Befehle.

## Z projizieren

„Z projizieren“ ist eine Umschaltfläche. Sie ist bei einem geöffneten Stereopaar verfügbar und nach jedem
Start von StereoSat ausgeschaltet. Standardmäßig ist ihr keine Tastenkombination zugewiesen.

1. Klicken Sie auf „Z projizieren“.
2. Verschieben Sie das Bild. Die Cursorhöhe wird an jeder Position aktualisiert.

StereoSat übernimmt die Höhe des ersten geladenen digitalen Oberflächenmodells (DOM, ein Höhenraster),
das an dieser Position einen Höhenwert enthält. Enthält keines einen Wert, berechnet es die Höhe durch
Bildkorrelation, indem es in beiden Bildern nach denselben Details sucht. Hinter der über dem Bild
angezeigten Höhe steht „(DOM)“ oder „(Bildkorrelation)“.

- Wo ein DOM oder die Bildkorrelation die Höhe liefert, lässt sie sich mit dem Mausrad und den Z-Mäusen nicht ändern.
- Wo die Höhe nicht berechnet werden kann, behält der Cursor seine bisherige Höhe bei.
- Die durch Bildkorrelation ermittelte Höhe kann vorläufig sein, bis die Berechnung des Punkts abgeschlossen ist.
- Ein DOM mit EGM2008-Höhen (bezogen auf das Geoid des Gravitationsmodells von 2008) benötigt das
  Geoidgitter (siehe [„Geoid“](../configuracion/geoide.md)).
