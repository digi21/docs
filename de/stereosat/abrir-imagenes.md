# Bilder öffnen
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat öffnet Bilder von Ihrem Computer und aus einem Container in Azure Blob Storage (einem
Dateispeicher in der Microsoft-Cloud). Jedes geöffnete Bild erscheint im [Bereich „Ebenen“](panel-capas.md).

## Formate

| Format | Von Ihrem Computer | Über eine Webadresse (URL) |
|---|---|---|
| Gekacheltes TIFF (in quadratische Blöcke aufgeteilt) | Ja | Ja |
| COG (Cloud Optimized GeoTIFF, ein gekacheltes TIFF mit verkleinerten Auflösungsstufen) | Ja | Ja |
| Streifen-TIFF (in Zeilen aufgeteilt) | Ja, nach Konvertierung in ein COG | Nein |
| JPEG 2000 (`.jp2`, `.j2k`) | Ja, nach Konvertierung in ein COG | Nein |
| DIMAP-Produkt (Auslieferungsformat für Bilder wie Pléiades; geöffnet wird die Datei `DIM_*.XML`) mit JPEG-2000-Bildern | Ja, nach Konvertierung in ein COG | Nein |

Die Abtastwerte müssen vorzeichenlose Ganzzahlen mit 8 oder 16 Bit sein (12 Bit bei JPEG-Komprimierung).

## RPC-Koeffizienten

Für ein Stereopaar benötigen beide Bilder ihre rationalen Polynomkoeffizienten (RPC), das Modell, das
jedem Pixel einen Geländepunkt zuordnet. StereoSat sucht sie in:

- dem Bild selbst (TIFF-Tag 50844);
- den Dateien `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` und `DIM_*.xml` im selben Ordner.

Wenn StereoSat die RPC eines Bildes im Stereopaar nicht findet, fordert es Sie auf, die Datei auszuwählen.
Liegt neben dem Bild eine Datei `<nombre de la imagen>.digi3d_rpcba`, wendet StereoSat diese Korrektur auf
die RPC an. Diese Datei wird von der [RPC-Blockausgleichung](extensiones/ajuste-en-bloque-de-rpc.md) erstellt.

## Dateien von Ihrem Computer öffnen

1. Klicken Sie im Bereich „Ebenen“ auf „Bilder hinzufügen…“.
2. Wählen Sie eine oder mehrere Dateien aus.
3. Klicken Sie im Dateiauswahldialog auf „Öffnen“.

Wenn in der Mitte des Fensters noch kein Bild angezeigt wird:

- Bei einer Datei zeigt StereoSat dieses Bild an.
- Bei zwei Dateien zeigt StereoSat sie als Stereopaar an: Die erste ist das Bild für das linke Auge,
  die zweite das Bild für das rechte Auge.
- Bei drei oder mehr Dateien zeigt StereoSat das erste Bild an und fügt die übrigen zur Liste im Bereich
  „Ebenen“ hinzu.

Wenn bereits ein Bild oder Stereopaar angezeigt wird, bleibt die Ansicht erhalten: StereoSat fügt die neuen
Bilder zur Liste im Bereich „Ebenen“ hinzu. Um sie anzuzeigen, verwenden Sie die Schaltflächen in ihrer Zeile
(siehe [Bereich „Ebenen“](panel-capas.md)).

Der Befehl „Bild öffnen…“ im [Befehlsfeld](cuadro-de-comandos.md) öffnet denselben Dateiauswahldialog
wie „Bilder hinzufügen…“.
Der Befehl „Stereopaar öffnen…“ fragt nacheinander nach zwei Dateien: zuerst nach dem linken, dann nach dem
rechten Bild.

Eine lokale TIFF-Datei mit einem einzigen 32-Bit-Gleitkommaband wird als
[digitales Oberflächenmodell](modelos-digitales-de-superficies.md) geladen, nicht als Bild.

## Ein Streifen-TIFF konvertieren

StereoSat zeigt das Dialogfeld „TIFF in ein COG konvertieren?“ an. Die Originaldatei bleibt unverändert.

