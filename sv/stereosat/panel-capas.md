# Panelen ”Lager”
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

Panelen ”Lager” innehåller de inlästa bilderna och de [digitala
ytmodellerna](modelos-digitales-de-superficies.md) (DSM, rutnät med höjdvärden). Här väljer du vilken bild
varje öga ska se.

![Panelen ”Lager” med vänster och höger bild markerade, en tredje bild utan markering och en DSM](../images/stereosat-capas.png)

## Knappar

| Knapp | Åtgärd |
|---|---|
| ”Lägg till bilder…” | Öppnar filer från din dator (se [Öppna bilder](abrir-imagenes.md)) |
| ”Lägg till från URL…” (molnikon) | Öppnar bilder från en container i Azure Blob Storage |

## En bilds rad

| Element | Åtgärd |
|---|---|
| Kryssruta (”Visa eller dölj bilden”) | Visar eller döljer bilden; bilden är fortfarande inläst |
| Namn och storlek i pixlar | Visar sökvägen eller webbadressen utan åtkomstsignaturen när du håller pekaren över raden |
| ”V” (”Bild för vänster öga”) | Väljer bilden för vänster öga |
| ”H” (”Bild för höger öga”) | Väljer bilden för höger öga |
| ”×” (”Ta bort bilden”) | Tar bort bilden från listan över inlästa bilder; filen raderas inte |

## Bilda ett stereopar

1. Klicka på ”V” för bilden för vänster öga.
2. Klicka på ”H” för bilden för höger öga.

StereoSat visar stereoparet. Varje markering kan bara finnas på en bild, och varje bild kan bara ha en
markering. Med en enda markering visar StereoSat bara den markerade bilden. Om det inte går att bilda paret (en
bild saknar rationella polynomkoefficienter, RPC, eller de två bilderna överlappar inte) visar StereoSat
orsaken och ångrar den senaste tilldelningen av ”V” eller ”H” till en bild. Om du tar bort en bild i stereoparet från panelen visar StereoSat bara den andra.

## Snabbmeny för en bild

Högerklicka på raden.

| Menyalternativ | Åtgärd |
|---|---|
| ”Visa hela bilden” | Anpassar vyn till fönstret; är tillgängligt om bilden visas |
| ”Visa endast denna” | Visar bilden utan att bilda ett stereopar |
| ”Bandordning” | Anger vad varje band motsvarar; visas för bilder med 2 eller fler band |
| ”Egenskaper…” | Visar sökvägen eller URL:en, storleken, pyramidnivåerna (förminskade kopior av bilden), banden, antal bitar per sampel och RPC-koefficienternas ursprung |

Om du dubbelklickar på raden körs ”Visa hela bilden” om bilden redan visas. Annars visas bilden ensam.

## Bandordning

Ett band är en kanal i en multispektral bild, till exempel rött eller nära infrarött.
StereoSat identifierar banden utifrån metadata. Om bilden saknar metadata som anger bandordningen antar StereoSat en ordning: i en bild
med 4 band är den blått, grönt, rött och infrarött. Om färgerna är fel ändrar du ordningen:

1. Högerklicka på bilden.
2. Välj ”Bandordning”.
3. Välj ett alternativ.

Det första alternativet börjar med ”Automatisk” och anger den identifierade ordningen och dess källa. De övriga beror på
antalet band:

| Band | Alternativ |
|---|---|
| 2 | ”Grått, transparens” och ”Två band” |
| 4 | ”Rött, Grönt, Blått, Nära infrarött (NIR) 1”, ”Blått, Grönt, Rött, Nära infrarött (NIR) 1”, ”Rött, Grönt, Blått, Transparens” och ”Oidentifierad” |
| 8 | ”WorldView” (följt av dess band) och ”Oidentifierad” |
| Annat antal, 3 eller fler | ”Oidentifierad” |

Bandnamnen i StereoSat är ”Kustblått”, ”Blått”, ”Grönt”, ”Gult”, ”Rött”, ”Rödkant”,
”Nära infrarött (NIR) 1”, ”Nära infrarött (NIR) 2”, ”Pankromatisk (PAN)” och ”Transparens”. Ett band med okänd funktion
kallas ”Band” följt av dess nummer. StereoSat kommer ihåg valet för bilden. ”Automatisk” raderar den sparade bandordningen för den valda bilden. Vilka band som visas på
skärmen väljer du med knappen [”Band”](pestana-inicio/imagen.md).

## En DSM:s rad

Digitala ytmodeller visas under bilderna i den ordning de lästes in. Varje rad visar namnet, storleken i
celler, cellstorleken i meter och knappen ”×” (”Ta bort DSM”). StereoSat ritar inte upp digitala ytmodeller.
