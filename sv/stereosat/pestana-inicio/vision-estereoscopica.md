# Gruppen ”Stereoskopisk visning”
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

Gruppen ”Stereoskopisk visning”, till höger på fliken ”Start”, innehåller kontrollerna för det centrala
mätmärket, stereoglasögonen och VR-fönstret. Bildernas layout i huvudfönstret väljs under
[”Stereoskopi”](../configuracion/estereoscopia.md).

## Mätmärke

”Mätmärke” är märket i mitten av vyn för varje öga när ett stereopar är öppet. Det visar markörens position.
Knappen öppnar en panel.

1. Välj under ”Form”: ”Kors” (standard), ”X”, ”Liten punkt”, ”Medelstor punkt” eller ”Stor punkt”
   (cirklar med diametern 3, 5 och 9 pixlar).
2. Välj färg under ”Färg”. Standardfärgen är gul.
3. Tryck på ”Återställ” för att återgå till det gula korset.

StereoSat sparar formen och färgen.

## SBS-stereo

SBS (side-by-side, sida vid sida) är formatet för glasögon och 3D-bildskärmar som tar emot de två bilderna
bredvid varandra. Windows måste identifiera glasögonen som en andra bildskärm.

1. Anslut glasögonen.
2. Tryck på ”SBS-stereo”. StereoSat öppnar ett fönster i helskärmsläge på glasögonens bildskärm med
   vänster bild i vänstra halvan och höger bild i högra halvan.
3. Tryck på ”SBS-stereo” igen för att stänga fönstret.

Musen och tangentbordet styr huvudfönstret. Knappens pil öppnar en meny med två alternativ:

| Alternativ | Effekt |
|---|---|
| ”Full SBS (ingen horisontell komprimering)” | Bilden för varje öga upptar halva fönstrets bredd, utan horisontell komprimering |
| ”Half SBS (50 % horisontell skala)” | Varje bild komprimeras till halva sin bredd och glasögonen sträcker ut den |

Välj det alternativ som glasögonen är inställda på. Med Full SBS måste bildskärmen vara minst dubbelt så bred
som den är hög; annars visar StereoSat en varning. Bildskärmen väljs under
[”Stereoglasögon för sida vid sida”](../configuracion/gafas-lado-a-lado.md).

| Meddelande | Orsak |
|---|---|
| ”Windows identifierar bara en bildskärm. …” | Glasögonen är inte anslutna som en andra bildskärm |
| ”Bildskärmen för glasögonen har kopplats från …” | Bildskärmen har kopplats från eller fönstret har flyttats till en annan bildskärm |

## VR-fönster

Med ett VR-headset och en OpenXR-körmiljö (Khronos standard för virtuell verklighet) visar ”VR-fönster”
stereoparet i ett plant fönster som är förankrat i rummet och ger djupseende. Du kan till exempel använda ett
Meta Quest-headset som är anslutet till datorn med Link.

1. Anslut VR-headsetet och öppna tillverkarens programvara. Med ett Meta Quest-headset startar du Link i
   headsetet.
2. Tryck på ”VR-fönster”.
3. Styr StereoSat med musen och tangentbordet i huvudfönstret.
4. Tryck på ”VR-fönster” igen för att avsluta VR-sessionen.

Alternativet ”Centrera VR-fönstret igen” under knappens pil är tillgängligt när sessionen pågår och placerar
fönstret framför ditt huvud igen. Storleken, avståndet och alternativet att se rummet
omkring dig (genomsiktsläge) ställs in under [”Virtuell verklighet”](../configuracion/realidad-virtual.md).
VR-fönstret och fönstret för stereoglasögon för sida vid sida kan inte användas samtidigt: när du öppnar det ena stängs det andra.

| Meddelande | Åtgärd |
|---|---|
| ”Ingen OpenXR-körmiljö är tillgänglig. …” | Installera headsetets programvara och aktivera dess OpenXR-körmiljö |
| ”OpenXR-körmiljön hittar inget headset. …” | Anslut headsetet och kontrollera att dess programvara upptäcker det |

## Kommandon utan knapp

Du kör dem från [kommandorutan](../cuadro-de-comandos.md) eller med ett kortkommando.

| Kommando | Standardkortkommando | Effekt |
|---|---|---|
| ”Norr i övre halvan” | Inget | Aktiverar eller inaktiverar rotationen på 180° (se [”Stereoskopi”](../configuracion/estereoscopia.md)) |
| ”Flytta höger bild uppåt” | Skift + Page Up | Flyttar bilden för höger öga 1 skärmpixel uppåt |
| ”Flytta höger bild nedåt” | Skift + Page Down | Flyttar bilden för höger öga 1 skärmpixel nedåt |

Kommandona ”Flytta höger bild uppåt” och ”Flytta höger bild nedåt” korrigerar vertikalparallaxen, alltså den vertikala förskjutningen mellan bilderna som hindrar betraktaren från att uppfatta en tredimensionell bild. De kräver ett öppet stereopar och upprepas när du håller tangenten nedtryckt. Korrigeringen
sparas inte.
