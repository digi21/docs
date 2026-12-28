# Ortoargazkia
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

«Kalkulatu ortoargazkia» luzapenak ortoargazki bat sortzen du: perspektibak eta erliebeak eragindako
desplazamendurik gabeko irudi bat, mapa baten gainean jar daitekeena. Bikoteko bi irudietako bat eta
gainazalen eredu digital (GED) baten altuerak edo altuera konstante bat erabiltzen ditu. Koefiziente
polinomiko arrazionalak (RPC) dituen bikote bat eta [lizentzia](README.md) bat behar ditu.

## Kalkulatu

![«Kalkulatu ortoargazkia» koadroaren goiko aldea, jatorrizko irudiarekin eta pixelaren tamainarekin](../../images/stereosat-ortofoto.png)

![«Kalkulatu ortoargazkia» koadroaren beheko aldea, eremuarekin, interpolazioarekin eta irteerako aukerekin](../../images/stereosat-ortofoto-opciones.png)

1. Ireki bikote bat eta, GED bat erabili nahi baduzu, kargatu [«Geruzak» panelean](../panel-capas.md).
2. Sakatu «Kalkulatu ortoargazkia», «Ortoargazkia» fitxako «Ortozuzenketa» taldean.
3. Doitu aukerak eta sakatu «Kalkulatu».
4. Aukeratu GeoTIFFaren izena. `<imagen>_orto.tif` proposatzen da.
5. Jarraitu aurrerapenari [Atzeko planoko atazak](../tareas-en-segundo-plano.md) atalean.

| Aukera | Balioak | Lehenetsia |
|---|---|---|
| «Jatorrizko irudia» | «Ezkerreko irudia» edo «Eskuineko irudia» | Ezkerrekoa |
| «Pixelaren tamaina (m)» | 0 baino handiagoa | Irudiko pixel baten tamaina lurzoruan |
| «Altuerak» | ««Geruzak» paneleko GEDak» edo «Altuera konstantea» | ««Geruzak» paneleko GEDak» |
| «Altuera elipsoidal konstantea (m)» | «Altuera konstantea» aukerarekin soilik | Kurtsorearen altuera edo, halakorik ez badu, RPCaren erreferentzia-altuera |
| «GEDaren hutsuneak betetzeko gehieneko bilaketa-distantzia (m)» | 0 eta 100 artean, biak barne; 0 balioak GEDaren hutsuneak betetzea desaktibatzen du | 10 |
| «Eremua» | «Irudiaren aztarna» (hartzen duen eremua) edo «Laukizuzena» | Aztarna |
| «Gutxieneko ekialdea (m)», «Gutxieneko iparraldea (m)», «Gehieneko ekialdea (m)», «Gehieneko iparraldea (m)» | «Laukizuzena» aukerarekin soilik | Aztarna barne hartzen duen laukizuzena |
| «Interpolazioa» | «Auzokide hurbilena», «Bilineala» edo «Bikubikoa» | «Bilineala» |
| «Gorde alfa (gardentasun) kanal bat» | Bai edo ez | Bai |
| «Idatzi TIFF World File fitxategi bat ere (.tfw)» | Bai edo ez | Ez |
| «Gehitu ortoargazkia «Geruzak» panelera» | Bai edo ez | Bai |

Hainbat GED badaude, StereoSat-ek irteerako puntu bakoitzerako puntu horretan altuera ematen duen
zerrendako lehenengoa erabiltzen du. Hutsuneak
betetzeak daturik gabeko eremu txikien altuera estimatzen du, zuhaitzen ondoan geratzen direnena adibidez.

Elkarrizketa-koadroak konprimitu gabeko gehieneko tamaina estimatua erakusten du. Kalkuluan zehar, diskoan
tamaina hori halako lau egon behar da libre.

## Idazten dituen fitxategiak

- Hodeirako optimizatutako GeoTIFF bat (COG, teselak eta bereizmen txikiagoko mailak dituena), irudiaren
  banda guztiekin eta, hala aukeratzen baduzu, alfa kanal batekin. Alfa kanalarekin, altuerarik edo
  irudirik gabeko pixelak garden geratzen dira.
- Hala aukeratzen baduzu, `.tfw` fitxategi bat, pixelaren kokapena eta tamaina jasotzen dituen 6 lerroko testua.

## Mugak

StereoSat-ek ez ditu ezkutatzeak detektatzen: GED bat erabiliz gero, ortoargazkiak fatxadak errepika ditzake
jatorrizko irudian agertzen ez diren lurzoru-eremuen gainean. Ez ditu bi irudiak mosaiko batean elkartzen ere.

## Ohiko mezuak

| Mezua | Zer egin |
|---|---|
| ««Geruzak» paneleko GED batek ere ez du altuerarik ematen. Kargatu GED bat edo aukeratu altuera konstantea.» | Kargatu eremua hartzen duen GED bat |
| «Altuerak ematen dituzten «Geruzak» paneleko GEDak barne hartzen dituen laukizuzena ez da … irudiaren aztarnarekin gainjartzen.» | Kargatu eremuko GED bat |
| «Pixelaren tamainak 0 m baino handiagoa den zenbaki bat izan behar du.» | Idatzi zenbaki bat |
| «Pixelaren tamaina … m izanik, ortoargazkiak … pixel baino gehiago izango lituzke alde bakoitzeko. Aukeratu pixel-tamaina handiagoa edo eremu txikiagoa.» | Handitu «Pixelaren tamaina (m)» balioa |
| «… diskoak … GB ditu libre, eta kalkuluak … GB behar ditu (ortoargazkiaren konprimitu gabeko tamaina halako lau).» | Egin lekua edo aukeratu beste disko bat |
| «Ortoargazkiak ezin du … ordeztu. Helburuko irudia «Geruzak» panelean kargatuta badago, kendu eta saiatu berriro.» | Kendu paneletik edo erabili beste izen bat |
