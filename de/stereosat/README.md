# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat ist ein kostenloses Programm für Windows zum Betrachten stereoskopischer Satellitenbildpaare. Ein
Stereopaar besteht aus zwei Bildern desselben Geländes, die von unterschiedlichen Positionen aus aufgenommen wurden.
StereoSat liest die rationalen Polynomkoeffizienten (RPC, das mathematische Modell, das jeden Bildpixel einem
Geländepunkt zuordnet) beider Bilder, berechnet die Geometrie des Paars und zeigt für jedes Auge ein Bild an.

![StereoSat-Fenster mit einem als Anaglyph geöffneten Stereopaar, dem Bereich „Ebenen“ links und den Koordinaten über dem Bild](../images/stereosat-ventana.jpg)

## Voraussetzungen

- Windows 10 Version 2004 (Build 19041) oder höher, 64 Bit.
- Grafikkarte mit Unterstützung für Direct3D 11.
- Internetverbindung zum Öffnen von Bildern über eine Webadresse, Herunterladen des Geoidgitters, Öffnen
  von Karten, Installieren von Erweiterungen und Aktivieren von Lizenzen.

Die Benutzeroberfläche ist auf Deutsch, Katalanisch, Spanisch, Baskisch, Finnisch, Französisch, Galicisch, Englisch, Italienisch, Portugiesisch und Schwedisch verfügbar.
StereoSat verwendet die Sprache von Windows. Ist diese keine der neun Sprachen, verwendet es Englisch.

## Bereiche des Fensters

| Bereich | Inhalt | Seite |
|---|---|---|
| Menüband | Die Registerkarte „Start“ und die Registerkarten der installierten Erweiterungen | [Registerkarte „Start“](pestana-inicio/README.md) |
| Titelleiste | Die Schaltfläche „Support-Ticket erstellen“, die Schaltfläche „Tutorial anzeigen“ mit einem Fragezeichen und die Schaltfläche „Einstellungen“ mit einem Zahnrad | [Einstellungen](configuracion/README.md) |
| Bereich „Ebenen“ | Die geladenen Bilder und digitalen Oberflächenmodelle | [Bereich „Ebenen“](panel-capas.md) |
| Bildbereich in der Mitte | Das Bild oder Stereopaar und die Koordinaten des Cursors | [Erste Schritte](primeros-pasos.md) |
| Bereich „Hintergrundaufgaben“ | Der Fortschritt von Konvertierungen, Downloads und Berechnungen | [Hintergrundaufgaben](tareas-en-segundo-plano.md) |
| Bereich „Store“ | Die Installation von Erweiterungen | [Store](tienda.md) |

StereoSat speichert beim Schließen des Fensters die Anordnung der Bereiche und stellt sie beim Start wieder her.

## Hilfe mit der Taste F1

Die Taste F1 führt den Befehl `help` aus. Dieser öffnet im Standardbrowser die Hilfeseite zum aktiven
Element der Benutzeroberfläche in deren Sprache. Zum Beispiel:

- Wenn der Bereich „Ebenen“ aktiv ist, öffnet F1 die Hilfeseite zum Bereich „Ebenen“.
- Wenn das Einstellungsfenster aktiv ist, öffnet F1 die Hilfeseite zum ausgewählten Abschnitt.
- Wenn ein Dialogfeld oder Bereich eines Befehls geöffnet ist, öffnet F1 die Hilfeseite zu diesem Befehl.
- Wenn die Registerkarte „Start“ aktiv ist und kein anderes Element, öffnet F1 die Hilfeseite zur Registerkarte „Start“.

Gibt es keine Hilfeseite zum aktiven Element der Benutzeroberfläche, öffnet F1 diese Startseite. Um eine andere Taste zu verwenden,
ändern Sie die Tastenkombination für den Befehl `help` unter [Tastenkombinationen](configuracion/atajos.md).

## Technischer Support

Um Digi21 eine Frage zu stellen oder ein Problem zu melden, klicken Sie in der Titelleiste links neben dem Fragezeichen
auf die Schaltfläche „Support-Ticket erstellen“. Die Schritte finden Sie unter
[Ein Problem melden](configuracion/acerca-de.md#ein-problem-melden).

## Inhaltsverzeichnis

- [Erste Schritte](primeros-pasos.md)
- [Bilder öffnen](abrir-imagenes.md)
- [Bereich „Ebenen“](panel-capas.md)
- [Digitale Oberflächenmodelle](modelos-digitales-de-superficies.md)
- [Registerkarte „Start“](pestana-inicio/README.md)
- [Befehlsfeld](cuadro-de-comandos.md)
- [Hintergrundaufgaben](tareas-en-segundo-plano.md)
- [Store](tienda.md)
- [Einstellungen](configuracion/README.md)
- [Erweiterungen](extensiones/README.md)

## Dateien von StereoSat

| Datei oder Ordner | Inhalt |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Die Einstellungen |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | Die Anordnung der Bereiche |
| `%LOCALAPPDATA%\StereoSat\` | Das Geoidgitter, die installierten Erweiterungen und ihre Daten sowie die Nutzungsberechtigung |
| `%TEMP%\StereoSat.WinUI.log` | Das Fehlerprotokoll; senden Sie es mit, wenn Sie ein Problem melden |

Bei der über Microsoft Store installierten Version kann Windows `%APPDATA%` und `%LOCALAPPDATA%` in den
Datenordner der Anwendung umleiten.
