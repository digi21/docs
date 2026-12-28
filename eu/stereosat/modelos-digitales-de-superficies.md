# Gainazalen eredu digitalak
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Gainazalen eredu digitala (GED; ingelesez, DSM) lurraren eta haren gainean dagoenaren (eraikinak, zuhaitzak)
altuera gordetzen duen sareta da. StereoSat-ek kargatutako GEDak erabiltzen ditu kurtsorea altuera egokian
kokatzeko, eta luzapenek ortoargazkiak kalkulatzeko erabiltzen dituzte. StereoSat-ek ez ditu GEDak marrazten.

## Fitxategiaren eskakizunak

- Koma higikorreko 32 biteko zenbakien banda bakarra duen TIFF fitxategi lokal bat.
- GeoTIFF georeferentziazioa (saretaren kokapena lurrean), iparrera orientatuta eta biraketarik gabe.
- EPSG kodea duen koordenatu-erreferentziako sistema proiektatu bat (Petrolio eta Gas Ekoizleen Nazioarteko
  Elkartearen (IOGP) koordenatu-sistemen erregistroa).
- Altuera elipsoidalak (elipsoidearen gainean neurtuak, koefiziente polinomiko arrazionalenak, RPCenak,
  bezala) edo EGM2008 altuerak (2008ko lurreko grabitazio-ereduaren geoideari dagozkionak,
  EPSG 3855 kodea).

## GED bat kargatzea

1. Sakatu «Gehitu irudiak…» [«Geruzak» panelean](panel-capas.md).
2. Hautatu GEDaren fitxategia. Irudiak eta GEDak aldi berean hauta ditzakezu.

GEDa irudien azpian agertzen da. Kentzeko, sakatu haren errenkadako «×» botoia.

## GEDa «Proiektatu Z» aukerarekin erabiltzea

1. Ireki bikote bat.
2. Sakatu [«Proiektatu Z»](pestana-inicio/raton.md).

Kurtsoreak bere kokapenean altuera duen zerrendako lehen GEDaren altuera hartzen du, alboko 4 gelaxken
artean interpolatuta. Ezein GEDk altuerarik ez duen tokietan, StereoSat-ek bi irudien korrelazioaren bidez
kalkulatzen du altuera. StereoSat-ek «(GED)» edo «(korrelazioa)» idazten du irudiaren gainean erakusten duen
altueraren ondoren.

## EGM2008 altuerak dituzten GEDak

EGM2008 altuerak erabiltzeko, geoidearen sareta behar da (933 MB). Sareta horrek altuera elipsoidalen eta
EGM2008 altueren arteko aldea biltzen du. Sareta eduki gabe EGM2008 GED bat kargatzen baduzu, StereoSat-ek
«EGM2008 geoidearen sareta deskargatu gabe» koadroa erakusten du:

1. Sakatu «Bai» sareta atzeko planoan deskargatzeko, edo «Ez» geroago deskargatzeko ezarpenetako
   [«Geoidea»](configuracion/geoide.md) atalean.

Saretarik gabe, GEDaren errenkadak «· EGM2008 (sareta deskargatu gabe)» testua du amaieran, eta
«Proiektatu Z» aukerak ez du GED hori erabiltzen.

## Kargatze-erroreak

«Ezin izan da GEDa kargatu» koadroak arrazoia adierazten du:

| Mezuan adierazitako arrazoia | Kausa |
|---|---|
| «Ezin da TIFF gisa ireki» | Fitxategia ezin da irakurri |
| «ez da onartzen den GED bat» | Ez du koma higikorreko 32 biteko banda bakarra |
| «ez du GeoTIFF georeferentziaziorik» | Fitxategiak ez du adierazten sareta non dagoen |
| «saretak iparrera orientatuta egon behar du, biraketarik gabe» | Sareta biratuta dago |
| «proiektatua izan behar du» edo «ez du EPSG koderik» | Koordenatu-sistema ez da onartzen |
| «koordenatu-erreferentziako sistema bertikala du» | Sistema bertikala ez da EGM2008 |
| «Ezin da EPSG koordenatu-erreferentziako sistema sortu» | StereoSat-ek ez du kode hori ezagutzen |

## GED bat sortzea

[GEDa eta puntu-hodei trinkoa](extensiones/mds-y-nube-densa.md) luzapenak bikote baten GEDa kalkulatzen du.
«Kargatu GEDa kalkulua amaitzean» aukera aktibatuta badago, StereoSat-ek «Geruzak» panelean kargatzen du.