1. Klicken Sie auf „Konvertieren“, um `<nombre>_cog.tif` im Ordner des Bildes zu erstellen, oder auf
   „Speicherort wählen…“, um die Datei in einem anderen Ordner zu speichern.
2. Warten Sie, bis die Konvertierung abgeschlossen ist. StereoSat lädt die Kopie.

## Ein JPEG 2000 oder ein DIMAP-Produkt konvertieren

Beim erneuten Öffnen eines JPEG-2000-Bildes oder eines DIMAP-Produkts verwendet StereoSat das vorhandene
COG, sofern sich die Originaldateien nicht geändert haben.

1. Lesen Sie im Dialogfeld „Das JPEG-2000-Bild in ein COG konvertieren?“ den Pfad des COG, seine geschätzte
   Größe und den benötigten freien Speicherplatz.
2. Klicken Sie auf „Konvertieren“ oder „Speicherort wählen…“.
3. Verfolgen Sie den Fortschritt unter [Hintergrundaufgaben](tareas-en-segundo-plano.md).

Die Konvertierungen werden nacheinander ausgeführt. Die Teile eines DIMAP-Produkts bilden ein einziges Bild.
Bei einem Stereopaar lädt StereoSat beide Bilder, sobald beide Konvertierungen abgeschlossen sind.
„Konvertieren“ ist deaktiviert, wenn das Ziel ungültig ist. Das Dialogfeld zeigt den Grund an, etwa
unzureichenden Speicherplatz auf dem Laufwerk.

## Über eine Webadresse öffnen

Der Link muss zu einem öffentlichen Container führen oder eine SAS (Shared Access Signature, eine im Link
enthaltene, zeitlich begrenzte Zugriffsberechtigung) enthalten, die das Lesen und Auflisten erlaubt.
Der Link kann auf einen Ordner im Container verweisen.

1. Klicken Sie im Bereich „Ebenen“ auf „Von URL hinzufügen…“.
2. Fügen Sie den Link unter „Link des Containers“ ein.
3. Klicken Sie auf „Bilder anzeigen“. Die Listen zeigen die Dateien mit den Endungen `.tif` und `.tiff` an.
4. Wählen Sie das linke und das rechte Bild aus. Um nur ein Bild zu laden, wählen Sie unter „Rechtes Bild“ die
   Option „(keines)“.
5. Klicken Sie auf „Öffnen“.

Der Befehl „Bild von URL öffnen…“ zeigt das Dialogfeld mit einer Bilderliste an.
Der Befehl „Stereopaar von URL öffnen…“ zeigt das Dialogfeld mit getrennten Listen für das linke und
das rechte Bild an. StereoSat speichert die SAS weder im Protokoll noch in den Einstellungen.

## Fehlermeldungen

| Meldung | Was Sie tun können |
|---|---|
| „Die Zugriffssignatur des Links ist am … abgelaufen. Fordere einen neuen Link an.“ | Fordern Sie beim Eigentümer des Containers einen neuen Link an |
| „Die Zugriffssignatur muss das Lesen und Auflisten erlauben (sp=rl).“ | Fordern Sie einen Link mit Lese- und Auflistungsberechtigung an |
| „Der Container enthält keine .tif- oder .tiff-Bilder.“ | Prüfen Sie den Ordner, auf den der Link verweist |
| „Das Bild ist nicht gekachelt“ | Konvertieren Sie ein entfernt gespeichertes Bild in ein COG und laden Sie es in den Container hoch |
| „RPC-Koeffizienten nicht gefunden“ | Kopieren Sie die RPC-Datei in den Ordner des Bildes oder wählen Sie sie aus, wenn StereoSat Sie dazu auffordert |
| „Die Bilder überlappen sich nicht“ | Wählen Sie zwei Bilder aus, die dasselbe Gelände abdecken |
| „Die beiden Bilder sind dieselbe Datei“ | Wählen Sie zwei unterschiedliche Bilder aus |
| „Nicht unterstützte Komprimierung“, „Nicht unterstütztes Farbmodell“ oder „Nicht unterstütztes Abtastwertformat“ | Konvertieren Sie das Bild in ein unterstütztes Format |

Wenn die SAS abläuft, während das Bild geöffnet ist, fordert StereoSat einen neuen Link für denselben Container an.
