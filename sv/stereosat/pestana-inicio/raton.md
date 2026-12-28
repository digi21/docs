# Gruppen ”Mus”
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

Gruppen ”Mus” på fliken ”Start” styr hur du flyttar bilden och ändrar markörens höjd. Markören är
den punkt i terrängen som det fasta märket i mitten av bildområdet pekar ut.

## Flytta bilden med musen

Det här läget fångar musen: pekaren försvinner och musens rörelser flyttar bilden. Kortkommandot
är mellanslag.

1. Klicka på ”Flytta bilden med musen” eller tryck på mellanslag.
2. Flytta musen. Märket förflyttar sig över bilden i musens riktning.
3. Tryck på mellanslag eller Esc för att inaktivera musinfångningen.

| Åtgärd när musen är infångad | Resultat |
|---|---|
| Rulla mushjulet | Ändrar zoom; med ett stereopar och en XYZ-mus ändras markörens höjd |
| Skift + mushjul, med ett stereopar | Ändrar markörens höjd; med en XYZ-mus ändras zoom |
| Håll ned Ctrl | Släpper musen fri tillfälligt |
| Vänster musknapp medan ett tillägg begär en punkt | Mäter punkten vid markörens position |

Medan läget är aktiverat visar StereoSat meddelandet ”Musinfångning är aktiverad.
Tryck på … eller Esc för att inaktivera musinfångningen. Håll ned Ctrl för att tillfälligt släppa musen
fri.” på bilden, med kortkommandot i stället för de tre punkterna. Du kan dölja meddelandet i
avsnittet [”Möss”](../configuracion/ratones.md). Där kan du också välja att mushjulet ska ändra
höjden (”XYZ-mus”) eller tilldela den funktionen till en andra mus eller styrkula.

Utan musinfångning kan du dra bilden med vänster musknapp eller mittknappen, ändra zoom med
mushjulet, ändra höjden med Skift + mushjul (med ett stereopar) och anpassa vyn med ett dubbelklick. Med en
XYZ-mus och ett stereopar ändrar mushjulet höjden och Skift + mushjul ändrar zoom.

## Hastighetsinställningar

Knappen ”Hastighetsinställningar” öppnar två skjutreglage, vart och ett med en faktor från och med 0,1 till och med 10.
Faktorn 1 ger oförändrad hastighet.

| Kontroll | Multiplicerar |
|---|---|
| ”XY-hastighet” | Bildens förflyttning när musen är infångad |
| ”Z-hastighet” | Ändringen av markörens höjd med mushjulet, Z-möss och Skift + mushjul |

1. Flytta skjutreglaget till önskad faktor. Panelen visar värdet, till exempel ×1,00.
2. Klicka på ”Återställ” för att återställa båda faktorerna till 1.

StereoSat sparar båda faktorerna. De påverkar inte dragning med pekaren, zoom eller kommandon.

## Projicera Z

”Projicera Z” är en växlingsknapp. Den är tillgänglig när ett stereopar är öppet och är avstängd varje gång
StereoSat startar. Den har inget förvalt kortkommando.

1. Klicka på ”Projicera Z”.
2. Flytta bilden. Markörens höjd uppdateras vid varje position.

StereoSat hämtar höjden från den första inlästa digitala ytmodellen (DSM, ett rutnät med höjdvärden) som
har ett höjdvärde på den platsen. Om ingen har det beräknas höjden genom bildmatchning, alltså genom att söka efter
samma detaljer i båda bilderna. StereoSat lägger till ”(DSM)” eller ”(bildmatchning)” efter höjden som visas på bilden.

- Där en digital ytmodell eller bildmatchningen ger höjden kan mushjulet och Z-mössen inte ändra den.
- Där höjden inte kan beräknas behåller markören den tidigare höjden.
- Höjden från bildmatchningen kan vara ungefärlig tills beräkningen av punkten är klar.
- En digital ytmodell med EGM2008-höjder (relaterade till geoiden i gravitationsmodellen från 2008) behöver geoidmodellen
  i rutnät (se [”Geoid”](../configuracion/geoide.md)).
