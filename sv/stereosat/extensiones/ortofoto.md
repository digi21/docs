# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

Tillägget ”Beräkna ortofoto” skapar ett ortofoto: en bild utan förskjutningarna från perspektiv och
terrängens höjdskillnader, som kan läggas ovanpå en karta. Det använder en av stereoparets två bilder
och höjderna från en digital ytmodell (DSM) eller en konstant höjd. Det kräver ett stereopar med
rationella polynomkoefficienter (RPC) och en [licens](README.md).

## Beräkna

![Övre delen av dialogrutan ”Beräkna ortofoto” med källbilden och pixelstorleken](../../images/stereosat-ortofoto.png)

![Nedre delen av dialogrutan ”Beräkna ortofoto” med området, interpoleringen och utdataalternativen](../../images/stereosat-ortofoto-opciones.png)

1. Öppna ett stereopar och läs in en digital ytmodell i [panelen ”Lager”](../panel-capas.md) om du vill använda en sådan.
2. Klicka på ”Beräkna ortofoto” på fliken ”Ortofoto”, i gruppen ”Ortorektifiering”.
3. Ställ in alternativen och klicka på ”Beräkna”.
4. Välj ett namn för GeoTIFF-filen. Det föreslagna namnet är `<imagen>_orto.tif`.
5. Följ förloppet under [Bakgrundsaktiviteter](../tareas-en-segundo-plano.md).

| Alternativ | Värden | Standard |
|---|---|---|
| ”Källbild” | ”Vänster bild” eller ”Höger bild” | Vänster |
| ”Pixelstorlek (m)” | Större än 0 | Markstorleken för en pixel i bilden |
| ”Höjder” | ”Digitala ytmodeller i panelen Lager” eller ”Konstant höjd” | ”Digitala ytmodeller i panelen Lager” |
| ”Konstant höjd över ellipsoiden (m)” | Endast med ”Konstant höjd” | Markörens höjd eller, om den saknas, referenshöjden i RPC |
| ”Största sökavstånd för luckfyllning i DSM (m)” | Från 0 till 100, inklusive gränserna; 0 stänger av luckfyllningen i den digitala ytmodellen | 10 |
| ”Område” | ”Bildens täckningsområde” (området som bilden täcker) eller ”Rektangel” | Täckningsområde |
| ”Minsta östkoordinat (m)”, ”Minsta nordkoordinat (m)”, ”Största östkoordinat (m)”, ”Största nordkoordinat (m)” | Endast med ”Rektangel” | Rektangeln som omsluter täckningsområdet |
| ”Interpolering” | ”Närmaste granne”, ”Bilinjär” eller ”Bikubisk” | ”Bilinjär” |
| ”Spara en alfakanal (transparens)” | Ja eller nej | Ja |
| ”Skriv även en worldfil för TIFF (.tfw)” | Ja eller nej | Nej |
| ”Lägg till ortofotot i panelen Lager” | Ja eller nej | Ja |

Om det finns flera digitala ytmodeller använder StereoSat för varje utdatapunkt den första modellen
i listan som ger en höjd vid den punkten. Luckfyllningen uppskattar höjden i små områden utan data,
till exempel intill träd.

Dialogrutan visar den uppskattade största okomprimerade storleken. Under beräkningen behöver disken
ha fyra gånger så mycket ledigt utrymme.

## Filer som skapas

- En molnoptimerad GeoTIFF (COG, med bildblock och reducerade nivåer) med bildens alla band och,
  om du väljer det, en alfakanal. Med alfakanalen blir pixlar utan höjd eller bild genomskinliga.
- Om du väljer det, en `.tfw`-fil, en text med 6 rader som anger positionen och pixelstorleken.

## Begränsningar

StereoSat upptäcker inte skymda områden: med en digital ytmodell kan ortofotot upprepa fasader över
terrängområden som inte syns i källbilden. Det sammanfogar inte heller de två bilderna till en mosaik.

## Vanliga meddelanden

| Meddelande | Vad du ska göra |
|---|---|
| ”Ingen digital ytmodell i panelen Lager ger höjder. Läs in en digital ytmodell eller välj en konstant höjd.” | Läs in en digital ytmodell som täcker området |
| ”Den omslutande rektangeln för de digitala ytmodeller i panelen Lager som ger höjder överlappar inte den … bildens täckningsområde.” | Läs in en digital ytmodell för området |
| ”Pixelstorleken måste vara ett tal större än 0 m.” | Ange ett tal |
| ”Med en pixelstorlek på … m skulle ortofotot få fler än … pixlar per sida. Välj en större pixelstorlek eller ett mindre område.” | Öka värdet för ”Pixelstorlek (m)” |
| ”Disken där … finns har … GB ledigt, och beräkningen kräver … GB (fyra gånger ortofotots okomprimerade storlek).” | Frigör utrymme eller välj en annan disk |
| ”StereoSat kan inte ersätta filen … med ortofotot. Om målbilden är inläst i panelen Lager, ta bort målbilden från panelen Lager och beräkna ortofotot igen.” | Ta bort den från panelen eller använd ett annat namn |
