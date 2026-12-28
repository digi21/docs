# Mäuse
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

Im Abschnitt „Mäuse“ weisen Sie jeder angeschlossenen Maus oder jedem Trackball (einer Kugelmaus) eine
Funktion zu. Ein zweites Gerät kann die Höhe des Cursors steuern, also des Geländepunkts an der mittleren
Markierung, während das Hauptgerät das Bild verschiebt. Bei nur einer Maus ändert die Funktion „XYZ-Maus“
die Höhe mit dem Mausrad. Die Funktion gilt, solange [„Bild mit Maus verschieben“](../pestana-inicio/raton.md)
aktiviert ist; das Rad einer XYZ-Maus ändert die Höhe auch, wenn dieser Modus nicht aktiviert ist.

## Eine Funktion zuweisen

1. Wählen Sie unter „Maus“ das Gerät aus.
2. Wählen Sie unter „Funktion“ seine Funktion aus.

| Funktion | Verhalten des Geräts |
|---|---|
| „XY-Maus: bewegt den Cursor“ (Standard) | Verschiebt das Bild; das Mausrad ändert den Zoom |
| „XYZ-Maus: bewegt den Cursor, das Rad ändert seine Höhe“ | Verschiebt das Bild; das Mausrad hebt und senkt den Cursor |
| „Z-Maus: horizontale Bewegung ändert die Cursorhöhe“ | Die horizontale Bewegung hebt und senkt den Cursor |
| „Z-Maus: vertikale Bewegung ändert die Cursorhöhe“ | Die vertikale Bewegung hebt und senkt den Cursor |

Eine Z-Maus verschiebt das Bild nicht. Ein nicht angeschlossenes Gerät wird als „(nicht verbunden)“ angezeigt.

## Den Zoom mit einer XYZ-Maus ändern

Wenn Sie „XYZ-Maus“ auswählen, erinnert ein Hinweis unter „Funktion“ daran, dass das Mausrad den Zoom nicht
mehr ändert. So ändern Sie ihn:

- Klicken Sie in der Gruppe [„Zoom“](../pestana-inicio/zoom.md) auf „Vergrößern“ oder „Verkleinern“.
- Drücken Sie Bild ab zum Vergrößern oder Bild auf zum Verkleinern. Sie können diese Tasten unter
  [„Tastenkombinationen“](atajos.md) ändern; der Hinweis zeigt die zugewiesenen Tasten an.
- Halten Sie die Umschalttaste gedrückt und drehen Sie das Mausrad.

## Höhenschritte pro Zählimpuls

„Höhenschritte pro Zählimpuls“ ist für eine Z-Maus verfügbar. Die Einstellung gibt an, um wie viele Schritte
sich die Höhe pro Zählimpuls des Maussensors ändert (der Bewegungseinheit, die das Gerät sendet). Ein Schritt
entspricht der Höhenänderung einer Rastung des Mausrads. Zulässig sind Werte von -100 bis einschließlich 100;
der Standardwert ist 1. Ein negativer Wert kehrt die Richtung um.

## Mausrad

| Situation | Mausrad | Umschalttaste + Mausrad |
|---|---|---|
| XY-Maus, mit einem Bildpaar | Zoom | Cursorhöhe |
| XYZ-Maus oder Z-Maus, mit einem Bildpaar | Cursorhöhe | Zoom |
| Ohne Bildpaar | Zoom | Zoom |

Solange die Maus nicht erfasst ist, kann StereoSat nicht unterscheiden, an welcher Maus das Rad gedreht wird:
Ist eine der angeschlossenen Mäuse eine XYZ-Maus, ändert das Rad jeder Maus die Höhe.

Der Faktor „Z-Geschwindigkeit“ unter [„Geschwindigkeit“](../pestana-inicio/raton.md) multipliziert die
Höhenänderung.

## Meldung zur Mauserfassung anzeigen

„Meldung zur Mauserfassung anzeigen“ ist standardmäßig aktiviert und zeigt über dem Bild an, wie Sie die
Erfassung beenden und die Maus mit Ctrl vorübergehend freigeben.
