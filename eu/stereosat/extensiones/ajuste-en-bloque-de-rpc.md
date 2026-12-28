# RPC bloke-doikuntza
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

«RPC bloke-doikuntza» luzapenak bikoteko bi irudien koefiziente polinomiko arrazionalak (RPC, pixel bakoitza
lurzoruko puntu batekin erlazionatzen duen eredua) zuzentzen ditu, puntu ezagunekin bat etor daitezen.
Kontrol-puntuak (koordenatu ezagunak dituztenak) eta lotura-puntuak (bi irudietan neurtutako xehetasun bera,
lurzoruko koordenatu ezagunik gabe) erabiltzen ditu. RPCak dituen irudi lokalen bikote bat eta [lizentzia](README.md) bat
behar ditu.

![«RPC bloke-doikuntza» panela, neurtutako puntuekin eta hondarren taularekin](../../images/stereosat-ajuste-rpc.png)

## Puntu-fitxategia prestatu

Puntu bat lerro bakoitzeko: izena, X, Y, Z eta, nahi baduzu, deskribapena. Eremuak zuriuneekin,
tabuladoreekin, komekin, puntu eta komekin edo berdin ikurrarekin bereizten dira, eta zenbakiek puntu
hamartarra erabiltzen dute. Fitxategiak `.txt`, `.csv` edo `.xyz` izan daitezke, UTF-8 edo Windows-1252
kodeketan. Ezin dira izen bereko bi puntu egon.

## Doitu

1. Ireki bikote bat eta sakatu «RPC bloke-doikuntza», «Doikuntza» fitxako «Orientazioa» taldean. Panela
   eskuinean irekitzen da.
2. Aukeratu «Fitxategiaren koordenatu-sistema»: «Proiektatuak (UTM) + altuera elipsoidala», «Proiektatuak
   (UTM) + EGM2008 altuera» edo «WGS 84 geografikoak + altuera elipsoidala». UTM Mercatorren zeharkako
   proiekzio unibertsala da, WGS 84 1984ko munduko sistema geodesikoa, eta EGM2008 2008ko grabitate-ereduaren
   geoidea; azken horrek [sareta](../configuracion/geoide.md) behar du.
3. Sakatu «Ireki puntu-fitxategia…», «Puntu-fitxategia» atalaren azpian, eta hautatu fitxategia.
4. Aktibatu [«Mugitu irudia saguarekin»](../pestana-inicio/raton.md) (zuriune-barra).
5. Hautatu puntu bat, sakatu «Neurtu», eraman marka xehetasunaren gainera planoan eta altueran, eta sakatu
   ezkerreko botoia.
6. Errepikatu gainerako puntuekin. Lotura-puntu baterako, sakatu «Gehitu lotura-puntua» eta neurtu.
7. Berrikusi hondarrak.
8. Sakatu «Aplikatu» eta berretsi «Ordeztu RPC zuzenketak» elkarrizketan.

## Paneleko botoiak eta aukerak

| Kontrola | Ekintza |
|---|---|
| «Neurtu» | Hautatutako puntua neurtzen du |
| «Gehitu lotura-puntua» | Lotura-puntu berri bat neurtzen du |
| «Kendu neurketa» | Neurketa ezabatzen du; lotura-puntua bada, puntua kentzen du |
| «Saltatu» | Hurrengo kontrol-puntua hautatzen du, neurtu gabe |
| «Irudiko hondar handiena» | Irudietako batean pixeletan errore handiena duen puntura doa |
| «Lurzoruko hondar handiena» | Metrotan errore handiena duen kontrol-puntura doa |
| «Gorde txostena…» | Testu-txosten bat gordetzen du (`informe-ajuste-en-bloque-de-rpc.txt` proposatzen da) |
| «Aplikatu» | Zuzenketak idazten ditu, bikotea berriro erakusten du eta komandoa amaitzen du |
| «Hautatu automatikoki hurrengo kontrol-puntua eta eskatu haren neurketa» | Lehenespenez aktibatuta |

Taulak «Izena», «Mota» («Kontrola» edo «Lotura»), «Neurtua» dagoen, irudi bakoitzeko kokapena pixeletan
(«Ezk. lerr. (px)», «Ezk. zut. (px)», «Esk. lerr. (px)» eta «Esk. zut. (px)»; Ezk. ezkerrekoa da eta Esk.
eskuinekoa) eta «E (m)», «N (m)» eta «h (m)» koordenatuak (ekialdea, iparraldea eta altuera elipsoidala)
erakusten ditu. «Hondarrak» atalak batezbestekoa, gehienekoa eta RMSa (karratuen batezbestekoaren erroa)
laburbiltzen ditu.

## Zer parametro doitzen diren

| Neurtutako puntuak | Doikuntza |
|---|---|
| Lotura-puntuak soilik, 3 baino gutxiago | Ezkerreko irudia ez da doitzen; eskuinekoa desplazatu baino ez da egiten |
| Kontrol-puntu bat eta gutxienez lotura-puntu bat | Irudi bakoitzaren desplazamendua (A0, B0) soilik |
| Lotura-puntuak soilik, 3 edo gehiago, edo beste kasu batzuk | Parametro guztiak |

## Idazten dituen fitxategiak

«Aplikatu» aukerak `<nombre de la imagen>.digi3d_rpcba` idazten du irudi bakoitzaren ondoan. StereoSat-ek
irudia irekitzen duen bakoitzean irakurtzen du. Zuzenketa kentzeko, ezabatu bi fitxategiak. Neurketen saioa
gorde egiten da, eta bikote bera irekitzean berreskuratzen da.

## Ohiko mezuak

| Mezua | Zer egin |
|---|---|
| «Doikuntzak irudi lokalak behar ditu: bikoteko irudi bat urrunekoa da.» | Deskargatu irudiak eta ireki zure ekipotik |
| «Ezin izan da … puntu-fitxategia irakurri: …» | Zuzendu fitxategia, adibidez errepikatutako izenak |
| «Puntu-fitxategiko … lerro ez dira kontrol-puntuak (puntu bakoitzak izena, X, Y eta Z behar ditu) eta ez dira kontuan hartu.» | Berrikusi lerro horiek |
| «Emaitzarik ez: kalkulua ez da konbergitu.» | Berrikusi neurketak eta koordenatu-sistema |
| «Ez dago aplikatzeko baliozko emaitzarik.» | Neurtu puntuak emaitza lortu arte |
| «… kontrol-puntu ezin dira bikotearen koordenatu-sistemara bihurtu (latitudea edo longitudea tartetik kanpo dago, edo ez dago bihurketarik), eta ez dira erabiltzen: …» | Egiaztatu aukeratutako sistema |
