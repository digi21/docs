# Stereoskopie
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

Im Abschnitt „Stereoskopie“ wählen Sie, wie das Hauptfenster die beiden Bilder eines Paares darstellt
(ein Paar besteht aus zwei Bildern desselben Geländes, eines für jedes Auge).

## Anordnung

Wählen Sie unter „Anordnung“ eine Option.

| Option | Darstellung der Bilder |
|---|---|
| „Monoskopisch“ (Standard) | Ein einzelnes Bild im gesamten Bildbereich |
| „Horizontal geteilt“ | Das Bild des linken Auges in der linken Hälfte und das des rechten Auges in der rechten Hälfte, horizontal auf die Hälfte gestaucht |
| „Stereoskop“ | Das Bild des linken Auges in der linken Hälfte und das des rechten Auges in der rechten Hälfte, ohne Stauchung |
| „Vertikal geteilt“ | Das Bild des linken Auges im unteren und das des rechten Auges im oberen Streifen |
| „Anaglyphe“ | Beide Bilder im gesamten Bildbereich, jeweils in ihren Farbkanälen; zur Betrachtung mit einer Rot-Cyan-Anaglyphenbrille |
| „Quad-buffer“ | Beide Bilder im gesamten Bildbereich mit allen Farben; die Grafikkarte liefert jedes Bild auf einem 3D-Monitor an das zugehörige Auge |

Die Anordnung wird sofort angewendet und beim nächsten Start von StereoSat wieder verwendet. Solange das
Fenster [„SBS-Stereo“](../pestana-inicio/vision-estereoscopica.md) (Side-by-Side-Brille) geöffnet ist,
zeigt das Hauptfenster nur ein Bild.

## Quad-buffer

Mit „Quad-buffer“ sendet die Grafikkarte dem 3D-Monitor für jedes Auge ein Bild, ohne die Bilder zu
stauchen oder ihre Farben zu ändern. Sie benötigen eine Grafikkarte, einen Treiber und einen Monitor,
die den 3D-Anzeigemodus von Windows unterstützen, sowie die Brille des Monitors.

1. Öffnen Sie die Windows-Einstellungen und gehen Sie zu „System“ > „Anzeige“.
2. Aktivieren Sie den 3D-Anzeigemodus (3D display mode). Fehlt die Option, unterstützt die Grafikkarte,
   der Treiber oder der Monitor diesen Modus nicht.
3. Wählen Sie in StereoSat unter „Anordnung“ die Option „Quad-buffer“.

Wenn Sie den 3D-Anzeigemodus deaktivieren, zeigt StereoSat nur ein Bild. Der Abschnitt „Stereoskopie“
nennt den Grund. Wenn Sie den Modus wieder aktivieren, kehrt StereoSat ohne Neustart zur Stereoansicht zurück.

## Norden in oberer Hälfte

Beim Zusammenstellen eines Paares dreht StereoSat die Bilder so, dass der Versatz zwischen den beiden
Ansichten desselben Punktes, der den räumlichen Eindruck erzeugt, auf dem Bildschirm horizontal verläuft.
Durch diese Drehung kann die Nordrichtung des Geländes in der unteren Hälfte liegen.

Wenn Sie „Norden in oberer Hälfte“ aktivieren und Norden unten liegt, dreht StereoSat beide Bilder um 180°
und vertauscht die Zuordnung zu den Augen, sodass der räumliche Eindruck korrekt bleibt. Die Option ist
standardmäßig deaktiviert. Mit dem Befehl „Norden in oberer Hälfte“ (`north_in_upper_half`) können Sie sie
über das [Befehlsfeld](../cuadro-de-comandos.md) aktivieren und deaktivieren.
