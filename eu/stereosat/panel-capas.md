# «Geruzak» panela
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

«Geruzak» panelak kargatutako irudiak eta [gainazalen eredu digitalak](modelos-digitales-de-superficies.md)
(GED, altueren saretak) biltzen ditu. Bertan aukeratzen duzu begi bakoitzak zer irudi ikusten duen.

![«Geruzak» panela, ezkerreko eta eskuineko irudiak markatuta, hirugarren irudi bat markatu gabe eta GED bat](../images/stereosat-capas.png)

## Botoiak

| Botoia | Ekintza |
|---|---|
| «Gehitu irudiak…» | Zure ekipoko fitxategiak irekitzen ditu (ikusi [Irudiak irekitzea](abrir-imagenes.md)) |
| «Gehitu URL batetik…» (hodeiaren ikonoa) | Azure Blob Storage-ko kontainer bateko irudiak irekitzen ditu |

## Irudi baten errenkada

| Elementua | Ekintza |
|---|---|
| Kontrol-laukia («Erakutsi edo ezkutatu irudia») | Irudiaren bistaratzea erakutsi edo ezkutatzen du; irudiak kargatuta jarraitzen du |
| Izena eta tamaina pixeletan | Erakuslea gainean gelditzean, bidea edo web-helbidea erakusten du, sarbide-sinadurarik gabe |
| «L» («Ezker begiaren irudia») | Ezker begirako irudia aukeratzen du |
| «R» («Eskuin begiaren irudia») | Eskuin begirako irudia aukeratzen du |
| «×» («Kendu irudia») | Irudia kargatutako irudien zerrendatik kentzen du; ez du fitxategia ezabatzen |

## Bikote bat osatzea

1. Sakatu «L» ezker begiaren irudian.
2. Sakatu «R» eskuin begiaren irudian.

StereoSat-ek bikotea erakusten du. Marka bakoitza gehienez irudi batean dago, eta irudi bakoitzak gehienez
marka bat du. Marka bakarrarekin, StereoSat-ek markatutako irudia bakarrik erakusten du. Bikotea osatu ezin
bada (irudi batek koefiziente polinomiko arrazionalik, RPCrik, ez duelako edo bi irudiak gainjartzen ez
direlako), StereoSat-ek arrazoia erakusten du eta irudi bati egindako azken «L» edo «R» esleipena desegiten du. Bikoteko irudi bat paneletik
kentzen baduzu, StereoSat-ek bestea bakarrik erakusten du.

## Irudi baten laster-menua

Egin klik eskuineko botoiarekin errenkadan.

| Aukera | Ekintza |
|---|---|
| «Zoom hedadura» | Ikuspegia leihora egokitzen du; gaituta dago irudia erakusten bada |
| «Erakutsi bakarrik» | Irudia bikoterik osatu gabe erakusten du |
| «Banden ordena» | Banda bakoitza zer den adierazten du; 2 banda edo gehiago dituzten irudietan agertzen da |
| «Propietateak…» | Bidea edo URLa, tamaina, piramidearen mailak (irudiaren kopia txikituak), bandak, lagin bakoitzeko bitak eta RPCen jatorria erakusten ditu |

Errenkadan klik bikoitza egiteak «Zoom hedadura» exekutatzen du irudia erakusten bada; bestela, irudia
bakarrik erakusten du.

## Banden ordena

Banda bat irudi multiespektral baten kanaletako bakoitza da, adibidez gorria edo infragorri hurbila.
StereoSat-ek metadatuen bidez identifikatzen ditu bandak. Irudiak metadaturik ez badu, ordena bat
suposatzen du: 4 bandako irudi batean, urdina, berdea, gorria eta infragorria. Koloreak zuzenak ez badira,
aldatu ordena:

1. Egin klik eskuineko botoiarekin irudian.
2. Hautatu «Banden ordena».
3. Aukeratu aukera bat.

Lehen aukera «Automatikoa» hitzarekin hasten da eta identifikatutako ordena eta haren jatorria adierazten
ditu. Gainerakoak banda kopuruaren araberakoak dira:

| Bandak | Aukerak |
|---|---|
| 2 | «Grisa, gardentasuna» eta «Bi banda» |
| 4 | «Gorria, Berdea, Urdina, Infragorri hurbila 1», «Urdina, Berdea, Gorria, Infragorri hurbila 1», «Gorria, Berdea, Urdina, Gardentasuna» eta «Identifikatu gabe» |
| 8 | «WorldView» (ondoren haren bandak dituela) eta «Identifikatu gabe» |
| Beste kopuru bat, 3 edo gehiago | «Identifikatu gabe» |

StereoSat-ek erabiltzen dituen banda-izenak hauek dira: «Kostaldeko urdina», «Urdina», «Berdea», «Horia»,
«Gorria», «Gorriaren ertza», «Infragorri hurbila 1», «Infragorri hurbila 2», «Pankromatikoa» eta
«Gardentasuna». Funtzio ezagunik ez duen bandari «Banda» deitzen zaio, ondoren haren zenbakia jarrita.
StereoSat-ek irudi horretarako aukera gogoratzen du. «Automatikoa» aukerak hautatutako irudirako gordetako banden ordena ezabatzen du.
Pantailan ikusten diren bandak [«Bandak»](pestana-inicio/imagen.md) botoian aukeratzen dira.

## GED baten errenkada

GEDak irudien azpian agertzen dira, kargatu diren ordenan. Errenkada bakoitzak izena, tamaina gelaxkatan,
gelaxkaren aldea metrotan eta «×» («Kendu GEDa») botoia erakusten ditu. StereoSat-ek ez ditu GEDak marrazten.
