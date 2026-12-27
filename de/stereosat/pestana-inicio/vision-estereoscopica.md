# Gruppe „Stereobetrachtung“
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

Die Gruppe „Stereobetrachtung“ rechts auf der Registerkarte „Start“ enthält die Bedienelemente für die
mittige Messmarke, die Stereobrille und das Fenster für virtuelle Realität. Die Anordnung der Bilder im Hauptfenster wählen Sie unter
[„Stereoskopie“](../configuracion/estereoscopia.md).

## Messmarke

„Messmarke“ ist die Markierung in der Mitte der Ansicht jedes Auges, wenn ein Paar geöffnet ist. Sie zeigt
die Cursorposition an. Die Schaltfläche öffnet einen Bereich.

1. Wählen Sie unter „Form“: „Kreuz“ (Standard), „X“, „Kleiner Punkt“, „Mittlerer Punkt“ oder „Großer Punkt“
   (Kreise mit 3, 5 und 9 Pixeln Durchmesser).
2. Wählen Sie unter „Farbe“ die Farbe. Die Standardfarbe ist Gelb.
3. Klicken Sie auf „Zurücksetzen“, um zum gelben Kreuz zurückzukehren.

StereoSat speichert Form und Farbe.

## SBS-Stereo

SBS (side-by-side, nebeneinander) ist das Format für Brillen und 3D-Monitore, die beide Bilder nebeneinander
empfangen. Windows muss die Brille als zweiten Monitor erkennen.

1. Schließen Sie die Brille an.
2. Klicken Sie auf „SBS-Stereo“. StereoSat öffnet auf dem Monitor der Brille ein Vollbildfenster mit dem
   linken Bild in der linken Hälfte und dem rechten Bild in der rechten Hälfte.
3. Klicken Sie erneut auf „SBS-Stereo“, um das Fenster zu schließen.

Maus und Tastatur steuern das Hauptfenster. Der Pfeil der Schaltfläche öffnet zwei Einträge:

| Eintrag | Wirkung |
|---|---|
| „Full SBS (ohne horizontale Stauchung)“ | Das Bild für jedes Auge belegt die halbe Fensterbreite ohne horizontale Stauchung |
| „Half SBS (horizontale Skalierung 50 %)“ | Jedes Bild wird auf die halbe Breite gestaucht und von der Brille wieder gestreckt |

Wählen Sie die Einstellung, die in der Brille konfiguriert ist. Bei Full SBS muss der Monitor mindestens
doppelt so breit wie hoch sein; andernfalls zeigt StereoSat einen Hinweis an. Den Monitor wählen Sie unter
[„Side-by-Side-Brille“](../configuracion/gafas-lado-a-lado.md).

| Meldung | Ursache |
|---|---|
| „Windows erkennt nur einen Monitor. …“ | Die Brille ist nicht als zweiter Monitor angeschlossen |
| „Der Monitor der Brille wurde getrennt …“ | Der Monitor wurde getrennt oder das Fenster wurde auf einen anderen Monitor verschoben |

## VR-Fenster

Mit einem Headset für virtuelle Realität (VR) und einer OpenXR-Laufzeitumgebung (dem Khronos-Standard für
virtuelle Realität) zeigt „VR-Fenster“ das Paar in einem flachen, im Raum fest positionierten Fenster mit
räumlicher Tiefenwirkung an. Sie können zum Beispiel ein Meta Quest-Headset verwenden, das über Link mit dem
Computer verbunden ist.

1. Schließen Sie das VR-Headset an und öffnen Sie die Software des Herstellers. Starten Sie bei einem Meta
   Quest-Headset Link im Headset.
2. Klicken Sie auf „VR-Fenster“.
3. Bedienen Sie StereoSat mit Maus und Tastatur über das Hauptfenster.
4. Klicken Sie erneut auf „VR-Fenster“, um die VR-Sitzung zu beenden.

Der Eintrag „VR-Fenster zentrieren“ unter dem Pfeil der Schaltfläche ist während einer laufenden Sitzung
verfügbar und positioniert das Fenster wieder vor Ihrem Kopf. Größe, Abstand und die Anzeige des umgebenden
Raums (Passthrough) stellen Sie unter [„Virtuelle Realität“](../configuracion/realidad-virtual.md) ein.
Das VR-Fenster und das Fenster für die Side-by-Side-Brille können nicht gleichzeitig verwendet werden:
Wenn Sie eines öffnen, wird das andere geschlossen.

| Meldung | Vorgehen |
|---|---|
| „Keine OpenXR-Laufzeitumgebung verfügbar. …“ | Installieren Sie die Software des Headsets und aktivieren Sie dessen OpenXR-Laufzeitumgebung |
| „Die OpenXR-Laufzeitumgebung findet kein Headset. …“ | Schließen Sie das Headset an und prüfen Sie, ob seine Software es erkennt |

## Befehle ohne Schaltfläche

Diese Befehle führen Sie über das [Befehlsfeld](../cuadro-de-comandos.md) oder mit einer Tastenkombination aus.

| Befehl | Standard-Tastenkombination | Wirkung |
|---|---|---|
| „Norden in oberer Hälfte“ | Keine | Aktiviert oder deaktiviert die Drehung um 180° (siehe [„Stereoskopie“](../configuracion/estereoscopia.md)) |
| „Rechtes Bild anheben“ | Umschalt + Bild auf | Verschiebt das Bild des rechten Auges um 1 Bildschirmpixel nach oben |
| „Rechtes Bild absenken“ | Umschalt + Bild ab | Verschiebt das Bild des rechten Auges um 1 Bildschirmpixel nach unten |

Die beiden letzten Befehle korrigieren die Vertikalparallaxe, also den vertikalen Versatz zwischen den beiden
Bildern, der verhindert, dass sie zu einem räumlichen Eindruck verschmelzen. Sie benötigen ein geöffnetes
Paar und werden wiederholt, solange Sie die Taste gedrückt halten. Die Korrektur wird nicht gespeichert.
