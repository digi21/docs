# Gruppen ”Gå till”
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

Gruppen ”Gå till” på fliken ”Start” flyttar markören, terrängpunkten vid det centrala mätmärket, till en
position. Båda knapparna kräver ett öppet stereopar och saknar kortkommando som standard. Vyns skala och
rotation ändras inte.

## Gå till startpunkten

”Gå till startpunkten” placerar markören vid modellens startpunkt: referensvärdena för longitud, latitud och
höjd i den vänstra bildens rationella polynomkoefficienter (RPC, bildens matematiska modell).

## Gå till koordinater

![Dialogrutan ”Gå till koordinater” med de tre koordinatsystemen och en öppen punktfil](../../images/stereosat-ir-a-coordenadas.png)

1. Tryck på ”Gå till koordinater”.
2. Välj ett alternativ under ”Koordinatsystem”.
3. Skriv koordinaterna i textrutan med rubriken ”X Y [Z]” eller, för geografiska koordinater,
   ”Longitud latitud [h]”. Rutan öppnas med markörens aktuella position.
4. Tryck på ”OK”.

| System | Vad du skriver |
|---|---|
| ”Projicerade koordinater (UTM) + höjd över ellipsoiden” | X (öst), Y (nord) och Z i meter. UTM står för Universal Transverse Mercator |
| ”Projicerade koordinater (UTM) + EGM2008-höjd” | X och Y i meter samt Z i meter över geoiden EGM2008, jordens gravitationsmodell från 2008 |
| ”Geografiska koordinater i WGS 84 + höjd över ellipsoiden” | Longitud och latitud i decimalgrader i det globala geodetiska systemet från 1984 (WGS 84), samt höjd i meter |

Höjden över ellipsoiden mäts över WGS 84-ellipsoiden. Alternativet EGM2008 är inaktiverat om du inte har
hämtat geoidmodellen i rutnät under [”Geoid”](../configuracion/geoide.md).

Skriv 2 eller 3 tal åtskilda med blanksteg, kommatecken, semikolon eller tabbar. Använd punkt som
decimaltecken, eftersom kommatecken skiljer talen åt. Utan det tredje talet behåller markören sin aktuella
höjd. Om ”Projicera Z” är aktiverat och målet har en höjd får markören den höjden.

Om koordinaterna är ogiltiga eller punkten ligger utanför en av bilderna förblir dialogrutan öppen och
visar orsaken i rött, till exempel ”Punkten … ligger utanför minst en av stereoparets två bilder.”
eller ”Förväntade 2 eller 3 tal (X Y Z), men hittade …”.

StereoSat kommer ihåg det senast valda systemet.

## Välja en punkt från en fil

1. Tryck på ”Öppna punktfil…” i dialogrutan.
2. Välj en textfil.
3. Klicka på en punkt i listan, som visar ”Namn”, X, Y, Z och ”Beskrivning”. Punktens koordinater förs
   över till textrutan.
4. Kontrollera att ”Koordinatsystem” stämmer med filens system. StereoSat konverterar inte koordinaterna.
5. Tryck på ”OK”.

Filen har en punkt per rad med namn, X, Y, Z och en valfri beskrivning, åtskilda med
blanksteg, tabbar, kommatecken, semikolon eller likhetstecken. Använd decimalpunkt. StereoSat ignorerar en
inledande rubrikrad och visar radnumren för ogiltiga rader. Exempel:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
