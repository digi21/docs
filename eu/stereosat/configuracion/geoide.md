# Geoidea
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

«Geoidea» atalak EGM2008 geoidearen sareta deskargatzen du. Geoidea altuera ortometrikoen (mapek erabiltzen
dituztenen) erreferentzia-gainazala da, eta EGM2008 National Geospatial-Intelligence Agency (NGA)
erakundearen 2008ko Lurraren grabitate-eredua da. Saretak arku-minutu 1eko bereizmena du, 933 MB hartzen
ditu (1 MB = 1.000.000 byte), eta StereoSat-ek ez dakar.

Sareta beharrezkoa da honetarako:

- kurtsorearen EGM2008 altuera erakusteko (ikusi [«Koordenatuak»](coordenadas.md));
- EGM2008 altuerak dituen [gainazalen eredu digital](../modelos-digitales-de-superficies.md) (GED) bat erabiltzeko;
- EGM2008 altuerak idazteko «Joan koordenatuetara» aukeran eta RPC (koefiziente polinomiko arrazionalak)
  bloke-doikuntzaren puntu-fitxategian.

## Deskargatu

1. Sakatu «Deskargatu».
2. Berretsi «EGM2008 sareta deskargatu?» elkarrizketan.
3. Jarraitu aurrerapenari atal honetan edo [Atzeko planoko atazak](../tareas-en-segundo-plano.md) atalean.
   Sakatu «Utzi» deskarga gelditzeko.

Egoera «Deskargatu gabe» izatetik «Deskargatuta (…)» izatera pasatzen da. Sareta hemen gordetzen da:
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Ezabatu

1. Sakatu «Ezabatu».
2. Berretsi «EGM2008 sareta ezabatu?» elkarrizketan. StereoSat-ek EGM2008 altuerak erakusteari uzten dio.

## Erroreak

| Mezua | Zer egin |
|---|---|
| «Deskargak huts egin du: …» | Egiaztatu konexioa eta leku librea, eta deskargatu berriro |
| «deskargatutako fitxategiak ez du espero zen tamaina. Deskargatu berriro.» | Deskargatu berriro |
| «zerbitzariak ez du daturik bidali 60 segundoz. Saiatu berriro deskargatzen.» | Saiatu berriro geroago |
| «Ezin izan da sareta ezabatu: …» | Konpondu mezuak adierazitako arrazoia, adibidez erabiltzen ari den fitxategi bat, eta ezabatu berriro |
