# Lizenzen
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

Im Abschnitt „Lizenzen“ registrieren Sie diesen Computer in Ihrem Konto auf stereosat.xyz und sehen,
für welche Module er Lizenzen hat. Kostenpflichtige [Erweiterungen](../extensiones/README.md) benötigen
eine Lizenz auf dem Computer. Ohne kostenpflichtige Erweiterungen benötigt StereoSat keine Lizenz.

## Den Computer registrieren

1. Klicken Sie auf „Diesen Computer aktivieren“ (oder auf „Lizenzen auf diesem Computer aktivieren“, wenn
   bereits eine Nutzungsberechtigung gespeichert ist).
2. Geben Sie auf der Seite im Browser den Code ein, der in diesem Abschnitt angezeigt wird, und genehmigen
   Sie die Registrierung. Falls sich die Seite nicht öffnet, klicken Sie auf „Registrierungsseite öffnen“.

Die Schaltfläche „Registrierung abbrechen“ bricht das Warten auf die Genehmigung der Registrierung auf
stereosat.xyz ab. Die Nutzungsberechtigung wird an einen
Schlüssel dieses Computers gebunden, der durch das Trusted Platform Module (TPM, einen Sicherheitschip)
oder, falls keines vorhanden ist, durch Windows geschützt wird.

## Die Lizenzen verwenden

StereoSat erneuert die Nutzungsberechtigung automatisch, wenn weniger als ein Drittel ihrer Gültigkeitsdauer
verbleibt. Der Computer muss sich vor dem in diesem Abschnitt angezeigten Datum mit stereosat.xyz verbinden.

| Schaltfläche | Aktion |
|---|---|
| „Nutzungsberechtigung erneuern“ | Erneuert sie sofort, zum Beispiel nach dem Kauf einer Lizenz |
| „Meine Lizenzen auf stereosat.xyz“ | Öffnet Ihre Lizenzen im Browser |

Die Liste „Lizenzierte Module auf diesem Computer“ zeigt für jedes Modul den Typ (Kauf, Miete oder Demo),
bis wann es genutzt werden kann („Nutzung vor dem … erlaubt“) und bis zu welchem Veröffentlichungsdatum
neue Versionen abgedeckt sind („bis einschließlich … veröffentlichte Versionen“). Starten Sie StereoSat
nach dem Aktivieren einer Lizenz neu, um die Erweiterung zu laden.

## Meldungen

| Meldung | Was Sie tun können |
|---|---|
| „Auf diesem Computer ist keine Nutzungsberechtigung gespeichert; registrieren Sie den Computer auf stereosat.xyz.“ | Registrieren Sie den Computer |
| „Der Computer muss sich mit stereosat.xyz verbinden, um seine Nutzungsberechtigung zu erneuern.“ | Verbinden Sie den Computer mit dem Internet und klicken Sie auf „Nutzungsberechtigung erneuern“ |
| „Die Registrierung wurde auf stereosat.xyz abgelehnt.“ oder „Der Code ist abgelaufen, bevor die Registrierung genehmigt wurde.“ | Registrieren Sie den Computer erneut |
| „Die Nutzungsberechtigung konnte nicht bei stereosat.xyz erneuert werden. …“ | StereoSat versucht automatisch erneut, die Nutzungsberechtigung zu erneuern; klicken Sie auf „Nutzungsberechtigung erneuern“, um es jetzt erneut zu versuchen |
| „Windows konnte den Schlüssel dieses Computers weder erstellen noch öffnen. Der Computer kann daher keine Lizenzen verwenden.“ | Schreiben Sie an soporte@digi21.net |

Die Nutzungsberechtigung wird unter `%LOCALAPPDATA%\StereoSat\argos` gespeichert.
