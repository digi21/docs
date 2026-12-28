# Ajust en bloc d'RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

L'extensió «Ajust en bloc d'RPC» corregeix els coeficients polinòmics racionals (RPC, el model que
relaciona cada píxel amb un punt del terreny) de les dues imatges del parell perquè coincideixin amb punts
coneguts. Fa servir punts de suport (de coordenades conegudes) i punts de pas (el mateix detall mesurat en les dues
imatges, sense coordenades conegudes del terreny). Necessita un parell d'imatges locals amb RPC i una [llicència](README.md).

![Panell «Ajust en bloc d'RPC» amb els punts mesurats i la taula de residus](../../images/stereosat-ajuste-rpc.png)

## Preparar el fitxer de punts

Un punt per línia: nom, X, Y, Z i, si vols, una descripció. Els camps se separen amb espais,
tabuladors, comes, punts i coma o el signe igual, i els nombres fan servir el punt decimal. Els fitxers poden ser
`.txt`, `.csv` o `.xyz`, en UTF-8 o Windows-1252. No hi pot haver dos punts amb el mateix nom.

## Ajustar

1. Obre un parell i prem «Ajust en bloc d'RPC» a la pestanya «Ajust», grup «Orientació». El panell
   s'obre a la dreta.
2. Tria «Sistema de coordenades del fitxer»: «Projectades (UTM) + alçada el·lipsoïdal», «Projectades (UTM) +
   alçada EGM2008» o «Geogràfiques WGS 84 + alçada el·lipsoïdal». UTM és la projecció Universal Transversa de
   Mercator, WGS 84 el sistema geodèsic mundial de 1984 i EGM2008 el geoide del model gravitatori de 2008,
   que requereix la [reixa](../configuracion/geoide.md).
3. Prem «Obre fitxer de punts…», sota «Fitxer de punts», i selecciona el fitxer.
4. Activa [«Mou la imatge amb el ratolí»](../pestana-inicio/raton.md) (barra espaiadora).
5. Selecciona un punt, prem «Mesura», situa la marca sobre el detall en planta i en alçada, i prem el
   botó esquerre.
6. Repeteix-ho amb els altres punts. Per a un punt de pas, prem «Afegeix punt de pas» i mesura'l.
7. Revisa els residus.
8. Prem «Aplica» i confirma a «Substitueix les correccions de l'RPC».

## Botons i opcions del panell

| Control | Acció |
|---|---|
| «Mesura» | Mesura el punt seleccionat |
| «Afegeix punt de pas» | Mesura un punt de pas nou |
| «Treu la mesura» | Esborra la mesura; si és un punt de pas, l'elimina |
| «Omet» | Selecciona el punt de suport següent sense mesurar |
| «Residu d'imatge més gran» | Va al punt amb l'error més gran en píxels en una de les imatges |
| «Residu de terreny més gran» | Va al punt de suport amb l'error més gran en metres |
| «Desa l'informe…» | Desa un informe de text (`informe-ajuste-en-bloque-de-rpc.txt` proposat) |
| «Aplica» | Escriu les correccions, torna a mostrar el parell i acaba l'ordre |
| «Selecciona automàticament el punt de suport següent i sol·licita'n la mesura» | Activada per defecte |

La taula mostra el «Nom», el «Tipus» («Suport» o «Pas»), si està «Mesurat», la posició en píxels en cada
imatge («Fila E (px)», «Col. E (px)», «Fila D (px)» i «Col. D (px)»; E és l'esquerra i D la dreta) i les
coordenades «E (m)», «N (m)» i «h (m)» (est, nord i alçada el·lipsoïdal). «Residus» resumeix la mitjana, el màxim i l'RMS (arrel de la mitjana dels quadrats).

## Quins paràmetres s'ajusten

| Punts mesurats | Ajust |
|---|---|
| Només punts de pas, menys de 3 | La imatge esquerra no s'ajusta; la dreta només es desplaça |
| Un punt de suport i almenys un punt de pas | Només el desplaçament (A0, B0) de cada imatge |
| Només punts de pas, 3 o més, o altres casos | Tots els paràmetres |

## Fitxers que escriu

«Aplica» escriu `<nombre de la imagen>.digi3d_rpcba` al costat de cada imatge. StereoSat el llegeix cada vegada que
obre la imatge. Per treure la correcció, esborra els dos fitxers. La sessió de mesures es desa i es
recupera en obrir el mateix parell.

## Missatges freqüents

| Missatge | Què cal fer |
|---|---|
| «L'ajust requereix imatges locals: una imatge del parell és remota.» | Baixa les imatges i obre-les des del teu equip |
| «No s'ha pogut llegir el fitxer de punts …: …» | Corregeix el fitxer, per exemple els noms repetits |
| «… línies del fitxer de punts no són punts de suport (cada punt necessita nom, X, Y i Z) i s'han ignorat.» | Revisa aquestes línies |
| «Sense resultat: el càlcul no ha convergit.» | Revisa les mesures i el sistema de coordenades |
| «No hi ha cap resultat vàlid per aplicar.» | Mesura punts fins que hi hagi un resultat |
| «… punts de suport no es poden convertir al sistema de coordenades del parell (latitud o longitud fora de rang, o sense conversió) i no es fan servir: …» | Comprova el sistema triat |
