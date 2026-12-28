# RPC-Blockausgleichung
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

Die Erweiterung „RPC-Blockausgleichung“ korrigiert die rationalen Polynomkoeffizienten (RPC, das Modell,
das jedes Pixel mit einem Geländepunkt verknüpft) beider Bilder des Paares, damit sie mit bekannten Punkten
übereinstimmen. Sie verwendet Passpunkte (mit bekannten Koordinaten) und Verknüpfungspunkte (dasselbe in
beiden Bildern gemessene Detail ohne bekannte Geländekoordinaten). Sie benötigt ein Paar lokaler Bilder mit RPC und eine
[Lizenz](README.md).

![Bereich „RPC-Blockausgleichung“ mit den gemessenen Punkten und der Residuentabelle](../../images/stereosat-ajuste-rpc.png)

## Die Punktdatei vorbereiten

Ein Punkt pro Zeile: Name, X, Y, Z und, falls gewünscht, eine Beschreibung. Die Felder werden durch
Leerzeichen, Tabulatoren, Kommas, Semikolons oder Gleichheitszeichen getrennt; Zahlen verwenden einen
Dezimalpunkt. Die Dateien können `.txt`, `.csv` oder `.xyz` sein, in UTF-8 oder Windows-1252. Zwei Punkte
dürfen nicht denselben Namen haben.

## Ausgleichen

1. Öffnen Sie ein Bildpaar und klicken Sie auf der Registerkarte „Ausgleichung“ in der Gruppe „Orientierung“
   auf „RPC-Blockausgleichung“. Der Bereich öffnet sich rechts.
2. Wählen Sie unter „Koordinatensystem der Datei“ „Projiziert (UTM) + ellipsoidische Höhe“,
   „Projiziert (UTM) + EGM2008-Höhe“ oder „Geografisch WGS 84 + ellipsoidische Höhe“ aus. UTM ist die
   universelle transversale Mercator-Projektion, WGS 84 das weltweite geodätische System von 1984 und
   EGM2008 das Geoid des Schwerefeldmodells von 2008, für das das [Gitter](../configuracion/geoide.md)
   benötigt wird.
3. Klicken Sie unter „Punktdatei“ auf „Punktdatei öffnen…“ und wählen Sie die Datei aus.
4. Aktivieren Sie [„Bild mit Maus verschieben“](../pestana-inicio/raton.md) (Leertaste).
5. Wählen Sie einen Punkt aus, klicken Sie auf „Messen“, richten Sie die Markierung in Lage und Höhe auf
   das Detail aus und drücken Sie die linke Maustaste.
6. Wiederholen Sie dies für die übrigen Punkte. Für einen Verknüpfungspunkt klicken Sie auf
   „Verknüpfungspunkt hinzufügen“ und messen ihn.
7. Prüfen Sie die Residuen.
8. Klicken Sie auf „Anwenden“ und bestätigen Sie „RPC-Korrekturen ersetzen“.

## Schaltflächen und Optionen des Bereichs

| Steuerelement | Aktion |
|---|---|
| „Messen“ | Misst den ausgewählten Punkt |
| „Verknüpfungspunkt hinzufügen“ | Misst einen neuen Verknüpfungspunkt |
| „Messung entfernen“ | Löscht die Messung; ein Verknüpfungspunkt wird entfernt |
| „Überspringen“ | Wählt den nächsten Passpunkt aus, ohne zu messen |
| „Größtes Bildresiduum“ | Geht zum Punkt mit dem größten Fehler in Pixeln in einem der Bilder |
| „Größtes Geländeresiduum“ | Geht zum Passpunkt mit dem größten Fehler in Metern |
| „Bericht speichern…“ | Speichert einen Textbericht (vorgeschlagen wird `informe-ajuste-en-bloque-de-rpc.txt`) |
| „Anwenden“ | Schreibt die Korrekturen, zeigt das Bildpaar erneut an und beendet den Befehl |
| „Den nächsten Passpunkt automatisch auswählen und seine Messung anfordern“ | Standardmäßig aktiviert |

Die Tabelle zeigt den „Name“, den „Typ“ („Passpunkt“ oder „Verknüpfung“), ob der Punkt „Gemessen“ ist,
die Pixelposition in jedem Bild („Zeile L (px)“, „Sp. L (px)“, „Zeile R (px)“ und „Sp. R (px)“; L steht
für links und R für rechts) sowie die Koordinaten „Ost (m)“, „Nord (m)“ und „h (m)“ (Ostwert, Nordwert
und ellipsoidische Höhe). „Residuen“ fasst den Mittelwert, den Höchstwert und den RMS (die Wurzel aus dem
Mittelwert der Quadrate) zusammen.

## Welche Parameter ausgeglichen werden

| Gemessene Punkte | Ausgleichung |
|---|---|
| Nur Verknüpfungspunkte, weniger als 3 | Das linke Bild wird nicht ausgeglichen; das rechte wird nur verschoben |
| Ein Passpunkt und mindestens ein Verknüpfungspunkt | Nur die Verschiebung (A0, B0) jedes Bildes |
| Nur Verknüpfungspunkte, 3 oder mehr, oder andere Fälle | Alle Parameter |

## Ausgabedateien

„Anwenden“ schreibt `<nombre de la imagen>.digi3d_rpcba` neben jedes Bild. StereoSat liest die Datei bei
jedem Öffnen des Bildes. Um die Korrektur zu entfernen, löschen Sie beide Dateien. Die Messsitzung wird
gespeichert und beim Öffnen desselben Bildpaars wiederhergestellt.

## Häufige Meldungen

| Meldung | Was Sie tun können |
|---|---|
| „Die Ausgleichung erfordert lokale Bilder: Ein Bild des Paares ist ein Remotebild.“ | Laden Sie die Bilder herunter und öffnen Sie sie von Ihrem Computer |
| „Die Punktdatei … konnte nicht gelesen werden: …“ | Korrigieren Sie die Datei, zum Beispiel doppelte Namen |
| „… Zeilen der Punktdatei sind keine Passpunkte (jeder Punkt benötigt Name, X, Y und Z) und wurden ignoriert.“ | Prüfen Sie diese Zeilen |
| „Kein Ergebnis: Die Berechnung ist nicht konvergiert.“ | Prüfen Sie die Messungen und das Koordinatensystem |
| „Es gibt kein gültiges Ergebnis zum Anwenden.“ | Messen Sie Punkte, bis ein Ergebnis vorliegt |
| „… Passpunkte können nicht in das Koordinatensystem des Bildpaars umgerechnet werden (Breiten- oder Längengrad außerhalb des gültigen Bereichs oder keine Umrechnung verfügbar) und werden nicht verwendet: …“ | Prüfen Sie das ausgewählte System |
