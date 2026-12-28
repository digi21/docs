# Erweiterungen
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Eine Erweiterung ergänzt StereoSat um zusätzliche Funktionen. Sie installieren sie über den [Store](../tienda.md).
Die drei Erweiterungen von Digi21 sind kostenpflichtig, benötigen eine Lizenz und bieten eine Demo für
7 Tage. Jede erstellt eine eigene Registerkarte im Menüband.

| Erweiterung | Was sie berechnet | Registerkarte | Seite |
|---|---|---|---|
| DOM und dichte Punktwolke | Das digitale Oberflächenmodell (DOM, ein Höhenraster) und eine Punktwolke des von beiden Bildern abgedeckten Geländes | „DOM“ | [DOM und dichte Punktwolke](mds-y-nube-densa.md) |
| Orthofoto | Ein um Perspektiv- und Reliefeinflüsse korrigiertes Bild, das sich über eine Karte legen lässt | „Orthofoto“ | [Orthofoto](ortofoto.md) |
| RPC-Blockausgleichung | Korrekturen der rationalen Polynomkoeffizienten (RPC) beider Bilder anhand gemessener Punkte | „Ausgleichung“ | [RPC-Blockausgleichung](ajuste-en-bloque-de-rpc.md) |

Alle drei benötigen ein geöffnetes Bildpaar mit RPC.

## Eine Erweiterung installieren

1. Öffnen Sie den [Store](../tienda.md).
2. Wählen Sie die Erweiterung aus und klicken Sie auf „Installieren“.
3. Klicken Sie auf „Demo anfordern“ oder aktivieren Sie Ihre gekaufte Lizenz (siehe
   [„Lizenzen“](../configuracion/licencias.md)).
4. Schließen Sie StereoSat und öffnen Sie es erneut.

Die Registerkarte der Erweiterung erscheint im Menüband. Wenn Sie ihren Befehl ohne Lizenz ausführen,
zeigt StereoSat „Lizenz erforderlich“ an.

## Die Erweiterung auswählen

- Um aus dem Bildpaar ein DOM oder eine Punktwolke zu berechnen, verwenden Sie DOM und dichte Punktwolke.
- Für ein Bild, das sich über eine Karte legen lässt, verwenden Sie Orthofoto. Die Erweiterung Orthofoto kann das
  DOM verwenden, das DOM und dichte Punktwolke berechnet.
- Um die Lage der Bilder anhand von Passpunkten zu korrigieren, verwenden Sie RPC-Blockausgleichung, bevor
  Sie das DOM oder das Orthofoto berechnen.

Die Erweiterungen rechnen mit den Korrekturen, die die Ausgleichung in den Dateien `.digi3d_rpcba` speichert.
