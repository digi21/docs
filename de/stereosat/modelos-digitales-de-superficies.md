# Digitale Oberflächenmodelle
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Ein digitales Oberflächenmodell (DOM; englisch DSM) ist ein Raster, das die Höhe des Geländes und der
darauf befindlichen Objekte (Gebäude, Bäume) speichert. StereoSat verwendet die geladenen DOM, um den Cursor
auf die richtige Höhe zu setzen. Die Erweiterungen nutzen sie zur Berechnung von Orthofotos. StereoSat
stellt die DOM nicht grafisch dar.

## Anforderungen an die Datei

- Eine lokale TIFF-Datei mit einem einzigen Band aus 32-Bit-Gleitkommazahlen.
- GeoTIFF-Georeferenzierung (die Lage des Rasters im Gelände) mit Nordausrichtung und ohne Drehung.
- Ein projiziertes Koordinatenreferenzsystem mit EPSG-Code (dem Verzeichnis der Koordinatensysteme der
  Internationalen Vereinigung der Öl- und Gasproduzenten (IOGP)).
- Ellipsoidische Höhen (auf das Ellipsoid bezogen, wie bei den rationalen Polynomkoeffizienten,
  RPC) oder EGM2008-Höhen (auf das Geoid des Erdgravitationsmodells von 2008 bezogen, Code
  EPSG 3855).

## Ein DOM laden

1. Klicken Sie im [Bereich „Ebenen“](panel-capas.md) auf „Bilder hinzufügen…“.
2. Wählen Sie die DOM-Datei aus. Sie können Bilder und DOM gleichzeitig auswählen.

Das DOM erscheint unterhalb der Bilder. Um es zu entfernen, klicken Sie in seiner Zeile auf die Schaltfläche „×“.

## Das DOM mit „Z projizieren“ verwenden

1. Öffnen Sie ein Stereopaar.
2. Klicken Sie auf [„Z projizieren“](pestana-inicio/raton.md).

Der Cursor übernimmt die Höhe des ersten DOM in der Liste, das an seiner Position einen Höhenwert enthält.
Die Höhe wird zwischen den 4 benachbarten Rasterzellen interpoliert. Wo kein DOM einen Höhenwert enthält,
berechnet StereoSat die Höhe durch Korrelation der beiden Bilder. Hinter der Höhe, die StereoSat über dem
Bild anzeigt, steht „(DOM)“ oder „(Bildkorrelation)“.

## DOM mit EGM2008-Höhen

Um EGM2008-Höhen zu verwenden, wird das Geoidgitter (933 MB) benötigt. Es enthält die Differenz zwischen
ellipsoidischen Höhen und EGM2008-Höhen. Wenn Sie ein EGM2008-DOM laden, ohne das Gitter zu haben, zeigt
StereoSat das Dialogfeld „EGM2008-Geoidgitter nicht heruntergeladen“ an:

1. Klicken Sie auf „Ja“, um das Gitter im Hintergrund herunterzuladen, oder auf „Nein“, um es später im
   Abschnitt [„Geoid“](configuracion/geoide.md) der Einstellungen herunterzuladen.

Ohne das Gitter endet die DOM-Zeile mit „· EGM2008 (Gitter nicht heruntergeladen)“, und „Z projizieren“
verwendet dieses DOM nicht.

## Fehler beim Laden

Das Dialogfeld „Das DOM konnte nicht geladen werden“ zeigt den Grund an:

| Meldungstext | Ursache |
|---|---|
| „kann nicht als TIFF geöffnet werden“ | Die Datei kann nicht gelesen werden |
| „ist kein unterstütztes DOM“ | Die Datei hat nicht genau ein 32-Bit-Gleitkommaband |
| „hat keine GeoTIFF-Georeferenzierung“ | Die Datei enthält keine Angabe zur Lage des Rasters |
| „Das Raster muss nach Norden ausgerichtet sein, ohne Drehung“ | Das Raster ist gedreht |
| „muss projiziert sein“ oder „hat keinen EPSG-Code“ | Das Koordinatensystem wird nicht unterstützt |
| „hat ein vertikales Koordinatenreferenzsystem“ | Das vertikale System ist nicht EGM2008 |
| „Das Koordinatenreferenzsystem EPSG kann nicht erstellt werden“ | StereoSat kennt diesen Code nicht |

## Ein DOM erstellen

Die Erweiterung [DOM und dichte Punktwolke](extensiones/mds-y-nube-densa.md) berechnet das DOM eines
Stereopaars. Wenn die Option „Das DOM nach Abschluss der Berechnung laden“ aktiviert ist, lädt StereoSat
es in den Bereich „Ebenen“.
