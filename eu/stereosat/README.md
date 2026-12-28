# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat Windowsen satelite-irudien bikote estereoskopikoak ikusteko doako programa da. Bikote
estereoskopiko bat lur-eremu berari kokaleku desberdinetatik ateratako bi irudik osatzen dute. StereoSat-ek
bi irudien koefiziente polinomiko arrazionalak irakurtzen ditu (RPC, irudi bateko pixel bakoitza lurreko
puntu batekin lotzen duen eredu matematikoa), bikotearen geometria kalkulatzen du eta begi bakoitzari irudi bat erakusten dio.

![StereoSat-en leihoa, bikote bat anaglifoan irekita, «Geruzak» panela ezkerrean eta koordenatuak irudiaren gainean](../images/stereosat-ventana.jpg)

## Eskakizunak

- 64 biteko Windows 10, 2004 bertsioa (19041 konpilazioa) edo berriagoa.
- Direct3D 11 onartzen duen txartel grafikoa.
- Interneteko konexioa, web-helbide batetik irudiak irekitzeko, geoidearen sareta deskargatzeko, mapak
  irekitzeko, luzapenak instalatzeko eta lizentziak aktibatzeko.

Interfazea alemanez, katalanez, gaztelaniaz, euskaraz, finlandieraz, frantsesez, galegoz, ingelesez, italieraz, portugesez eta suedieraz dago.
StereoSat-ek Windowsen hizkuntza erabiltzen du, eta, hizkuntza hori bederatzi horietako bat ez bada, ingelesa erabiltzen du.

## Leihoaren atalak

| Atala | Edukia | Orria |
|---|---|---|
| Ribbon (aukeren zinta) | «Hasiera» fitxa eta instalatutako luzapenen fitxak | [«Hasiera» fitxa](pestana-inicio/README.md) |
| Titulu-barra | «Sortu laguntza-ticketa» botoia, galdera-ikurra duen «Erakutsi tutoriala» botoia eta engranajea duen «Ezarpenak» botoia | [Ezarpenak](configuracion/README.md) |
| «Geruzak» panela | Kargatutako irudiak eta gainazal-eredu digitalak | [«Geruzak» panela](panel-capas.md) |
| Irudiaren eremua, erdian | Irudia edo bikotea, eta kurtsorearen koordenatuak | [Lehen urratsak](primeros-pasos.md) |
| «Atzeko planoko zereginak» panela | Bihurketen, deskargen eta kalkuluen aurrerapena | [Atzeko planoko zereginak](tareas-en-segundo-plano.md) |
| «Denda» panela | Luzapenen instalazioa | [Denda](tienda.md) |

StereoSat-ek panelen kokapena gordetzen du leihoa ixtean, eta abiaraztean leheneratzen du.

## Laguntza F1 teklarekin

F1 teklak `help` komandoa exekutatzen du. Komando horrek interfazeko elementu aktiboaren laguntza-orria
irekitzen du arakatzaile lehenetsian, interfazearen hizkuntzan. Adibidez:

- «Geruzak» panela aktibo dagoenean, F1 teklak «Geruzak» panelaren orria irekitzen du.
- Ezarpenen leihoa aktibo dagoenean, F1 teklak hautatutako atalaren orria irekitzen du.
- Komando baten koadroa edo panela irekita dagoenean, F1 teklak komando horren orria irekitzen du.
- «Hasiera» fitxa aktibo dagoenean eta beste elementurik aktibo ez dagoenean, F1 teklak «Hasiera» fitxaren orria irekitzen du.

Interfazeko elementu aktiboak laguntza-orririk ez badu, F1 teklak hasierako orri hau irekitzen du. Beste tekla bat erabiltzeko,
aldatu `help` komandoaren lasterbidea [Teklatuko lasterbideak](configuracion/atajos.md) atalean.

## Laguntza teknikoa

Digi21-i kontsulta bat egiteko edo arazo baten berri emateko, sakatu titulu-barrako «Sortu laguntza-ticketa»
botoia, galdera-ikurraren ezkerrean. Urratsak
[Arazo baten berri ematea](configuracion/acerca-de.md#arazo-baten-berri-ematea) atalean daude.

## Aurkibidea

- [Lehen urratsak](primeros-pasos.md)
- [Irudiak irekitzea](abrir-imagenes.md)
- [«Geruzak» panela](panel-capas.md)
- [Gainazal-eredu digitalak](modelos-digitales-de-superficies.md)
- [«Hasiera» fitxa](pestana-inicio/README.md)
- [Komando-koadroa](cuadro-de-comandos.md)
- [Atzeko planoko zereginak](tareas-en-segundo-plano.md)
- [Denda](tienda.md)
- [Ezarpenak](configuracion/README.md)
- [Luzapenak](extensiones/README.md)

## StereoSat-en fitxategiak

| Fitxategia edo karpeta | Edukia |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Ezarpenen aukerak |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | Panelen kokapena |
| `%LOCALAPPDATA%\StereoSat\` | Geoidearen sareta, instalatutako luzapenak eta haien datuak, eta erabiltzeko baimena |
| `%TEMP%\StereoSat.WinUI.log` | Errore-erregistroa; bidali arazo baten berri ematen baduzu |

Microsoft Storetik instalatutako bertsioan, Windowsek `%APPDATA%` eta `%LOCALAPPDATA%` aplikazioaren
datu-karpetara birbidera ditzake.
