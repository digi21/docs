# Irudiak irekitzea
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat-ek zure ekipoko irudiak eta Azure Blob Storage-ko kontainer batekoak irekitzen ditu (Microsoft-en
hodeiko fitxategi-biltegi bat). Irekitako irudi bakoitza [«Geruzak» panelean](panel-capas.md) agertzen da.

## Formatuak

| Formatua | Zure ekipotik | Web-helbide batetik (URL) |
|---|---|---|
| TIFF lauzatua (bloke karratuetan banatua) | Bai | Bai |
| COG (Cloud Optimized GeoTIFF, maila txikituak dituen TIFF lauzatua) | Bai | Bai |
| Zerrendatan antolatutako TIFFa (errenkadetan banatua) | Bai, COG bihurtu ondoren | Ez |
| JPEG 2000 (`.jp2`, `.j2k`) | Bai, COG bihurtu ondoren | Ez |
| JPEG 2000 irudiak dituen DIMAP produktua (Pléiades bezalako irudiak banatzeko formatua; haren `DIM_*.XML` fitxategia irekitzen da) | Bai, COG bihurtu ondoren | Ez |

Laginek 8 edo 16 biteko zeinurik gabeko zenbaki osoak izan behar dute (12 bitekoak JPEG konpresioarekin).

## RPC koefizienteak

Bikote bat osatzeko, bi irudiek beren koefiziente polinomiko arrazionalak behar dituzte (RPC), pixel bakoitza
lurreko puntu batekin erlazionatzen duen eredua. StereoSat-ek hemen bilatzen ditu:

- irudian bertan (50844 TIFF etiketa);
- karpeta bereko `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` eta `DIM_*.xml` fitxategietan.

StereoSat-ek bikote bateko irudi baten RPCak aurkitzen ez baditu, fitxategia aukeratzeko eskatzen dizu.
Irudiaren ondoan `<nombre de la imagen>.digi3d_rpcba` fitxategia badago, StereoSat-ek zuzenketa hori aplikatzen
die RPCei. Fitxategi hori [RPCen bloke-doikuntzak](extensiones/ajuste-en-bloque-de-rpc.md) idazten du.

## Zure ekipoko fitxategiak irekitzea

1. Sakatu «Gehitu irudiak…» «Geruzak» panelean.
2. Hautatu fitxategi bat edo gehiago.
3. Sakatu «Ireki» fitxategi-hautatzailean.

Leihoaren erdian oraindik irudirik ikusten ez bada:

- Fitxategi batekin, StereoSat-ek irudi hori erakusten du.
- Bi fitxategirekin, StereoSat-ek bikote estereoskopiko gisa erakusten ditu: lehenengoa ezker begiaren
  irudia da, eta bigarrena, eskuin begiarena.
- Hiru edo gehiagorekin, StereoSat-ek lehen irudia erakusten du eta gainerakoak «Geruzak» paneleko zerrendara gehitzen ditu.

Dagoeneko irudi bat edo bikote bat ikusten bada, StereoSat-ek ez du aldatzen ikusten ari zarena: irudi berriak
«Geruzak» paneleko zerrendara gehitzen ditu. Haiek ikusteko, erabili dagokien errenkadako botoiak
(ikusi [«Geruzak» panela](panel-capas.md)).

[Komando-koadroko](cuadro-de-comandos.md) «Ireki irudia…» komandoak «Gehitu irudiak…» botoiaren
fitxategi-hautatzaile bera irekitzen du. «Ireki bikote estereoskopikoa…» komandoak bi fitxategi eskatzen ditu, bata bestearen ondoren:
lehenik ezkerreko irudia eta ondoren eskuinekoa.

Koma higikorreko 32 biteko banda bakarra duen TIFF fitxategi lokal bat
[gainazalen eredu digital](modelos-digitales-de-superficies.md) gisa kargatzen da, ez irudi gisa.

## Zerrendatan antolatutako TIFF bat bihurtzea

StereoSat-ek «TIFFa COG bihurtu?» koadroa erakusten du. Jatorrizko fitxategia ez da aldatzen.

