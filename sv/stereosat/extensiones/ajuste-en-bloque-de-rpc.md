# Blockutjämning av RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

Tillägget ”Blockutjämning av RPC” korrigerar de rationella polynomkoefficienterna (RPC, modellen som
kopplar varje pixel till en terrängpunkt) för stereoparets två bilder så att de stämmer överens med
kända punkter. Det använder stödpunkter (med kända koordinater) och konnektionspunkter (samma detalj
uppmätt i båda bilderna, utan kända terrängkoordinater). Det kräver ett stereopar med lokala bilder
med RPC och en [licens](README.md).

![Panelen ”Blockutjämning av RPC” med de uppmätta punkterna och tabellen över residualer](../../images/stereosat-ajuste-rpc.png)

## Förbereda punktfilen

Skriv en punkt per rad i filen: namn, X, Y, Z och en valfri beskrivning. Fälten avgränsas med blanksteg,
tabbar, kommatecken, semikolon eller likhetstecken, och talen använder decimalpunkt. Filerna kan vara
`.txt`, `.csv` eller `.xyz`, i UTF-8 eller Windows-1252. Två punkter får inte ha samma namn.

## Utjämna

1. Öppna ett stereopar och klicka på ”Blockutjämning av RPC” på fliken ”Utjämning”, i gruppen
   ”Orientering”. Panelen öppnas till höger.
2. Välj ”Filens koordinatsystem”: ”Projicerade koordinater (UTM) + höjd över ellipsoiden”,
   ”Projicerade koordinater (UTM) + EGM2008-höjd” eller ”Geografiska koordinater i WGS 84 + höjd över ellipsoiden”.
   UTM är projektionen Universal Transverse Mercator, WGS 84 är det globala geodetiska systemet från 1984
   och EGM2008 är geoiden från gravitationsmodellen från 2008, som kräver
   [rutnätet](../configuracion/geoide.md).
3. Klicka på ”Öppna punktfil…” under ”Punktfil” och välj filen.
4. Aktivera [”Flytta bilden med musen”](../pestana-inicio/raton.md) (mellanslag).
5. Välj en punkt, klicka på ”Mät”, placera mätmärket på detaljen i plan och höjd och klicka med vänster musknapp.
6. Mät de övriga stödpunkterna genom att upprepa steg 5. För en konnektionspunkt klickar du på ”Lägg till konnektionspunkt” och mäter den.
7. Granska residualerna.
8. Klicka på ”Verkställ” och bekräfta i ”Ersätt RPC-korrigeringarna”.

## Panelens knappar och alternativ

| Kontroll | Åtgärd |
|---|---|
| ”Mät” | Mäter den valda punkten |
| ”Lägg till konnektionspunkt” | Mäter en ny konnektionspunkt |
| ”Ta bort mätning” | Tar bort mätningen; en konnektionspunkt tas bort helt |
| ”Hoppa över” | Väljer nästa omätta stödpunkt |
| ”Största bildresidual” | Går till punkten med störst fel i pixlar i någon av bilderna |
| ”Största terrängresidual” | Går till stödpunkten med störst fel i meter |
| ”Spara rapport…” | Sparar en textrapport (`informe-ajuste-en-bloque-de-rpc.txt` föreslås) |
| ”Verkställ” | Skriver korrigeringarna, visar stereoparet igen och avslutar kommandot |
| ”Välj automatiskt nästa stödpunkt och begär mätning av den” | På som standard |

Tabellen visar ”Namn”, ”Typ” (”Stödpunkt” eller ”Konnektion”), om punkten är ”Mätt”, positionen i pixlar
i varje bild (”Rad V (px)”, ”Kol. V (px)”, ”Rad H (px)” och ”Kol. H (px)”; V står för vänster och H för
höger) samt koordinaterna ”E (m)”, ”N (m)” och ”h (m)” (öst, nord och höjd över ellipsoiden).
”Residualer” sammanfattar medelvärdet, det högsta värdet och RMS (roten ur medelvärdet av kvadraterna).

## Vilka parametrar som utjämnas

| Uppmätta punkter | Utjämning |
|---|---|
| Endast konnektionspunkter, färre än 3 | Vänster bild utjämnas inte; höger bild förskjuts bara |
| En stödpunkt och minst en konnektionspunkt | Endast förskjutningen (A0, B0) för varje bild |
| Endast konnektionspunkter, 3 eller fler, eller övriga fall | Alla parametrar |

## Filer som skapas

”Verkställ” skriver `<nombre de la imagen>.digi3d_rpcba` bredvid varje bild. StereoSat läser filen varje
gång bilden öppnas. Ta bort båda filerna för att ta bort korrigeringen. Mätsessionen sparas och
återställs när du öppnar samma stereopar.

## Vanliga meddelanden

| Meddelande | Vad du ska göra |
|---|---|
| ”Utjämningen kräver lokala bilder: en av bilderna i stereoparet är fjärrlagrad.” | Hämta bilderna och öppna dem från din dator |
| ”Det gick inte att läsa punktfilen …: …” | Rätta filen, till exempel namn som förekommer flera gånger |
| ”… rader i punktfilen är inte stödpunkter (varje punkt behöver ett namn, X, Y och Z) och ignorerades.” | Granska de raderna |
| ”Inget resultat: beräkningen konvergerade inte.” | Granska mätningarna och koordinatsystemet |
| ”Det finns inget giltigt resultat att tillämpa.” | Mät punkter tills det finns ett resultat |
| ”… stödpunkter kan inte konverteras till stereoparets koordinatsystem (latitud eller longitud utanför giltigt intervall, eller ingen konvertering tillgänglig) och används inte: …” | Kontrollera det valda systemet |
