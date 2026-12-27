# Erste Schritte
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Diese Seite erklärt die grundlegenden Schritte: ein Beispielmodell öffnen, es stereoskopisch betrachten,
sich darin bewegen und die Geländehöhe ablesen. Ein Stereopaar, auch Modell genannt, besteht aus zwei Bildern
desselben Geländes, die von unterschiedlichen Positionen aufgenommen wurden.

## Das Beispielmodell öffnen

Das Beispielmodell liegt im Internet. Sie benötigen daher eine Internetverbindung.

1. Starten Sie StereoSat.
2. Klicken Sie im Bereich „Ebenen“ auf die Schaltfläche „Von URL hinzufügen…“ mit dem Wolkensymbol. Wenn der Bereich
   am linken Rand ausgeblendet ist, klicken Sie zuerst auf seine Registerkarte „Ebenen“.
3. Prüfen Sie, ob im Dialogfeld „Von URL öffnen“ der Link zum Beispiel eingetragen ist und die Listen
   „Linkes Bild“ und „Rechtes Bild“ die Bilder anzeigen. Wenn noch kein Bild angezeigt wird, wählt StereoSat
   links `WV3_2015-12-18_A.tif` und rechts `WV3_2015-12-18_B.tif` aus.
4. Klicken Sie auf „Öffnen“.

Das Modell zeigt San Fernando (Argentinien) mit WorldView-3-Bildern aus dem Datensatz IARPA MVS3DM,
freundlicherweise bereitgestellt von DigitalGlobe. Jedes Bild hat 8 Bänder, darunter zwei im nahen Infrarot.
StereoSat lädt nur die Bildteile herunter, die es anzeigt.

![Dialogfeld „Von URL öffnen“ mit dem Link zum Beispielmodell und den beiden ausgewählten Bildern](../images/stereosat-primeros-pasos-url.png)

Wie Sie eigene Bilder öffnen, erfahren Sie unter [Bilder öffnen](abrir-imagenes.md).

## Die stereoskopische Anordnung wählen

Nach der Installation von StereoSat ist die Anordnung „Monoskopisch“ eingestellt. Sie zeigt nur ein Bild an.

1. Klicken Sie auf die Schaltfläche „Einstellungen“ (das Zahnrad in der Titelleiste).
2. Wählen Sie den Abschnitt [„Stereoskopie“](configuracion/estereoscopia.md).
3. Wählen Sie unter „Anordnung“ die zu Ihrer Ausrüstung passende Option. Mit einer rot-cyanfarbenen
   Anaglyphenbrille wählen Sie „Anaglyphe“. Mit einem 3D-Monitor, der den 3D-Anzeigemodus von Windows
   unterstützt, wählen Sie [„Quad-buffer“](configuracion/estereoscopia.md#quad-buffer).

StereoSat übernimmt die Änderung sofort. Eine Anaglyphe enthält beide Ansichten in unterschiedlichen Farben.
Die Brille sorgt dafür, dass jedes Auge die für es bestimmte Ansicht sieht.

## Das Bild mit der Maus verschieben

1. Drücken Sie die Leertaste oder klicken Sie in der Gruppe „Maus“ auf die Schaltfläche „Bild mit Maus verschieben“.
2. Bewegen Sie die Maus. Die Marke in der Mitte bewegt sich in Richtung der Mausbewegung über das Bild.
3. Drehen Sie das Mausrad, um den Zoom zu ändern. Bei einem Stereopaar halten Sie die Umschalttaste gedrückt und
   drehen das Rad, um die Cursorhöhe zu erhöhen oder zu verringern. Wenn das Rad allein die Höhe ändern
   soll, wählen Sie „XYZ-Maus“ im Abschnitt [„Mäuse“](configuracion/ratones.md) der Einstellungen.
4. Drücken Sie die Leertaste oder Esc, um den Mausfang zu deaktivieren.

Solange Sie Strg gedrückt halten, ist die Maus vorübergehend freigegeben.

Auch ohne diesen Modus können Sie das Bild mit gedrückter linker oder mittlerer Maustaste ziehen, mit dem
Mausrad den Zoom ändern und das Bild per Doppelklick an das Fenster anpassen.

## Z projizieren

Bei einem Stereopaar ist der Cursor ein Geländepunkt: Er hat eine horizontale Position und eine Höhe.
Die Höhe stimmt, wenn die Marke in der räumlichen Ansicht auf dem Gelände aufliegt.

1. Klicken Sie in der Gruppe „Maus“ auf die Schaltfläche „Z projizieren“.
2. Verschieben Sie das Bild. StereoSat setzt den Cursor automatisch auf die Geländehöhe eines digitalen
   Oberflächenmodells (DOM, ein Höhenraster). Liefert kein geladenes DOM an der Cursorposition einen
   Höhenwert, berechnet es die Höhe durch Bildkorrelation, indem es in beiden Bildern nach denselben Details sucht.
3. Lesen Sie die Höhe im Text in der linken unteren Ecke des Bildes ab.

## Den Zoom ändern

Verwenden Sie die Schaltflächen „Vergrößern“, „Verkleinern“, „Zoom auf Ausdehnung“ und „Zoom 1x1“ in der Gruppe
„Zoom“. Sie sind unter [Gruppe „Zoom“](pestana-inicio/zoom.md) beschrieben.

## Das Tutorial erneut ansehen

StereoSat zeigt beim ersten Start ein Tutorial an. Jeder Schritt fordert Sie zu einer Aktion auf, zum
Beispiel zum Anklicken einer Schaltfläche, und geht weiter, sobald Sie sie ausführen. „Diesen Schritt überspringen“
wechselt zum nächsten Schritt, „Tutorial beenden“ schließt das Tutorial. Wenn Sie es abschließen oder beenden,
zeigt StereoSat es nicht erneut automatisch an. Um es noch einmal anzusehen, klicken Sie in der Titelleiste auf
„Tutorial anzeigen“, die Schaltfläche mit dem Fragezeichen. Sie können den Befehl „Tutorial anzeigen“ auch
über das [Befehlsfeld](cuadro-de-comandos.md) ausführen.
