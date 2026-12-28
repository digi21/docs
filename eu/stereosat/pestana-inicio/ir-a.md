# «Joan» taldea
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

«Hasiera» fitxako «Joan» taldeak posizio batera eramaten du kurtsorea, hau da, erdiko markak adierazten duen
lurzoruko puntua. Bi botoiek bikote bat irekita egotea behar dute, eta ez dute laster-teklarik lehenespenez.
Ikuspegiaren eskala eta biraketa ez dira aldatzen.

## Joan jatorrira

«Joan jatorrira» aukerak ereduaren jatorri-puntuan jartzen du kurtsorea: ezkerreko irudiaren koefiziente
polinomiko arrazionalen (RPC, irudiaren eredu matematikoa) erreferentziazko longitudean, latitudean eta
altueran.

## Joan koordenatuetara

![«Joan koordenatuetara» koadroa, hiru koordenatu-sistemekin eta puntu-fitxategi bat irekita](../../images/stereosat-ir-a-coordenadas.png)

1. Sakatu «Joan koordenatuetara».
2. Aukeratu aukera bat «Koordenatu-sistema» eremuan.
3. Idatzi koordenatuak «X Y [Z]» izeneko testu-koadroan edo, koordenatu geografikoekin,
   «Longitudea Latitudea [h]» izenekoan. Koadroa kurtsorearen uneko posizioarekin irekitzen da.
4. Sakatu «Ados».

| Sistema | Zer idatzi |
|---|---|
| «Proiektatuak (UTM) + altuera elipsoidala» | X (ekialdea), Y (iparraldea) eta Z metrotan. UTM siglek Universal Transversa de Mercator esan nahi dute |
| «Proiektatuak (UTM) + EGM2008 altuera» | X eta Y metrotan, eta Z metrotan EGM2008 geoidearen gainetik; EGM2008 2008ko Lurraren grabitate-eredua da |
| «WGS 84 geografikoak + altuera elipsoidala» | Longitudea eta latitudea 1984ko munduko sistema geodesikoaren (WGS 84) gradu hamartarretan, eta altuera metrotan |

Altuera elipsoidala WGS 84 elipsoidearen gainean neurtzen da. EGM2008 aukera desgaituta dago
[«Geoidea»](../configuracion/geoide.md) atalean geoidearen sareta deskargatu ez baduzu.

Idatzi 2 edo 3 zenbaki, zuriunez, komaz, puntu eta komaz edo tabuladorez bereizita. Erabili puntua
bereizle hamartar gisa, komak zenbakiak bereizten baititu. Hirugarren zenbakirik gabe, kurtsoreak uneko
altuera mantentzen du. «Proiektatu Z» aktibatuta badago eta helmugan altuerarik badago, kurtsoreak altuera
hori hartzen du.

Koordenatuak baliozkoak ez badira edo puntua irudietako batetik kanpo geratzen bada, koadroak irekita
jarraitzen du eta arrazoia gorriz erakusten du; adibidez, «… puntua bikoteko bi irudietako batetik kanpo
geratzen da gutxienez.» edo «2 edo 3 zenbaki (X Y Z) espero ziren, eta … aurkitu dira.».

StereoSat-ek aukeratutako azken sistema gogoratzen du.

## Aukeratu puntu bat fitxategi batetik

1. Sakatu «Ireki puntu-fitxategia…» koadroan.
2. Hautatu testu-fitxategi bat.
3. Egin klik zerrendako puntu batean; zerrendak «Izena», X, Y, Z eta «Deskribapena» erakusten ditu. Puntuaren
   koordenatuak testu-koadrora pasatzen dira.
4. Egiaztatu «Koordenatu-sistema» fitxategiarena dela. StereoSat-ek ez ditu koordenatuak bihurtzen.
5. Sakatu «Ados».

Fitxategiak puntu bat du lerro bakoitzean, izenarekin, X, Y, Z eta aukerako deskribapen batekin, zuriunez,
tabuladorez, komaz, puntu eta komaz edo berdin ikurraz bereizita. Erabili puntu hamartarra. StereoSat-ek
lehenengo goiburu-lerroa ez du kontuan hartzen, eta baliozkoak ez diren lerroen zenbakiak erakusten ditu.
Adibidea:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
