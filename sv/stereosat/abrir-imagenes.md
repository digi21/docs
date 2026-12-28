# Öppna bilder
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat öppnar bilder från din dator och från en container i Azure Blob Storage (fillagring i
Microsofts moln). Varje öppnad bild visas i [panelen ”Lager”](panel-capas.md).

## Format

| Format | Från din dator | Från en webbadress (URL) |
|---|---|---|
| Blockindelad TIFF (uppdelad i kvadratiska bildblock) | Ja | Ja |
| COG (Cloud Optimized GeoTIFF, en blockindelad TIFF med förminskade nivåer) | Ja | Ja |
| Remsindelad TIFF (uppdelad i rader) | Ja, efter konvertering till COG | Nej |
| JPEG 2000 (`.jp2`, `.j2k`) | Ja, efter konvertering till COG | Nej |
| DIMAP-produkt (leveransformat för bilder som Pléiades; öppnas via filen `DIM_*.XML`) med JPEG 2000-bilder | Ja, efter konvertering till COG | Nej |

Sampelvärdena måste vara 8 eller 16 bitars heltal utan tecken (12 bitar med JPEG-komprimering).

## RPC-koefficienter

För att bilda ett stereopar behöver båda bilderna sina rationella polynomkoefficienter (RPC), den modell
som kopplar varje pixel till en punkt i terrängen. StereoSat söker efter dem i:

- själva bilden (TIFF-tagg 50844);
- filerna i samma mapp: `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` och `DIM_*.xml`.

Om StereoSat inte hittar RPC-koefficienterna för en bild i ett stereopar blir du ombedd att välja filen. Om det finns en
fil med namnet `<nombre de la imagen>.digi3d_rpcba` bredvid bilden tillämpar StereoSat den korrigeringen på RPC-koefficienterna.
Filen skapas av [blockutjämningen av RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Öppna filer från din dator

1. Klicka på ”Lägg till bilder…” i panelen ”Lager”.
2. Välj en eller flera filer.
3. Klicka på ”Öppna” i filväljaren.

Om ingen bild ännu visas i mitten av fönstret:

- Med en fil visar StereoSat den bilden.
- Med två filer visar StereoSat dem som ett stereopar: den första är bilden för vänster
  öga och den andra är bilden för höger öga.
- Med tre eller fler visar StereoSat den första bilden och lägger till de övriga i listan i panelen ”Lager”.

Om en bild eller ett stereopar redan visas behåller StereoSat den aktuella vyn och lägger till de nya bilderna i
listan i panelen ”Lager”. Använd knapparna på respektive rad för att visa dem (se [Panelen ”Lager”](panel-capas.md)).

Kommandot ”Öppna bild…” i [kommandorutan](cuadro-de-comandos.md) öppnar samma filväljare
som ”Lägg till bilder…”.
Kommandot ”Öppna stereopar…” ber dig välja två filer efter varandra: först den vänstra bilden och
sedan den högra.

En lokal TIFF-fil med ett enda 32-bitars flyttalsband läses in som en
[digital ytmodell](modelos-digitales-de-superficies.md), inte som en bild.

## Konvertera en remsindelad TIFF

StereoSat visar dialogrutan ”Konvertera TIFF-filen till en COG?”. Originalfilen ändras inte.

1. Klicka på ”Konvertera” för att skapa `<nombre>_cog.tif` i bildens mapp, eller på ”Välj plats…” för att
   spara den i en annan mapp.
2. Vänta tills konverteringen är klar. StereoSat läser in kopian.

## Konvertera en JPEG 2000 eller en DIMAP-produkt

När du öppnar en JPEG 2000-bild eller en DIMAP-produkt igen återanvänder StereoSat den befintliga COG-filen,
om inte originalfilerna har ändrats.

1. Läs sökvägen till COG-filen, dess uppskattade storlek och hur mycket ledigt
   utrymme som krävs i dialogrutan ”Konvertera JPEG 2000-bilden till en COG?”.
2. Klicka på ”Konvertera” eller ”Välj plats…”.
3. Följ förloppet under [Bakgrundsaktiviteter](tareas-en-segundo-plano.md).

Konverteringarna körs en i taget. Delarna i en DIMAP-produkt bildar en enda bild. För ett
stereopar läser StereoSat in båda bilderna när båda konverteringarna är klara. ”Konvertera” är inaktiverad
om målet är ogiltigt, och dialogrutan anger orsaken (till exempel att det saknas utrymme på disken).

## Öppna från en webbadress

Länken måste gå till en offentlig container eller innehålla en signatur för delad åtkomst (SAS, en tillfällig
behörighet i länken) som tillåter läsning och listning. Länken kan sluta vid en mapp i
containern.

1. Klicka på ”Lägg till från URL…” i panelen ”Lager”.
2. Klistra in länken i ”Containerlänk”.
3. Klicka på ”Visa bilder”. Listorna visar filerna med ändelserna `.tif` och `.tiff`.
4. Välj vänster och höger bild. Om du vill läsa in en enda bild väljer du ”(ingen)” under
   ”Höger bild”.
5. Klicka på ”Öppna”.

Kommandot ”Öppna bild från URL…” visar dialogrutan med en bildlista.
Kommandot ”Öppna stereopar från URL…” visar dialogrutan med separata listor för vänster
och höger bild. StereoSat sparar inte SAS-signaturen i loggen eller i inställningarna.

## Felmeddelanden

| Meddelande | Åtgärd |
|---|---|
| ”Länkens åtkomstsignatur upphörde att gälla … Be om en ny länk.” | Be containerns ägare om en ny länk |
| ”Åtkomstsignaturen måste tillåta läsning och listning (sp=rl).” | Be om en länk med behörighet att läsa och lista |
| ”Containern innehåller inga .tif- eller .tiff-bilder.” | Kontrollera mappen som länken går till |
| ”Bilden är inte blockindelad” | Om bilden ligger på nätet konverterar du den till COG och laddar upp den till containern |
| ”RPC-koefficienterna hittades inte” | Kopiera RPC-filen till bildens mapp eller välj den när StereoSat ber om den |
| ”Bilderna överlappar inte” | Välj två bilder som täcker samma terräng |
| ”De två bilderna är samma fil” | Välj två olika bilder |
| ”Komprimeringen stöds inte”, ”Färgmodellen stöds inte” eller ”Sampelformatet stöds inte” | Konvertera bilden till ett format som stöds |

Om SAS-signaturen upphör att gälla medan bilden är öppen ber StereoSat om en ny länk till samma container.
