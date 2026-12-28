# DSM och tätt punktmoln
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

Tillägget ”Beräkna DSM” beräknar höjderna i det område som stereoparets två bilder täcker. Det söker
efter samma detaljer i båda bilderna (tät bildmatchning) och sparar resultatet som en digital ytmodell
(DSM, ett rutnät med höjden på terrängen och det som finns ovanpå den), som ett LAS-punktmoln
(ett utbytesformat för punktmoln) eller som båda delarna. Det kräver ett stereopar med rationella
polynomkoefficienter (RPC) och en [licens](README.md). Höjderna är höjder över ellipsoiden, precis som
i RPC.

## Beräkna

![Dialogrutan ”Beräkna DSM” med cellstorleken, utdatafilerna och det uppskattade antalet punkter](../../images/stereosat-mds.png)

1. Öppna ett stereopar.
2. Klicka på ”Beräkna DSM” på fliken ”DSM”, i gruppen ”Tät bildmatchning”.
3. Ställ in alternativen och klicka på ”Beräkna”.
4. Välj var varje fil ska sparas.
5. Följ förloppet under [Bakgrundsaktiviteter](../tareas-en-segundo-plano.md).

| Alternativ | Effekt | Standard |
|---|---|---|
| ”Cellstorlek (m)” | Sidlängden för varje cell i den digitala ytmodellen. Mindre celler ger fler detaljer och tar längre tid | Markstorleken för en pixel i vänster bild |
| ”Spara DSM som GeoTIFF” | Skriver en GeoTIFF (TIFF med georeferering) | På |
| ”Läs in DSM när beräkningen är klar” | Lägger till den digitala ytmodellen i panelen ”Lager” | På; endast med GeoTIFF |
| ”Spara ett LAS-punktmoln med färger från vänster bild” | Skriver punktmolnet | Av |

Om du aktiverar LAS-punktmoln som utdata visar dialogrutan det största antalet punkter och den
uppskattade storleken på LAS-filen.

## Filer som skapas

| Fil | Föreslaget namn | Innehåll |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Höjder i meter lagrade som 32 bitars flyttal, i stereoparets koordinatsystem; -32767 anger en cell utan höjd |
| LAS 1.2 | GeoTIFF-filens namn med `.las`, eller `<imagen izquierda>_nube.las` | En punkt i mitten av varje cell som har en höjd, med färgen från vänster bild |

Om du avbryter tas de tillfälliga filerna bort och befintliga målfiler bevaras.

## Områden utan höjd

En cell får ingen höjd om samma detalj inte går att hitta i båda bilderna: homogena ytor, vatten,
skuggor eller dolda områden. Pixlar där alla band har sitt högsta värde, som en bilds vita kant,
betraktas som pixlar utan data.

## Vanliga meddelanden

| Meddelande | Vad du ska göra |
|---|---|
| ”Cellstorleken måste vara ett tal större än 0 m.” | Ange ett tal |
| ”Välj minst ett utdataformat: GeoTIFF eller LAS-punktmoln.” | Markera en kryssruta för att spara |
| ”GeoTIFF-filen och LAS-filen kan inte vara samma fil. Välj olika sökvägar för filerna.” | Välj två sökvägar |
| ”Med en cellstorlek på … m skulle den digitala ytmodellen få fler än … celler per sida. Välj en större cellstorlek.” | Öka cellstorleken |
| ”Med den här cellstorleken har rutnätet … celler, vilket är fler än de … punkter som en LAS 1.2-fil tillåter. Välj en större cellstorlek.” | Öka ”Cellstorlek (m)” eller avmarkera ”Spara ett LAS-punktmoln med färger från vänster bild” |
| ”GeoTIFF-filen kan inte öppnas för exklusiv skrivåtkomst. Om den digitala ytmodellen är inläst i panelen Lager tar du bort den från panelen och beräknar den igen. Detaljer: …” | Ta bort den digitala ytmodellen från panelen |
| ”Det gick inte att läsa den … bilden: …” | Kontrollera att bilden fortfarande är tillgänglig |
| ”Höjdintervallen för de två bildernas RPC (HEIGHT_OFF ± HEIGHT_SCALE) överlappar inte eller är ogiltiga.” | Kontrollera att varje RPC hör till rätt bild |
