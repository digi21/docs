# Möss
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

I avsnittet ”Möss” tilldelar du varje ansluten mus eller styrkula en funktion. En andra enhet kan styra
markörens höjd, alltså höjden på terrängpunkten vid mätmärket i mitten, medan huvudenheten flyttar bilden.
Med en enda mus ändrar funktionen ”XYZ-mus” höjden med mushjulet. Funktionen gäller medan
[”Flytta bilden med musen”](../pestana-inicio/raton.md) är aktiverat; mushjulet på en XYZ-mus ändrar
höjden även när det läget inte är aktiverat.

## Tilldela en funktion

1. Välj enheten under ”Mus”.
2. Välj dess funktion under ”Funktion”.

| Funktion | Vad enheten gör |
|---|---|
| ”XY-mus: flyttar markören” (standard) | Flyttar bilden; mushjulet ändrar zoomnivån |
| ”XYZ-mus: flyttar markören och mushjulet ändrar dess höjd” | Flyttar bilden; mushjulet höjer och sänker markören |
| ”Z-mus: horisontella rörelser ändrar markörens höjd” | Horisontella rörelser höjer och sänker markören |
| ”Z-mus: vertikala rörelser ändrar markörens höjd” | Vertikala rörelser höjer och sänker markören |

En Z-mus flyttar inte bilden. En enhet som inte är ansluten visas som ”(inte ansluten)”.

## Ändra zoomnivån med en XYZ-mus

När du väljer ”XYZ-mus” visas ett meddelande under ”Funktion” som påminner om att mushjulet inte längre
ändrar zoomnivån. Så här ändrar du den:

- Klicka på ”Zooma in” eller ”Zooma ut” i gruppen [”Zoom”](../pestana-inicio/zoom.md).
- Tryck på Page Down för att zooma in eller Page Up för att zooma ut. Du kan ändra tangenterna under
  [”Kortkommandon”](atajos.md); meddelandet visar vilka som är tilldelade.
- Håll ned Skift och rulla mushjulet.

## Höjdsteg per räknesteg

”Höjdsteg per räknesteg” är tillgängligt för en Z-mus. Det anger hur mycket höjden ändras per räknesteg
från musens sensor (den rörelseenhet som enheten skickar), uttryckt i steg. Ett steg motsvarar
höjdändringen för ett hack på mushjulet. Värden från -100 till 100 tillåts, inklusive gränserna;
standardvärdet är 1. Ett negativt värde vänder riktningen.

## Mushjul

| Situation | Mushjul | Skift + mushjul |
|---|---|---|
| XY-mus, med ett stereopar | Zoom | Markörens höjd |
| XYZ-mus eller Z-mus, med ett stereopar | Markörens höjd | Zoom |
| Utan stereopar | Zoom | Zoom |

När ett stereopar är öppet och musen inte är infångad kan StereoSat inte avgöra vilken mus mushjulsrörelserna kommer från: om en av de anslutna mössen är en XYZ-mus ändrar mushjulet på varje mus markörens höjd.

Faktorn ”Z-hastighet” under [”Hastighetsinställningar”](../pestana-inicio/raton.md) multiplicerar
höjdändringen.

## Visa meddelandet om musinfångning

”Visa meddelandet om musinfångning” är aktiverat som standard och visar över bilden hur du avslutar
musinfångningen och hur du tillfälligt frigör musen med Ctrl.
