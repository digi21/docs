# Bereich „Ebenen“
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

Der Bereich „Ebenen“ enthält die geladenen Bilder und [digitalen
Oberflächenmodelle](modelos-digitales-de-superficies.md) (DOM, Höhenraster). Hier wählen Sie aus, welches Bild
jedes Auge sieht.

![Bereich „Ebenen“ mit markiertem linkem und rechtem Bild, einem dritten, nicht markierten Bild und einem DOM](../images/stereosat-capas.png)

## Schaltflächen

| Schaltfläche | Aktion |
|---|---|
| „Bilder hinzufügen…“ | Öffnet Dateien von Ihrem Computer (siehe [Bilder öffnen](abrir-imagenes.md)) |
| „Von URL hinzufügen…“ (Wolkensymbol) | Öffnet Bilder aus einem Container in Azure Blob Storage |

## Zeile eines Bildes

| Element | Aktion |
|---|---|
| Kontrollkästchen („Bild ein- oder ausblenden“) | Zeigt das Bild an oder blendet es aus; es bleibt geladen |
| Name und Größe in Pixeln | Zeigt beim Verweilen des Mauszeigers den Pfad oder die Webadresse ohne Zugriffssignatur an |
| „L“ („Bild für das linke Auge“) | Wählt das Bild für das linke Auge aus |
| „R“ („Bild für das rechte Auge“) | Wählt das Bild für das rechte Auge aus |
| „×“ („Bild entfernen“) | Entfernt das Bild aus der Liste der geladenen Bilder; die Datei wird nicht gelöscht |

## Ein Stereopaar bilden

1. Klicken Sie beim Bild für das linke Auge auf „L“.
2. Klicken Sie beim Bild für das rechte Auge auf „R“.

StereoSat zeigt das Stereopaar an. Jede Markierung kann höchstens einem Bild zugewiesen sein, und jedes
Bild kann höchstens eine Markierung haben. Bei nur einer Markierung zeigt StereoSat nur das markierte Bild
an. Lässt sich das Paar nicht bilden (weil einem Bild die rationalen Polynomkoeffizienten, RPC, fehlen oder
die beiden Bilder sich nicht überlappen), zeigt StereoSat den Grund an und nimmt die letzte Zuweisung
von „L“ oder „R“ zu einem Bild zurück.
Wenn Sie ein Bild des Paars aus dem Bereich entfernen, zeigt StereoSat nur noch das andere an.

## Kontextmenü eines Bildes

Klicken Sie mit der rechten Maustaste auf die Zeile.

| Eintrag | Aktion |
|---|---|
| „Zoom auf Ausdehnung“ | Passt die Ansicht an das Fenster an; ist verfügbar, wenn das Bild angezeigt wird |
| „Einzeln anzeigen“ | Zeigt das Bild ohne Stereopaar an |
| „Bandreihenfolge“ | Legt die Bedeutung der einzelnen Bänder fest; erscheint bei Bildern mit 2 oder mehr Bändern |
| „Eigenschaften…“ | Zeigt den Pfad oder die URL, die Größe, die Pyramidenstufen (verkleinerte Kopien des Bildes), die Bänder, die Bits pro Abtastwert und die Herkunft der RPC an |

Ein Doppelklick auf die Zeile führt „Zoom auf Ausdehnung“ aus, wenn das Bild bereits angezeigt wird.
Andernfalls wird es einzeln angezeigt.

## Bandreihenfolge

Ein Band ist einer der Kanäle eines multispektralen Bildes, zum Beispiel Rot oder nahes Infrarot.
StereoSat erkennt die Bänder anhand der Metadaten. Hat das Bild keine Metadaten, nimmt es eine Reihenfolge
an: bei einem Bild mit 4 Bändern Blau, Grün, Rot und Infrarot. Wenn die Farben nicht stimmen, ändern Sie die Reihenfolge:

1. Klicken Sie mit der rechten Maustaste auf das Bild.
2. Wählen Sie „Bandreihenfolge“.
3. Wählen Sie eine Option.

Die erste Option beginnt mit „Automatisch“ und zeigt die erkannte Reihenfolge sowie deren Herkunft an.
Die weiteren Optionen hängen von der Anzahl der Bänder ab:

| Bänder | Optionen |
|---|---|
| 2 | „Graustufen, Transparenz“ und „Zwei Bänder“ |
| 4 | „Rot, Grün, Blau, Nahes Infrarot 1“, „Blau, Grün, Rot, Nahes Infrarot 1“, „Rot, Grün, Blau, Transparenz“ und „Nicht identifiziert“ |
| 8 | „WorldView“ (gefolgt von den zugehörigen Bändern) und „Nicht identifiziert“ |
| Andere Anzahl, 3 oder mehr | „Nicht identifiziert“ |

StereoSat verwendet die Bandnamen „Küstenblau“, „Blau“, „Grün“, „Gelb“, „Rot“, „Rotkante“,
„Nahes Infrarot 1“, „Nahes Infrarot 2“, „Panchromatisch“ und „Transparenz“. Ein Band mit unbekannter
Funktion heißt „Band“, gefolgt von seiner Nummer. StereoSat merkt sich die Auswahl für dieses Bild.
„Automatisch“ löscht die für das ausgewählte Bild gespeicherte Bandreihenfolge. Welche Bänder auf dem Bildschirm zu sehen sind, wählen Sie
über die Schaltfläche [„Bänder“](pestana-inicio/imagen.md).

## Zeile eines DOM

Die DOM erscheinen unterhalb der Bilder in der Reihenfolge, in der sie geladen wurden. Jede Zeile zeigt
den Namen, die Größe in Rasterzellen, die Kantenlänge einer Zelle in Metern und die Schaltfläche „×“
(„DOM entfernen“). StereoSat stellt die DOM nicht grafisch dar.
