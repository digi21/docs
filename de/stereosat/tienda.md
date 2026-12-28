# Store
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

Über den Bereich „Store“ installieren Sie [Erweiterungen](extensiones/README.md) von stereosat.xyz, die
StereoSat um Funktionen ergänzen. Standardmäßig ist der Bereich am rechten Fensterrand ausgeblendet. Öffnen
Sie ihn über seine Registerkarte „Store“ oder mit dem Befehl `store` im
[Befehlsfeld](cuadro-de-comandos.md). Eine Internetverbindung ist erforderlich.

![Bereich „Store“ mit der Liste der Erweiterungen und der Detailansicht einer Erweiterung](../images/stereosat-tienda.png)

## Liste und Detailansicht

Die Liste ist in „Installiert“ und „Verfügbar“ unterteilt. Wenn Sie eine Erweiterung auswählen, erscheint
ihre Detailansicht mit den Registerkarten „Details“, „Anleitung“ und „Neuigkeiten“.

| Bedienelement | Aktion |
|---|---|
| „Erweiterungen suchen“ | Filtert die Liste |
| „Mit einem Zugangscode suchen“ | Zeigt eine verborgene Erweiterung anhand des Codes aus 20 Buchstaben und Ziffern oder des Links an, den Sie von ihrem Entwickler erhalten haben |
| „Katalog aktualisieren“ | Lädt die Liste erneut herunter |
| „Laufenden Vorgang abbrechen“ | Stoppt das Herunterladen oder die Installation |
| „Details schließen“ | Kehrt zur Liste zurück |
| „Seite auf stereosat.xyz anzeigen“ | Öffnet die Detailseite im Browser |

## Eine Erweiterung installieren

1. Wählen Sie die Erweiterung.
2. Klicken Sie auf „Installieren“.
3. Bestätigen Sie im Dialog „… installieren“. Die Erweiterung führt auf Ihrem Computer Code mit denselben
   Berechtigungen wie StereoSat aus; Digi21 prüft jede Version vor der Veröffentlichung.
4. Schließen Sie StereoSat und öffnen Sie es erneut. Erweiterungen werden beim Start geladen.

Die Erweiterungen werden unter `%LOCALAPPDATA%\StereoSat\extensions` installiert.

## Lizenz und Demo

Für eine kostenpflichtige Erweiterung muss auf diesem Computer eine Lizenz für das Modul der Erweiterung
aktiviert sein (siehe [„Lizenzen“](configuracion/licencias.md)). Einige Erweiterungen bieten eine kostenlose
Demo für eine bestimmte Anzahl von Tagen an.

1. Wählen Sie die Erweiterung.
2. Klicken Sie auf „Demo anfordern“.
3. Wenn der Dialog „Dieser Computer ist nicht aktiviert“ erscheint, fahren Sie fort: StereoSat öffnet die
   Registrierungsseite im Browser und zeigt den Code im Abschnitt „Lizenzen“ an. Bestätigen Sie die
   Registrierung. StereoSat fordert die Demo erneut an.
4. Falls die Erweiterung noch nicht installiert ist, installieren Sie sie. Starten Sie StereoSat neu.

Pro Konto und pro Computer ist nur eine Demo je Modul möglich.

Wenn Sie einen Befehl einer kostenpflichtigen Erweiterung ohne Lizenz für diese Erweiterung ausführen,
zeigt StereoSat „Lizenz erforderlich“ mit der Schaltfläche „Store öffnen“ an.

## Aktualisieren und deinstallieren

StereoSat sucht nach neuen Versionen und zeigt über dem Bild einen Hinweis mit der Schaltfläche „Store öffnen“ an.
Zum Aktualisieren klicken Sie auf „Version … installieren“ und starten StereoSat neu. Um eine Erweiterung zu
entfernen, klicken Sie auf „Deinstallieren“.

Betaversionen (Testversionen) installieren Sie mit „Betaversion … installieren“. Klicken Sie auf „Zur stabilen Version …
zurückkehren“, um die installierte Betaversion der Erweiterung durch ihre stabile Version zu ersetzen.

## Häufige Meldungen

| Meldung | Vorgehen |
|---|---|
| „Der Store-Katalog oder die Liste der zurückgezogenen Versionen konnte nicht von stereosat.xyz heruntergeladen werden.“ | Prüfen Sie die Verbindung und klicken Sie auf „Katalog aktualisieren“ |
| „Erfordert StereoSat … oder neuer“ | Klicken Sie auf „StereoSat im Microsoft Store aktualisieren“ |
| „Das heruntergeladene Paket stimmt nicht mit dem signierten Manifest überein; es wurde nicht installiert.“ | Installieren Sie die Erweiterung erneut |
| „Version … wurde nach dem Ende des Supports Ihrer Lizenz (…) veröffentlicht“ | Verlängern Sie den Support oder erwerben Sie eine neue Lizenz |
| „Lizenz aktiviert. Starten Sie StereoSat neu, um die Erweiterung zu laden.“ | Starten Sie StereoSat neu |
