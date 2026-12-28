# Models digitals de superfícies
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Un model digital de superfícies (MDS; en anglès, DSM) és una graella que desa l'alçada del terreny i del
que hi ha al damunt (edificis, arbres). StereoSat fa servir els MDS carregats per col·locar el cursor a l'alçada
correcta i les extensions els fan servir per calcular ortofotos. StereoSat no dibuixa els MDS.

## Requisits del fitxer

- Un fitxer TIFF local amb una sola banda de nombres de coma flotant de 32 bits.
- Georeferenciació GeoTIFF (la posició de la graella al terreny) amb el nord a dalt i sense gir.
- Un sistema de referència de coordenades projectat amb codi EPSG (el registre de sistemes de
  coordenades de l'Associació Internacional de Productors de Petroli i Gas (IOGP)).
- Alçades el·lipsoïdals (mesurades sobre l'el·lipsoide, com les dels coeficients polinòmics racionals,
  RPC) o alçades EGM2008 (referides al geoide del model gravitatori terrestre de 2008, codi
  EPSG 3855).

## Carregar un MDS

1. Prem «Afegeix imatges…» al [tauler «Capes»](panel-capas.md).
2. Selecciona el fitxer de l'MDS. Pots seleccionar alhora imatges i MDS.

L'MDS apareix sota les imatges. Per treure'l, prem el botó «×» de la seva fila.

## Fer servir l'MDS amb «Projecta Z»

1. Obre un parell.
2. Prem [«Projecta Z»](pestana-inicio/raton.md).

El cursor pren l'alçada del primer MDS de la llista que té alçada a la seva posició, interpolada entre les
4 cel·les veïnes. On cap MDS té alçada, StereoSat calcula l'alçada per correlació de les dues
imatges. StereoSat escriu «(MDS)» o «(correlació)» darrere de l'alçada que mostra sobre la imatge.

## MDS amb alçades EGM2008

Per fer servir alçades EGM2008 cal la reixa del geoide (933 MB), que conté la diferència entre les
alçades el·lipsoïdals i les EGM2008. Si carregues un MDS EGM2008 sense tenir-la, StereoSat mostra el quadre
«La reixa del geoide EGM2008 no està baixada»:

1. Prem «Sí» per baixar la reixa en segon pla, o «No» per baixar-la més tard a la secció
   [«Geoide»](configuracion/geoide.md) de la configuració.

Sense la reixa, la fila de l'MDS acaba en «· EGM2008 (reixa no baixada)» i «Projecta Z» no fa servir aquest MDS.

## Errors de càrrega

El quadre «No s'ha pogut carregar l'MDS» indica el motiu:

| Motiu del missatge | Causa |
|---|---|
| «no es pot obrir com a TIFF» | El fitxer no es pot llegir |
| «no és un MDS admès» | No té una sola banda de coma flotant de 32 bits |
| «no té georeferenciació GeoTIFF» | El fitxer no indica on és la graella |
| «la graella ha de tenir el nord a dalt, sense gir» | La graella està girada |
| «ha de ser projectat» o «no té codi EPSG» | El sistema de coordenades no està admès |
| «té un sistema de referència de coordenades vertical» | El sistema vertical no és EGM2008 |
| «No es pot crear el sistema de referència de coordenades EPSG» | StereoSat no coneix aquest codi |

## Crear un MDS

L'extensió [MDS i núvol dens](extensiones/mds-y-nube-densa.md) calcula l'MDS d'un parell. Si està activada
l'opció «Carrega l'MDS quan acabi el càlcul», StereoSat el carrega al tauler «Capes».
