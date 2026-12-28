# Gruppen ”Bild”
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

Gruppen ”Bild” på fliken ”Start” ändrar hur bilderna visas. Filerna ändras inte. Gruppens två
knappar öppnar varsin panel med kontroller när du trycker på dem.

## Bildjusteringar

![Den utfällda panelen ”Bildjusteringar” med ljusstyrka, kontrast och gamma](../../images/stereosat-ajustes-de-imagen.png)

| Kontroll | Effekt |
|---|---|
| ”Ljusstyrka (%)” | Gör bilden ljusare eller mörkare; från -100 till 100, inklusive ändvärdena |
| ”Kontrast (%)” | Ökar eller minskar skillnaden mellan ljust och mörkt; från -100 till 100 |
| ”Gamma” | Gör mellantonerna ljusare eller mörkare; från 0,1 till 10 |
| ”Negativ” | Inverterar färgerna |
| ”Gråskala” | Visar bilden i svartvitt |
| ”Återställ” | Tar bort alla justeringar |

Justeringarna gäller båda bilderna och sparas inte: StereoSat startar utan justeringar.

## Band

Ett band är en av kanalerna i en multispektral bild. ”Band” väljer vilka band som visas som
rött, grönt och blått på skärmen.

![Den utfällda panelen ”Band” med ”IR-färgbild” valt](../../images/stereosat-bandas.png)

| Alternativ | Visar | Krav |
|---|---|---|
| ”Naturliga färger” | Färgerna som ögat ser (förvalt alternativ) | Inga |
| ”IR-färgbild” | Vegetationen i röda toner | 3 band eller fler, med nära infrarött, rött och grönt |
| ”Vatten och kust” | Detaljer i vattnet och vid kusten | 3 band eller fler, med grönt, blått och kustblått |
| ”Ett band i gråskala” | Bandet du väljer i listan | 2 band eller fler |
| ”Anpassad” | De tre band du väljer för rött, grönt och blått | 3 band eller fler |
| ”Återställ” | Återgår till ”Naturliga färger” | |

Transparensband räknas inte. Alternativ som bilden inte stöder är inaktiverade. För ett
stereopar måste båda bilderna ha de valda banden. Panelen anger varifrån bandordningen
kommer:

- ”Bandordningen har lästs från bildens metadata.”
- ”Bandordningen har angetts i panelen Lager.”
- ”Antagen bandordning. Högerklicka på bilden i panelen Lager för att ändra bandordningen.” Se
  [Bandordning](../panel-capas.md).

En bild med endast ett rött, ett grönt och ett blått band saknar nära infrarött och kustblått, så ”IR-färgbild” och
”Vatten och kust” är inaktiverade. Exempelmodellen i [Kom igång](../primeros-pasos.md) har 8
band och stöder alla alternativ.

Så här visar du andra band:

1. Tryck på ”Band”.
2. Välj ett alternativ.
3. Under ”Ett band i gråskala” eller ”Anpassad” väljer du banden i listorna.

Med layouten ”Anaglyf” får varje öga ett annat band om de tre kanalerna inte visar samma band,
vilket gör det svårt att uppfatta djupet. Panelen varnar för detta; tryck på ”Visa i gråskala” för att
aktivera ”Gråskala”.

Valet behålls tills du stänger StereoSat. För bilder med 16 bitar justerar StereoSat
kontrasten för varje band automatiskt.
