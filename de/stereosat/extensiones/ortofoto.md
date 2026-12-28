# Orthofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

Die Erweiterung „Orthofoto berechnen“ erzeugt ein Orthofoto: ein Bild ohne perspektiv- und reliefbedingte
Versetzungen, das sich über eine Karte legen lässt. Sie verwendet eines der beiden Bilder des Paares und
die Höhen eines digitalen Oberflächenmodells (DOM) oder eine konstante Höhe. Sie benötigt ein Bildpaar mit
rationalen Polynomkoeffizienten (RPC) und eine [Lizenz](README.md).

## Berechnen

![Oberer Teil des Dialogfelds „Orthofoto berechnen“ mit dem Quellbild und der Pixelgröße](../../images/stereosat-ortofoto.png)

![Unterer Teil des Dialogfelds „Orthofoto berechnen“ mit dem Gebiet, der Interpolation und den Ausgabeoptionen](../../images/stereosat-ortofoto-opciones.png)

1. Öffnen Sie ein Bildpaar und laden Sie, falls Sie ein DOM verwenden möchten, dieses in den
   [Bereich „Ebenen“](../panel-capas.md).
2. Klicken Sie auf der Registerkarte „Orthofoto“ in der Gruppe „Orthorektifizierung“ auf „Orthofoto berechnen“.
3. Stellen Sie die Optionen ein und klicken Sie auf „Berechnen“.
4. Wählen Sie den Namen des GeoTIFF aus. Vorgeschlagen wird `<imagen>_orto.tif`.
5. Verfolgen Sie den Fortschritt unter [Hintergrundaufgaben](../tareas-en-segundo-plano.md).

| Option | Werte | Standard |
|---|---|---|
| „Quellbild“ | „Linkes Bild“ oder „Rechtes Bild“ | Links |
| „Pixelgröße (m)“ | Größer als 0 | Die Größe eines Bildpixels am Boden |
| „Höhen“ | „DOM aus dem Bereich „Ebenen““ oder „Konstante Höhe“ | „DOM aus dem Bereich „Ebenen““ |
| „Konstante ellipsoidische Höhe (m)“ | Nur bei „Konstante Höhe“ | Die Cursorhöhe oder, falls diese nicht vorliegt, die Referenzhöhe des RPC |
| „Maximale Suchdistanz für die DOM-Lückenfüllung (m)“ | Von 0 bis einschließlich 100; 0 deaktiviert die DOM-Lückenfüllung | 10 |
| „Gebiet“ | „Bodenabdeckung des Bildes“ (das abgedeckte Gebiet) oder „Rechteck“ | Bodenabdeckung |
| „Minimaler Ostwert (m)“, „Minimaler Nordwert (m)“, „Maximaler Ostwert (m)“, „Maximaler Nordwert (m)“ | Nur bei „Rechteck“ | Das Rechteck, das die Bodenabdeckung umschließt |
| „Interpolation“ | „Nächster Nachbar“, „Bilinear“ oder „Bikubisch“ | „Bilinear“ |
| „Alphakanal (Transparenz) speichern“ | Ja oder nein | Ja |
| „Zusätzlich eine TIFF-World-Datei (.tfw) schreiben“ | Ja oder nein | Nein |
| „Orthofoto zum Bereich „Ebenen“ hinzufügen“ | Ja oder nein | Ja |

Wenn mehrere DOM vorhanden sind, verwendet StereoSat für jeden Ausgabepunkt das erste DOM der Liste,
das an diesem Punkt eine Höhe liefert. Die Lückenfüllung schätzt die Höhe kleiner Bereiche ohne Daten, etwa neben Bäumen.

Das Dialogfeld zeigt die geschätzte maximale Größe ohne Komprimierung an. Während der Berechnung muss auf
dem Datenträger das Vierfache dieser Größe frei sein.

## Ausgabedateien

- Ein Cloud-optimiertes GeoTIFF (COG, mit Kacheln und reduzierten Auflösungsstufen) mit allen Bändern des
  Bildes und, falls ausgewählt, einem Alphakanal. Mit Alphakanal werden Pixel ohne Höhe oder Bild transparent.
- Falls ausgewählt, eine `.tfw`-Datei, eine Textdatei mit 6 Zeilen mit der Position und der Pixelgröße.

## Einschränkungen

StereoSat erkennt keine Verdeckungen: Bei Verwendung eines DOM kann das Orthofoto Fassaden auf
Geländebereichen wiederholen, die im Quellbild nicht sichtbar sind. Es fügt die beiden Bilder auch nicht zu
einem Mosaik zusammen.

## Häufige Meldungen

| Meldung | Was Sie tun können |
|---|---|
| „Kein DOM im Bereich „Ebenen“ liefert Höhen. Laden Sie ein DOM oder wählen Sie eine konstante Höhe.“ | Laden Sie ein DOM, das das Gebiet abdeckt |
| „Das umschließende Rechteck der DOM im Bereich „Ebenen“, die Höhen liefern, überschneidet sich nicht mit der Bodenabdeckung des … Bildes.“ | Laden Sie ein DOM für das Gebiet |
| „Die Pixelgröße muss eine Zahl größer als 0 m sein.“ | Geben Sie eine Zahl ein |
| „Bei einer Pixelgröße von … m hätte das Orthofoto mehr als … Pixel pro Seite. Wählen Sie eine größere Pixelgröße oder ein kleineres Gebiet.“ | Erhöhen Sie den Wert von „Pixelgröße (m)“ |
| „Auf dem Datenträger von … sind … GB frei, und die Berechnung benötigt … GB (das Vierfache der unkomprimierten Größe des Orthofotos).“ | Geben Sie Speicherplatz frei oder wählen Sie einen anderen Datenträger |
| „Das Orthofoto kann … nicht ersetzen. Wenn das Zielbild im Bereich „Ebenen“ geladen ist, entfernen Sie es und versuchen Sie es erneut.“ | Entfernen Sie es aus dem Bereich oder verwenden Sie einen anderen Namen |
