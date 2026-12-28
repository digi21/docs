# Geoid
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

Im Abschnitt „Geoid“ laden Sie das EGM2008-Geoidgitter herunter. Das Geoid ist die Bezugsfläche für
orthometrische Höhen (die in Karten verwendeten Höhen). EGM2008 ist das Erdschwerefeldmodell von 2008 der
National Geospatial-Intelligence Agency (NGA). Das Gitter mit einer Auflösung von 1 Bogenminute belegt
933 MB (1 MB = 1.000.000 Bytes) und ist nicht in StereoSat enthalten.

Das Gitter wird benötigt, um:

- die EGM2008-Höhe des Cursors anzuzeigen (siehe [„Koordinaten“](coordenadas.md));
- ein [digitales Oberflächenmodell](../modelos-digitales-de-superficies.md) (DOM) mit EGM2008-Höhen zu verwenden;
- EGM2008-Höhen unter „Zu Koordinaten“ und in der Punktdatei der RPC-Blockausgleichung
  (RPC sind rationale Polynomkoeffizienten) einzugeben.

## Herunterladen

1. Klicken Sie auf „Herunterladen“.
2. Bestätigen Sie „EGM2008-Gitter herunterladen?“.
3. Verfolgen Sie den Fortschritt in diesem Abschnitt oder unter [Hintergrundaufgaben](../tareas-en-segundo-plano.md).
   Klicken Sie auf „Abbrechen“, um den Download zu stoppen.

Der Status wechselt von „Nicht heruntergeladen“ zu „Heruntergeladen (…)“. Das Gitter wird unter
`%LOCALAPPDATA%\StereoSat\Mallas` gespeichert.

## Löschen

1. Klicken Sie auf „Löschen“.
2. Bestätigen Sie „EGM2008-Gitter löschen?“. StereoSat zeigt dann keine EGM2008-Höhen mehr an.

## Fehler

| Meldung | Was Sie tun können |
|---|---|
| „Der Download ist fehlgeschlagen: …“ | Prüfen Sie die Verbindung und den freien Speicherplatz und laden Sie das Gitter erneut herunter |
| „die heruntergeladene Datei hat nicht die erwartete Größe. Laden Sie sie erneut herunter.“ | Laden Sie das Gitter erneut herunter |
| „der Server hat 60 Sekunden lang keine Daten gesendet. Versuchen Sie den Download erneut.“ | Versuchen Sie es später erneut |
| „Das Gitter konnte nicht gelöscht werden: …“ | Beheben Sie die in der Meldung genannte Ursache, etwa eine gerade verwendete Datei, und löschen Sie das Gitter erneut |
