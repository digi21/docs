# GED eta hodei trinkoa
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

«Kalkulatu GED» luzapenak bikoteko bi irudiek hartzen duten eremuaren altuerak kalkulatzen ditu. Bi
irudietan xehetasun berak bilatzen ditu (korrelazio trinkoa), eta emaitza gainazalen eredu digital gisa
(GED, lurzoruaren eta haren gainean dagoenaren altuera duen sareta bat), LAS puntu-hodei gisa (puntu-hodeiak
trukatzeko formatua) edo bi modutan gordetzen du. Koefiziente polinomiko arrazionalak (RPC) dituen bikote
bat eta [lizentzia](README.md) bat behar ditu. Altuerak elipsoidalak dira, RPCetakoak bezala.

## Kalkulatu

![«Kalkulatu GED» koadroa, gelaxkaren aldearekin, irteerako fitxategiekin eta puntu kopuruaren estimazioarekin](../../images/stereosat-mds.png)

1. Ireki bikote bat.
2. Sakatu «Kalkulatu GED», «GED» fitxako «Korrelazio trinkoa» taldean.
3. Doitu aukerak eta sakatu «Kalkulatu».
4. Aukeratu non gorde fitxategi bakoitza.
5. Jarraitu aurrerapenari [Atzeko planoko atazak](../tareas-en-segundo-plano.md) atalean.

| Aukera | Eragina | Lehenetsia |
|---|---|---|
| «Gelaxkaren aldea (m)» | GEDaren gelaxka bakoitzaren aldea. Alde txikiagoak xehetasun gehiago ematen du eta denbora gehiago behar du | Ezkerreko irudiko pixel baten tamaina lurzoruan |
| «Gorde GEDa GeoTIFF gisa» | GeoTIFF bat idazten du (geoerreferentzia duen TIFFa) | Aktibatuta |
| «Kargatu GEDa kalkulua amaitzean» | GEDa «Geruzak» panelera gehitzen du | Aktibatuta; GeoTIFFarekin soilik |
| «Gorde LAS puntu-hodei bat ezkerreko irudiaren kolorearekin» | Puntu-hodeia idazten du | Desaktibatuta |

LAS puntu-hodeiaren irteera aktibatzen baduzu, elkarrizketa-koadroak gehieneko puntu kopurua eta LAS
fitxategiaren gutxi gorabeherako tamaina adierazten ditu.

## Idazten dituen fitxategiak

| Fitxategia | Proposatutako izena | Edukia |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Altuerak metrotan, 32 biteko koma higikorrean gordeta, bikotearen koordenatu-sisteman; -32767 balioak altuerarik gabeko gelaxka adierazten du |
| LAS 1.2 | GeoTIFFaren izena `.las` luzapenarekin, edo `<imagen izquierda>_nube.las` | Puntu bat altuera duen gelaxka bakoitzaren erdian, ezkerreko irudiaren kolorearekin |

Kalkulua bertan behera uztean, aldi baterako fitxategiak ezabatzen dira eta lehendik zeuden helburuko
fitxategiak mantentzen dira.

## Altuerarik gabeko eremuak

Gelaxka bat altuerarik gabe geratzen da bi irudietan xehetasun bera aurkitu ezin denean: gainazal
uniformeetan, uretan, itzaletan edo ezkutuko eremuetan. Banda guztietan gehieneko balioa duten pixelak,
irudi baten ertz zurikoak adibidez, daturik gabekotzat hartzen dira.

## Ohiko mezuak

| Mezua | Zer egin |
|---|---|
| «Gelaxkaren aldeak 0 m baino handiagoa den zenbaki bat izan behar du.» | Idatzi zenbaki bat |
| «Aukeratu gutxienez irteera bat: GeoTIFFa edo LAS puntu-hodeia.» | Aktibatu gordetzeko lauki bat |
| «GeoTIFFa eta LAS fitxategia ezin dira fitxategi bera izan. Aukeratu bide desberdin bat fitxategi bakoitzerako.» | Aukeratu bi bide |
| «Gelaxkaren aldea … m izanik, GEDak … gelaxka baino gehiago izango lituzke alde bakoitzeko. Aukeratu gelaxka-alde handiagoa.» | Handitu gelaxkaren aldea |
| «Gelaxkaren alde honekin, saretak … gelaxka ditu, LAS 1.2 fitxategi batek onartzen dituen … puntuak baino gehiago. Aukeratu gelaxka-alde handiagoa.» | Handitu «Gelaxkaren aldea (m)» edo desmarkatu «Gorde LAS puntu-hodei bat ezkerreko irudiaren kolorearekin» |
| «Ezin da GeoTIFFa idazteko modu esklusiboan ireki. GEDa «Geruzak» panelean kargatuta badago, kendu paneletik eta kalkulatu berriro. Xehetasuna: …» | Kendu GEDa paneletik |
| «Ezin izan da … irudia irakurri: …» | Egiaztatu irudia oraindik eskuragarri dagoela |
| «Bi irudien RPCen altuera-tarteak (HEIGHT_OFF ± HEIGHT_SCALE) ez dira gainjartzen edo ez dira baliozkoak.» | Egiaztatu RPC bakoitza dagokion irudiarena dela |
