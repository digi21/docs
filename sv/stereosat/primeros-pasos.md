# Kom igång
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Den här sidan går igenom grunderna: öppna en exempelmodell, visa den i stereo, förflytta dig i den och
läsa av terrängens höjd. Ett stereopar, även kallat en modell, består av två bilder av samma
terräng tagna från olika positioner.

## Öppna exempelmodellen

Exempelmodellen finns på internet, så du behöver en internetanslutning.

1. Starta StereoSat.
2. Klicka på knappen ”Lägg till från URL…” med en molnikon i panelen ”Lager”. Om panelen är
   dold vid vänsterkanten klickar du först på fliken ”Lager”.
3. Kontrollera att dialogrutan ”Öppna från URL” innehåller länken till exemplet och att listorna
   ”Vänster bild” och ”Höger bild” visar bilderna. Om ingen bild visas ännu väljer StereoSat
   `WV3_2015-12-18_A.tif` till vänster och `WV3_2015-12-18_B.tif` till höger.
4. Klicka på ”Öppna”.

Modellen visar San Fernando (Argentina) med WorldView-3-bilder från datamängden
IARPA MVS3DM, med tillstånd av DigitalGlobe. Varje bild har 8 band, varav två i det nära infraröda området. StereoSat
hämtar bara de delar av bilderna som visas.

![Dialogrutan ”Öppna från URL” med länken till exempelmodellen och de två valda bilderna](../images/stereosat-primeros-pasos-url.png)

Läs [Öppna bilder](abrir-imagenes.md) om du vill öppna egna bilder.

## Välj stereoskopisk layout

När StereoSat installeras är layouten ”Monoskopisk”, som visar en enda bild.

1. Klicka på knappen ”Inställningar” (kugghjulet i namnlisten).
2. Välj avsnittet [”Stereoskopi”](configuracion/estereoscopia.md).
3. Välj det alternativ under ”Layout” som passar din utrustning. Om du har anaglyfglasögon med rött och cyan
   väljer du ”Anaglyf”. Om du har en 3D-skärm som stöder Windows 3D-visningsläge väljer du
   [”Quad-buffer”](configuracion/estereoscopia.md#quad-buffer).

StereoSat tillämpar ändringen direkt. En anaglyf är en bild som innehåller båda vyerna i olika
färger, och glasögonen ser till att varje öga ser sin vy.

## Flytta bilden med musen

1. Tryck på mellanslag eller klicka på knappen ”Flytta bilden med musen” i gruppen ”Mus”.
2. Flytta musen. Märket i mitten förflyttar sig över bilden i musens riktning.
3. Rulla mushjulet för att ändra zoom. Med ett stereopar håller du ned Skift och rullar mushjulet för att höja eller sänka
   markören. Om du vill att enbart mushjulet ska ändra höjden väljer du ”XYZ-mus” i avsnittet
   [”Möss”](configuracion/ratones.md) i inställningarna.
4. Tryck på mellanslag eller Esc för att inaktivera musinfångningen.

Medan du håller ned Ctrl är musen tillfälligt fri.

Utan att aktivera musinfångning kan du också dra bilden med vänster musknapp eller mittknappen, rulla mushjulet
för att ändra zoom och dubbelklicka för att anpassa bilden till fönstret.

## Projicera Z

Med ett stereopar är markören en punkt i terrängen: den har ett horisontellt läge och en höjd. Höjden är
rätt när märket ser ut att ligga på terrängens yta i stereobilden.

1. Klicka på knappen ”Projicera Z” i gruppen ”Mus”.
2. Flytta bilden. StereoSat placerar automatiskt markören på terrängen med höjden från en digital
   ytmodell (DSM, ett rutnät med höjdvärden). Om ingen inläst DSM har ett höjdvärde för punkten används
   höjden som beräknas genom bildmatchning, alltså genom att söka efter samma detaljer i båda bilderna.
3. Läs av höjden i texten i bildens nedre vänstra hörn.

## Ändra zoom

Använd knapparna ”Zooma in”, ”Zooma ut”, ”Visa hela bilden” och ”Zoom 1x1” i gruppen ”Zoom”. De beskrivs under
[Gruppen ”Zoom”](pestana-inicio/zoom.md).

## Visa Kom igång igen

StereoSat visar en introduktion vid första starten. Varje steg ber dig utföra en åtgärd, till exempel klicka på en knapp,
och går vidare när du har gjort det. ”Hoppa över steget” går till nästa steg och ”Avsluta Kom igång” stänger introduktionen. När du har slutfört
eller avslutat den visar StereoSat den inte automatiskt igen. Om du vill se den igen klickar du på knappen med frågetecknet, ”Visa Kom igång”,
i namnlisten. Du kan också köra kommandot ”Visa Kom igång” från [kommandorutan](cuadro-de-comandos.md).
