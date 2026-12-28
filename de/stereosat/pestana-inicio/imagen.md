# Gruppe „Bild“
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

Die Gruppe „Bild“ auf der Registerkarte „Start“ ändert die Darstellung der Bilder. Die Dateien werden dabei
nicht verändert. Beide Schaltflächen öffnen beim Anklicken einen Bereich mit Bedienelementen.

## Bildanpassungen

![Aufgeklappter Bereich „Bildanpassungen“ mit Helligkeit, Kontrast und Gamma](../../images/stereosat-ajustes-de-imagen.png)

| Bedienelement | Wirkung |
|---|---|
| „Helligkeit (%)“ | Hellt auf oder dunkelt ab; von -100 bis einschließlich 100 |
| „Kontrast (%)“ | Vergrößert oder verringert den Unterschied zwischen hellen und dunklen Bereichen; von -100 bis 100 |
| „Gamma“ | Hellt die Mitteltöne auf oder dunkelt sie ab; von 0,1 bis 10 |
| „Negativ“ | Kehrt die Farben um |
| „Graustufen“ | Zeigt das Bild in Schwarz-Weiß |
| „Zurücksetzen“ | Entfernt alle Anpassungen |

Die Anpassungen gelten für beide Bilder und werden nicht gespeichert: StereoSat startet ohne Anpassungen.

## Bänder

Ein Band ist einer der Kanäle eines multispektralen Bildes. Unter „Bänder“ wählen Sie, welche Bänder auf dem
Bildschirm als Rot, Grün und Blau dargestellt werden.

![Aufgeklappter Bereich „Bänder“ mit ausgewählter Option „Falschfarben-Infrarot“](../../images/stereosat-bandas.png)

| Option | Darstellung | Voraussetzung |
|---|---|---|
| „Natürliche Farben“ | Die für das Auge sichtbaren Farben (Standardeinstellung) | Keine |
| „Falschfarben-Infrarot“ | Vegetation in Rottönen | 3 oder mehr Bänder mit nahem Infrarot, Rot und Grün |
| „Wasser und Küste“ | Details von Wasser und Küste | 3 oder mehr Bänder mit Grün, Blau und Küstenblau |
| „Einzelnes Band in Graustufen“ | Das in der Liste gewählte Band | 2 oder mehr Bänder |
| „Benutzerdefiniert“ | Die drei für Rot, Grün und Blau gewählten Bänder | 3 oder mehr Bänder |
| „Zurücksetzen“ | Kehrt zu „Natürliche Farben“ zurück | |

Transparenzbänder werden nicht mitgezählt. Optionen, die das Bild nicht unterstützt, sind deaktiviert.
Bei einem Paar müssen beide Bilder über die gewählten Bänder verfügen. Der Bereich zeigt an, woher die
Bandreihenfolge stammt:

- „Bandreihenfolge aus den Metadaten des Bildes gelesen.“
- „Bandreihenfolge im Bereich ‚Ebenen‘ festgelegt.“
- „Angenommene Bandreihenfolge. Zum Ändern mit der rechten Maustaste auf das Bild unter ‚Ebenen‘ klicken.“ Siehe
  [Bandreihenfolge](../panel-capas.md).

Ein Bild mit Rot, Grün und Blau hat weder Infrarot noch Küstenblau. Deshalb sind „Falschfarben-Infrarot“ und
„Wasser und Küste“ deaktiviert. Das Beispielmodell unter [Erste Schritte](../primeros-pasos.md) hat 8
Bänder und unterstützt alle Optionen.

So zeigen Sie andere Bänder an:

1. Klicken Sie auf „Bänder“.
2. Wählen Sie eine Option.
3. Wählen Sie bei „Einzelnes Band in Graustufen“ oder „Benutzerdefiniert“ die Bänder in den Listen.

Wenn bei der Anordnung „Anaglyphe“ die drei Kanäle nicht dasselbe Band zeigen, erhält jedes Auge ein anderes
Band. Dadurch lässt sich das Relief schlecht erkennen. Der Bereich weist darauf hin; klicken Sie auf
„In Graustufen anzeigen“, um „Graustufen“ zu aktivieren.

Die Auswahl bleibt erhalten, bis Sie StereoSat schließen. Bei Bildern mit 16 Bit passt StereoSat den
Kontrast jedes Bandes automatisch an.
