# DOM und dichte Punktwolke
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

Die Erweiterung „DOM berechnen“ berechnet die Höhen des Gebiets, das beide Bilder des Paares abdecken.
Sie sucht in beiden Bildern nach denselben Details (dichte Korrelation) und speichert das Ergebnis als
digitales Oberflächenmodell (DOM, ein Raster mit den Höhen des Geländes und der darauf befindlichen
Objekte), als LAS-Punktwolke (ein Austauschformat für Punktwolken) oder in beiden Formen. Sie benötigt ein
Bildpaar mit rationalen Polynomkoeffizienten (RPC) und eine [Lizenz](README.md). Die Höhen sind ellipsoidisch,
wie die der RPC.

## Berechnen

![Dialogfeld „DOM berechnen“ mit der Zellweite, den Ausgabedateien und der geschätzten Punktanzahl](../../images/stereosat-mds.png)

1. Öffnen Sie ein Bildpaar.
2. Klicken Sie auf der Registerkarte „DOM“ in der Gruppe „Dichte Korrelation“ auf „DOM berechnen“.
3. Stellen Sie die Optionen ein und klicken Sie auf „Berechnen“.
4. Wählen Sie für jede Datei den Speicherort aus.
5. Verfolgen Sie den Fortschritt unter [Hintergrundaufgaben](../tareas-en-segundo-plano.md).

| Option | Wirkung | Standard |
|---|---|---|
| „Zellweite (m)“ | Die Seitenlänge jeder DOM-Zelle. Ein kleinerer Wert liefert mehr Details und benötigt mehr Zeit | Die Größe eines Pixels des linken Bildes am Boden |
| „Das DOM als GeoTIFF speichern“ | Schreibt ein GeoTIFF (TIFF mit Georeferenzierung) | Aktiviert |
| „Das DOM nach Abschluss der Berechnung laden“ | Fügt das DOM dem Bereich „Ebenen“ hinzu | Aktiviert; nur mit GeoTIFF |
| „LAS-Punktwolke mit den Farben des linken Bildes speichern“ | Schreibt die Punktwolke | Deaktiviert |

Wenn Sie die Ausgabe einer LAS-Punktwolke aktivieren, zeigt das Dialogfeld die maximale Punktanzahl und
die geschätzte Größe der LAS-Datei an.

## Ausgabedateien

| Datei | Vorgeschlagener Name | Inhalt |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Höhen in Metern, gespeichert als 32-Bit-Gleitkommazahlen, im Koordinatensystem des Bildpaars; -32767 kennzeichnet eine Zelle ohne Höhe |
| LAS 1.2 | Der Name des GeoTIFF mit `.las` oder `<imagen izquierda>_nube.las` | Ein Punkt in der Mitte jeder Zelle mit gültiger Höhe, mit der Farbe des linken Bildes |

Beim Abbrechen werden die temporären Dateien gelöscht und bereits vorhandene Zieldateien beibehalten.

## Bereiche ohne Höhe

Eine Zelle erhält keine Höhe, wenn sich in beiden Bildern nicht dasselbe Detail finden lässt, etwa auf
gleichförmigen Oberflächen, Wasser, in Schatten oder verdeckten Bereichen. Pixel, bei denen alle Bänder
den Maximalwert haben, etwa am weißen Rand eines Bildes, gelten als NoData.

## Häufige Meldungen

| Meldung | Was Sie tun können |
|---|---|
| „Die Zellweite muss eine Zahl größer als 0 m sein.“ | Geben Sie eine Zahl ein |
| „Wählen Sie mindestens eine Ausgabe: das GeoTIFF oder die LAS-Punktwolke.“ | Aktivieren Sie ein Kontrollkästchen zum Speichern |
| „Das GeoTIFF und die LAS-Datei können nicht dieselbe Datei sein. Wählen Sie für jede Datei einen anderen Pfad.“ | Wählen Sie zwei Pfade aus |
| „Bei einer Zellweite von … m hätte das DOM mehr als … Zellen pro Seite. Wählen Sie eine größere Zellweite.“ | Erhöhen Sie die Zellweite |
| „Bei dieser Zellweite hat das Raster … Zellen und damit mehr als die … Punkte, die eine LAS 1.2-Datei unterstützt. Wählen Sie eine größere Zellweite.“ | Erhöhen Sie „Zellweite (m)“ oder deaktivieren Sie „LAS-Punktwolke mit den Farben des linken Bildes speichern“ |
| „Das GeoTIFF kann nicht zum exklusiven Schreiben geöffnet werden. Wenn das DOM im Bereich „Ebenen“ geladen ist, entfernen Sie es aus dem Bereich und berechnen Sie es erneut. Detail: …“ | Entfernen Sie das DOM aus dem Bereich |
| „Das Bild … konnte nicht gelesen werden: …“ | Prüfen Sie, ob das Bild weiterhin zugänglich ist |
| „Die Höhenbereiche der RPC der beiden Bilder (HEIGHT_OFF ± HEIGHT_SCALE) überlappen sich nicht oder sind ungültig.“ | Prüfen Sie, ob jeder RPC zum jeweiligen Bild gehört |
