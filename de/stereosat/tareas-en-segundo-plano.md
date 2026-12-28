# Hintergrundaufgaben
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Der Bereich „Hintergrundaufgaben“ unterhalb des Bildes zeigt länger dauernde Arbeiten an, die StereoSat
ausführt, während Sie das Programm weiter benutzen:

- die Umwandlung von JPEG 2000-Bildern und DIMAP-Produkten (einem Auslieferungsformat für Satellitenbilder) in COG
  (Cloud Optimized GeoTIFF);
- das Herunterladen des Geoidgitters EGM2008 (der Differenz zwischen ellipsoidischen Höhen und Höhen über dem
  Geoid);
- die Berechnungen der Erweiterungen: DOM (digitales Oberflächenmodell), Punktwolke und Orthofoto.

![Bereich „Hintergrundaufgaben“ mit einer abgeschlossenen, einer fehlgeschlagenen und einer laufenden Aufgabe](../images/stereosat-tareas.png)

Wenn keine Aufgaben vorliegen, zeigt der Bereich „Keine Hintergrundaufgaben“ an. Der Bereich macht auf sich
aufmerksam, wenn eine Aufgabe beginnt.

## Elemente einer Zeile

Jede Aufgabe hat einen Namen, einen Status, einen Fortschrittsbalken und eine Schaltfläche.

| Status | Bedeutung |
|---|---|
| Text der aktuellen Phase, zum Beispiel „COG wird geschrieben“ | Die Aufgabe läuft noch |
| „Wird abgebrochen…“ | Sie haben auf die Schaltfläche zum Abbrechen geklickt |
| „Aufgabe abgeschlossen“ | Die Aufgabe wurde erfolgreich beendet |
| „Abgebrochen“ | Die Aufgabe wurde abgebrochen |
| „Fehler: …“ | Die Aufgabe ist fehlgeschlagen; der Text nennt den Grund |

## Eine Aufgabe abbrechen oder entfernen

1. Klicken Sie bei einer laufenden Aufgabe auf „Abbrechen“, um sie zu stoppen. StereoSat löscht die
   temporären Dateien.
2. Klicken Sie bei einer beendeten Aufgabe auf „Entfernen“, um ihre Zeile zu entfernen.
3. Klicken Sie auf „Abgeschlossene Aufgaben entfernen“, um alle Zeilen mit nicht mehr laufenden Aufgaben zu entfernen.

StereoSat entfernt keine Zeile automatisch. Eine Abbruchanforderung, die während des Schreibens der Zieldateien eingeht, unterbricht das Schreiben
möglicherweise nicht. In diesem Fall wird die Aufgabe abgeschlossen und die Zieldateien werden geschrieben.

## StereoSat bei laufenden Aufgaben schließen

StereoSat zeigt den Dialog „StereoSat schließen?“ mit der Anzahl der laufenden Aufgaben an.

1. Klicken Sie auf „StereoSat geöffnet lassen“, um weiterzuarbeiten. Dies ist die Standardoption.
2. Klicken Sie auf „Aufgaben abbrechen und schließen“, um die Aufgaben zu stoppen. StereoSat wartet bis zu
   30 Sekunden auf deren Ende und zeigt „Die Hintergrundaufgaben werden vor dem Schließen von StereoSat abgebrochen…“ an.