1. Sakatu «Bihurtu» irudiaren karpetan `<nombre>_cog.tif` sortzeko, edo «Aukeratu kokalekua…» beste
   karpeta batean gordetzeko.
2. Itxaron bihurketa amaitu arte. StereoSat-ek kopia kargatzen du.

## JPEG 2000 bat edo DIMAP produktu bat bihurtzea

JPEG 2000 irudi bat edo DIMAP produktu bat berriro irekitzen duzunean, StereoSat-ek lehendik dagoen COGa
berrerabiltzen du, jatorrizko fitxategiak aldatu ez badira behintzat.

1. «JPEG 2000 irudia COG bihurtu?» koadroan, irakurri COGaren bidea, haren gutxi gorabeherako tamaina eta
   behar den leku librea.
2. Sakatu «Bihurtu» edo «Aukeratu kokalekua…».
3. Jarraitu aurrerapena [Atzeko planoko zereginak](tareas-en-segundo-plano.md) panelean.

Bihurketak banan-banan exekutatzen dira. DIMAP produktu baten zatiek irudi bakarra osatzen dute. Bikote
batean, StereoSat-ek bi irudiak kargatzen ditu bi bihurketak amaitzean. «Bihurtu» desgaituta dago
helburua baliozkoa ez bada, eta koadroak arrazoia adierazten du (adibidez, diskoan lekurik ez egotea).

## Web-helbide batetik irekitzea

Estekak kontainer publiko batena izan behar du, edo irakurtzeko eta zerrendatzeko baimena ematen duen
sarbide partekatuko sinadura bat izan behar du (SAS, estekan sartutako aldi baterako baimena). Estekak
kontainerraren karpeta batera eraman dezake.

1. Sakatu «Gehitu URL batetik…» «Geruzak» panelean.
2. Itsatsi esteka «Kontainerraren esteka» eremuan.
3. Sakatu «Erakutsi irudiak». Zerrendetan `.tif` eta `.tiff` fitxategiak agertzen dira.
4. Hautatu ezkerreko eta eskuineko irudiak. Irudi bakarra kargatzeko, aukeratu «(bat ere ez)»
   «Eskuineko irudia» zerrendan.
5. Sakatu «Ireki».

«Ireki irudia URL batetik…» komandoak irudien zerrenda bat duen koadroa erakusten du.
«Ireki bikote estereoskopikoa URL batetik…» komandoak ezkerreko eta eskuineko irudientzako zerrenda
bereiziak dituen koadroa erakusten du. StereoSat-ek ez du SAS sinadura erregistroan edo ezarpenetan gordetzen.

## Errore-mezuak

| Mezua | Zer egin |
|---|---|
| «Estekaren sarbide-sinadura … iraungi zen. Eskatu esteka berri bat.» | Eskatu esteka berri bat kontainerraren jabeari |
| «Sarbide-sinadurak irakurtzea eta zerrendatzea baimendu behar du (sp=rl).» | Eskatu irakurtzeko eta zerrendatzeko baimenak dituen esteka bat |
| «Kontainerrak ez du .tif edo .tiff irudirik.» | Egiaztatu estekaren karpeta |
| «Irudia ez dago lauzatuta» | Urruneko irudia bada, bihurtu COG eta igo kontainerrera |
| «Ez dira RPC koefizienteak aurkitu» | Kopiatu RPC fitxategia irudiaren ondoan edo aukeratu StereoSat-ek eskatzen duenean |
| «Irudiak ez dira gainjartzen» | Aukeratu lur-eremu bera hartzen duten bi irudi |
| «Bi irudiak fitxategi bera dira» | Aukeratu bi irudi desberdin |
| «Onartzen ez den konpresioa», «Onartzen ez den kolore-eredua» edo «Onartzen ez den lagin-formatua» | Bihurtu irudia onartutako formatu batera |

Irudia irekita dagoela SAS sinadura iraungitzen bada, StereoSat-ek kontainer beraren esteka berri bat eskatzen du.
