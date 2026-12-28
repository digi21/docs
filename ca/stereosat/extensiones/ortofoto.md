# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

L'extensió «Calcula ortofoto» genera una ortofoto: una imatge sense els desplaçaments de la perspectiva i
del relleu, que es pot superposar a un mapa. Fa servir una de les dues imatges del parell i les alçades d'un
model digital de superfícies (MDS) o una alçada constant. Necessita un parell amb coeficients polinòmics
racionals (RPC) i una [llicència](README.md).

## Calcular

![Part superior del quadre «Calcula ortofoto», amb la imatge d'origen i la mida del píxel](../../images/stereosat-ortofoto.png)

![Part inferior del quadre «Calcula ortofoto», amb la zona, la interpolació i les opcions de sortida](../../images/stereosat-ortofoto-opciones.png)

1. Obre un parell i, si vols fer servir un MDS, carrega'l al [panell «Capes»](../panel-capas.md).
2. Prem «Calcula ortofoto» a la pestanya «Ortofoto», grup «Ortorectificació».
3. Ajusta les opcions i prem «Calcula».
4. Tria el nom del GeoTIFF. Es proposa `<imagen>_orto.tif`.
5. Segueix el progrés a [Tasques en segon pla](../tareas-en-segundo-plano.md).

| Opció | Valors | Per defecte |
|---|---|---|
| «Imatge d'origen» | «Imatge esquerra» o «Imatge dreta» | Esquerra |
| «Mida del píxel (m)» | Més gran que 0 | La mida d'un píxel de la imatge sobre el terreny |
| «Alçades» | «MDS del panell «Capes»» o «Alçada constant» | «MDS del panell «Capes»» |
| «Alçada el·lipsoïdal constant (m)» | Només amb «Alçada constant» | L'alçada del cursor o, si no en té, la de referència de l'RPC |
| «Distància màxima de cerca per omplir forats de l'MDS (m)» | De 0 a 100, tots dos inclosos; 0 desactiva l'ompliment de forats de l'MDS | 10 |
| «Zona» | «Empremta de la imatge» (la zona que cobreix) o «Rectangle» | Empremta |
| «Est mínim (m)», «Nord mínim (m)», «Est màxim (m)», «Nord màxim (m)» | Només amb «Rectangle» | El rectangle que conté l'empremta |
| «Interpolació» | «Veí més proper», «Bilineal» o «Bicúbica» | «Bilineal» |
| «Desa un canal alfa (de transparència)» | Sí o no | Sí |
| «Escriu també un fitxer TIFF World File (.tfw)» | Sí o no | No |
| «Afegeix l'ortofoto al panell «Capes»» | Sí o no | Sí |

Si hi ha diversos MDS, StereoSat fa servir, per a cada punt de sortida, el primer de la llista que dona alçada
en aquell punt. L'ompliment de forats estima
l'alçada de les zones petites sense dada, com ara les que queden al costat dels arbres.

El quadre mostra la mida màxima estimada sense comprimir. Durant el càlcul, el disc necessita un espai lliure
quatre vegades superior a aquesta mida.

## Fitxers que escriu

- Un GeoTIFF optimitzat per al núvol (COG, amb tessel·les i nivells reduïts) amb totes les bandes de la imatge
  i, si ho tries, un canal alfa. Amb el canal alfa, els píxels sense alçada o sense imatge queden transparents.
- Si ho tries, un fitxer `.tfw`, un text de 6 línies amb la posició i la mida del píxel.

## Limitacions

StereoSat no detecta oclusions: amb un MDS, l'ortofoto pot repetir façanes sobre zones del terreny que
no apareixen a la imatge d'origen. Tampoc uneix les dues imatges en un mosaic.

## Missatges freqüents

| Missatge | Què cal fer |
|---|---|
| «Cap MDS del panell «Capes» no dona alçades. Carrega un MDS o tria una alçada constant.» | Carrega un MDS que cobreixi la zona |
| «El rectangle que conté els MDS del panell «Capes» que donen alçades no se superposa amb l'empremta de la imatge ….» | Carrega un MDS de la zona |
| «La mida del píxel ha de ser un nombre més gran que 0 m.» | Escriu un nombre |
| «Amb una mida de píxel de … m, l'ortofoto tindria més de … píxels per costat. Tria una mida de píxel més gran o una zona més petita.» | Augmenta el valor de «Mida del píxel (m)» |
| «El disc de … té … GB lliures, i el càlcul necessita … GB (quatre vegades la mida sense comprimir de l'ortofoto).» | Allibera espai o tria un altre disc |
| «L'ortofoto no pot substituir …. Si la imatge de destinació està carregada al panell «Capes», treu-la i torna-ho a provar.» | Treu-la del panell o fes servir un altre nom |
