# Stereoskopi
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

Avsnittet ”Stereoskopi” styr hur huvudfönstret visar de två bilderna i ett stereopar (ett stereopar består av två
bilder av samma terräng, en för varje öga).

## Layout

Välj ett alternativ under ”Layout”.

| Alternativ | Hur bilderna visas |
|---|---|
| ”Monoskopisk” (standard) | En enda bild i hela bildområdet |
| ”Horisontell delning” | Bilden för vänster öga i vänstra halvan och bilden för höger öga i högra halvan, horisontellt komprimerade till halva bredden |
| ”Stereoskop” | Bilden för vänster öga i vänstra halvan och bilden för höger öga i högra halvan, utan komprimering |
| ”Vertikal delning” | Bilden för vänster öga i den nedre delen och bilden för höger öga i den övre delen |
| ”Anaglyf” | Båda bilderna i hela bildområdet, var och en i sina färgkanaler; betraktas med anaglyfglasögon i rött och cyan |
| ”Quad-buffer” | Båda bilderna i hela bildområdet med alla sina färger; grafikkortet skickar varje bild till rätt öga på en 3D-skärm |

Layouten tillämpas direkt och används när StereoSat startar. Medan fönstret för
[”SBS-stereo”](../pestana-inicio/vision-estereoscopica.md) (stereoglasögon för sida vid sida) är öppet visar
huvudfönstret en enda bild.

## Quad-buffer

Med ”Quad-buffer” skickar grafikkortet en bild för varje öga till 3D-skärmen utan att komprimera bilderna
eller ändra deras färger. Du behöver ett grafikkort, en drivrutin och en skärm som stöder Windows
3D-visningsläge samt skärmens glasögon.

1. Öppna Inställningar i Windows och gå till ”System” > ”Bildskärm”.
2. Aktivera 3D-visningsläget (3D display mode). Om alternativet saknas stöder grafikkortet, drivrutinen
   eller skärmen inte läget.
3. Välj ”Quad-buffer” under ”Layout” i StereoSat.

Om du stänger av 3D-visningsläget visar StereoSat en enda bild och avsnittet ”Stereoskopi” anger orsaken.
När du aktiverar läget igen återgår StereoSat till stereo utan att starta om.

## Norr i övre halvan

När StereoSat bildar ett stereopar roteras bilderna så att förskjutningen mellan de två vyerna av samma
punkt, som ger djupseendet, blir horisontell på skärmen. Den rotationen kan göra att terrängens nordriktning hamnar i den nedre halvan.

Om du aktiverar ”Norr i övre halvan” och norr ligger nedåt roterar StereoSat båda bilderna 180° och växlar vilken bild varje öga ser, så att
djupet fortfarande återges korrekt. Alternativet är inaktiverat som standard. Kommandot ”Norr i övre
halvan” (`north_in_upper_half`) aktiverar och inaktiverar det från [kommandorutan](../cuadro-de-comandos.md).
