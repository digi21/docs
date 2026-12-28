# Obrir imatges
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat obre imatges del teu equip i d'un contenidor d'Azure Blob Storage (un magatzem de fitxers al
núvol de Microsoft). Cada imatge oberta apareix al [tauler «Capes»](panel-capas.md).

## Formats

| Format | Des del teu equip | Des d'una adreça web (URL) |
|---|---|---|
| TIFF tessel·lat (dividit en blocs quadrats) | Sí | Sí |
| COG (Cloud Optimized GeoTIFF, un TIFF tessel·lat amb nivells reduïts) | Sí | Sí |
| TIFF en tires (dividit en files) | Sí, després de convertir-lo en COG | No |
| JPEG 2000 (`.jp2`, `.j2k`) | Sí, després de convertir-lo en COG | No |
| Producte DIMAP (format de lliurament d'imatges com les Pléiades; se n'obre el fitxer `DIM_*.XML`) amb imatges JPEG 2000 | Sí, després de convertir-lo en COG | No |

Les mostres han de ser enters sense signe de 8 o 16 bits (12 bits amb compressió JPEG).

## Coeficients RPC

Per formar un parell, les dues imatges necessiten els seus coeficients polinòmics racionals (RPC), el model
que relaciona cada píxel amb un punt del terreny. StereoSat els busca a:

- la mateixa imatge (etiqueta TIFF 50844);
- els fitxers de la mateixa carpeta `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` i `DIM_*.xml`.

Si StereoSat no troba els RPC d'una imatge d'un parell, et demana que triïs el fitxer. Si hi ha un
fitxer `<nombre de la imagen>.digi3d_rpcba` al costat de la imatge, StereoSat aplica aquesta correcció als RPC.
Aquest fitxer l'escriu l'[ajust en bloc dels RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Obrir fitxers del teu equip

1. Prem «Afegeix imatges…» al tauler «Capes».
2. Selecciona un o més fitxers.
3. Prem «Obre» al selector de fitxers.

Si encara no es veu cap imatge al centre de la finestra:

- Amb un fitxer, StereoSat mostra aquesta imatge.
- Amb dos fitxers, StereoSat els mostra com un parell estereoscòpic: el primer és la imatge de l'ull
  esquerre i el segon, la de l'ull dret.
- Amb tres o més, StereoSat mostra la primera imatge i afegeix les altres a la llista del tauler «Capes».

Si ja es veu una imatge o un parell, StereoSat no canvia el que estàs veient: afegeix les imatges noves a la
llista del tauler «Capes». Per veure-les, fes servir els botons de la seva fila (vegeu [Tauler «Capes»](panel-capas.md)).

L'ordre «Obre imatge…» del [quadre d'ordres](cuadro-de-comandos.md) obre el mateix selector de fitxers
que «Afegeix imatges…».
L'ordre «Obre parell estereoscòpic…» demana dos fitxers, l'un darrere l'altre: primer la imatge esquerra i
després la dreta.

Un fitxer TIFF local amb una sola banda de coma flotant de 32 bits es carrega com a
[model digital de superfícies](modelos-digitales-de-superficies.md), no com a imatge.

## Convertir un TIFF en tires

StereoSat mostra el quadre «Vols convertir el TIFF en un COG?». El fitxer original no es modifica.

1. Prem «Converteix» per crear `<nombre>_cog.tif` a la carpeta de la imatge, o «Tria la ubicació…» per
   desar-lo en una altra carpeta.
2. Espera que acabi la conversió. StereoSat carrega la còpia.

## Convertir un JPEG 2000 o un producte DIMAP

Quan tornes a obrir una imatge JPEG 2000 o un producte DIMAP, StereoSat reutilitza el COG existent,
tret que els fitxers originals hagin canviat.

1. Llegeix al quadre «Vols convertir la imatge JPEG 2000 en un COG?» el camí del COG, la seva mida estimada i
   l'espai lliure necessari.
2. Prem «Converteix» o «Tria la ubicació…».
3. Segueix el progrés a [Tasques en segon pla](tareas-en-segundo-plano.md).

Les conversions s'executen d'una en una. Les parts d'un producte DIMAP formen una sola imatge. En un
parell, StereoSat carrega les dues imatges quan acaben les dues conversions. «Converteix» està deshabilitat
si la destinació no és vàlida, i el quadre n'indica el motiu (per exemple, el disc no té espai).

## Obrir des d'una adreça web

L'enllaç ha de ser el d'un contenidor públic o portar una signatura d'accés compartit (SAS, un permís
temporal inclòs a l'enllaç) que permeti llegir i llistar. L'enllaç pot acabar en una carpeta del
contenidor.

1. Prem «Afegeix des d'un URL…» al tauler «Capes».
2. Enganxa l'enllaç a «Enllaç del contenidor».
3. Prem «Mostra les imatges». Les llistes mostren els fitxers `.tif` i `.tiff`.
4. Selecciona la imatge esquerra i la dreta. Per carregar una sola imatge, tria «(cap)» a
   «Imatge dreta».
5. Prem «Obre».

L'ordre «Obre imatge des d'un URL…» mostra el quadre amb una llista d'imatges.
L'ordre «Obre parell des d'un URL…» mostra el quadre amb llistes separades per a les imatges esquerra
i dreta. StereoSat no desa la signatura SAS al registre ni a la configuració.

## Missatges d'error

| Missatge | Què cal fer |
|---|---|
| «La signatura d'accés de l'enllaç va caducar el … Demana un enllaç nou.» | Demana un enllaç nou al propietari del contenidor |
| «La signatura d'accés ha de permetre llegir i llistar (sp=rl).» | Demana un enllaç amb permisos de lectura i llistat |
| «El contenidor no té imatges .tif ni .tiff.» | Comprova la carpeta de l'enllaç |
| «La imatge no està tessel·lada» | Amb una imatge remota, converteix-la en COG i puja-la al contenidor |
| «No s'han trobat els coeficients RPC» | Copia el fitxer RPC al costat de la imatge o tria'l quan StereoSat ho demani |
| «Les imatges no se superposen» | Tria dues imatges que cobreixin el mateix terreny |
| «Les dues imatges són el mateix fitxer» | Tria dues imatges diferents |
| «Compressió no admesa», «Model de color no admès» o «Format de mostra no admès» | Converteix la imatge a un format admès |

Si la signatura SAS caduca amb la imatge oberta, StereoSat demana un enllaç nou del mateix contenidor.
