# Gruppe „Gehe zu“
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

Die Gruppe „Gehe zu“ auf der Registerkarte „Start“ bewegt den Cursor, also den Geländepunkt an der mittigen
Messmarke, an eine Position. Beide Schaltflächen benötigen ein geöffnetes Paar und haben standardmäßig
keine Tastenkombination. Maßstab und Drehung der Ansicht bleiben unverändert.

## Zum Ursprung

„Zum Ursprung“ setzt den Cursor auf den Ursprungspunkt des Modells: den Referenzwert für Länge, Breite und
Höhe der rationalen Polynomkoeffizienten (RPC, das mathematische Modell des Bildes) des linken Bildes.

## Zu Koordinaten

![Dialogfeld „Zu Koordinaten“ mit den drei Koordinatensystemen und einer geöffneten Punktdatei](../../images/stereosat-ir-a-coordenadas.png)

1. Klicken Sie auf „Zu Koordinaten“.
2. Wählen Sie unter „Koordinatensystem“ eine Option.
3. Geben Sie die Koordinaten in das Textfeld mit der Beschriftung „X Y [Z]“ oder, bei geografischen Koordinaten,
   „Länge Breite [h]“ ein. Beim Öffnen enthält das Feld die aktuelle Cursorposition.
4. Klicken Sie auf „OK“.

| System | Eingabe |
|---|---|
| „Projiziert (UTM) + ellipsoidische Höhe“ | X (Ostwert), Y (Nordwert) und Z in Metern. UTM steht für Universale Transversale Mercator-Projektion |
| „Projiziert (UTM) + EGM2008-Höhe“ | X und Y in Metern und Z in Metern über dem Geoid EGM2008, dem Erdgravitationsmodell von 2008 |
| „Geografisch WGS 84 + ellipsoidische Höhe“ | Länge und Breite in Dezimalgrad im World Geodetic System 1984 (WGS 84) und Höhe in Metern |

Die ellipsoidische Höhe wird über dem WGS 84-Ellipsoid gemessen. Die Option EGM2008 ist deaktiviert, wenn Sie
das Geoidgitter unter [„Geoid“](../configuracion/geoide.md) noch nicht heruntergeladen haben.

Geben Sie 2 oder 3 Zahlen ein, getrennt durch Leerzeichen, Kommas, Semikolons oder Tabulatoren. Verwenden Sie
den Punkt als Dezimaltrennzeichen, da das Komma Zahlen voneinander trennt. Ohne die dritte Zahl behält der
Cursor seine aktuelle Höhe. Wenn „Z projizieren“ aktiviert ist und das Ziel eine Höhenangabe enthält,
übernimmt der Cursor diese Höhe.

Wenn die Koordinaten ungültig sind oder der Punkt außerhalb eines der Bilder liegt, bleibt der Dialog geöffnet
und zeigt den Grund in Rot an, zum Beispiel „Der Punkt … liegt außerhalb mindestens eines der beiden Bilder
des Paares.“ oder „Erwartet wurden 2 oder 3 Zahlen (X Y Z), gefunden wurden …“.

StereoSat merkt sich das zuletzt gewählte System.

## Einen Punkt aus einer Datei auswählen

1. Klicken Sie im Dialog auf „Punktdatei öffnen…“.
2. Wählen Sie eine Textdatei.
3. Klicken Sie auf einen Punkt in der Liste, die „Name“, X, Y, Z und „Beschreibung“ anzeigt. Seine Koordinaten
   werden in das Textfeld übernommen.
4. Prüfen Sie, ob „Koordinatensystem“ dem System der Datei entspricht. StereoSat rechnet die Koordinaten nicht um.
5. Klicken Sie auf „OK“.

Die Datei enthält einen Punkt pro Zeile mit Name, X, Y, Z und einer optionalen Beschreibung, getrennt durch
Leerzeichen, Tabulatoren, Kommas, Semikolons oder Gleichheitszeichen. Verwenden Sie den Dezimalpunkt.
StereoSat überspringt eine erste Kopfzeile und zeigt die Zeilennummern ungültiger Zeilen an. Beispiel:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
