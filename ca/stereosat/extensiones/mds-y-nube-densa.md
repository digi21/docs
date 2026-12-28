# MDS i núvol dens
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

L'extensió «Calcula MDS» calcula les alçades de la zona que cobreixen les dues imatges del parell. Busca en
totes dues els mateixos detalls (correlació densa) i desa el resultat com a model digital de superfícies (MDS,
una reixa amb l'alçada del terreny i del que hi ha al damunt), com a núvol de punts LAS (format
d'intercanvi de núvols de punts) o de totes dues maneres. Necessita un parell amb coeficients polinòmics racionals (RPC) i
una [llicència](README.md). Les alçades són el·lipsoïdals, com les dels RPC.

## Calcular

![Quadre «Calcula MDS» amb el costat de la cel·la, els fitxers de sortida i l'estimació del nombre de punts](../../images/stereosat-mds.png)

1. Obre un parell.
2. Prem «Calcula MDS» a la pestanya «MDS», grup «Correlació densa».
3. Ajusta les opcions i prem «Calcula».
4. Tria on vols desar cada fitxer.
5. Segueix el progrés a [Tasques en segon pla](../tareas-en-segundo-plano.md).

| Opció | Efecte | Per defecte |
|---|---|---|
| «Costat de la cel·la (m)» | El costat de cada cel·la de l'MDS. Un costat més petit dona més detall i triga més | La mida sobre el terreny d'un píxel de la imatge esquerra |
| «Desa l'MDS com a GeoTIFF» | Escriu un GeoTIFF (TIFF amb georeferència) | Activada |
| «Carrega l'MDS quan acabi el càlcul» | Afegeix l'MDS al panell «Capes» | Activada; només amb el GeoTIFF |
| «Desa un núvol de punts LAS amb el color de la imatge esquerra» | Escriu el núvol de punts | Desactivada |

Si actives la sortida de núvol de punts LAS, el quadre indica el nombre màxim de punts i la mida estimada
del fitxer LAS.

## Fitxers que escriu

| Fitxer | Nom proposat | Contingut |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Alçades en metres desades en coma flotant de 32 bits, en el sistema de coordenades del parell; -32767 indica una cel·la sense alçada |
| LAS 1.2 | El nom del GeoTIFF amb `.las`, o `<imagen izquierda>_nube.las` | Un punt al centre de cada cel·la amb alçada, amb el color de la imatge esquerra |

La cancel·lació esborra els fitxers temporals i conserva els fitxers de destinació que ja existien.

## Zones sense alçada

Una cel·la queda sense alçada si les dues imatges no permeten trobar el mateix detall: superfícies uniformes,
aigua, ombres o zones ocultes. Els píxels amb totes les bandes al valor màxim, com ara la vora blanca d'una
imatge, es consideren sense dada.

## Missatges freqüents

| Missatge | Què cal fer |
|---|---|
| «El costat de la cel·la ha de ser un nombre més gran que 0 m.» | Escriu un nombre |
| «Tria almenys una sortida: el GeoTIFF o el núvol de punts LAS.» | Activa una casella de desament |
| «El GeoTIFF i el fitxer LAS no poden ser el mateix fitxer. Tria un camí diferent per a cada fitxer.» | Tria dos camins |
| «Amb un costat de cel·la de … m, l'MDS tindria més de … cel·les per costat. Tria un costat de cel·la més gran.» | Augmenta el costat de la cel·la |
| «Amb aquest costat de cel·la, la reixa té … cel·les, més dels … punts que admet un fitxer LAS 1.2. Tria un costat de cel·la més gran.» | Augmenta «Costat de la cel·la (m)» o desmarca «Desa un núvol de punts LAS amb el color de la imatge esquerra» |
| «El GeoTIFF no es pot obrir en exclusiva per a l'escriptura. Si l'MDS està carregat al panell «Capes», treu-lo del panell i torna'l a calcular. Detall: …» | Treu l'MDS del panell |
| «No s'ha pogut llegir la imatge …: …» | Comprova que la imatge continua accessible |
| «Els intervals d'alçades dels RPC de les dues imatges (HEIGHT_OFF ± HEIGHT_SCALE) no se superposen o no són vàlids.» | Comprova que cada RPC correspon a la seva imatge |
