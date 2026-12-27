# Grup «Visió estereoscòpica»
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

El grup «Visió estereoscòpica», a la dreta de la pestanya «Inici», conté els controls de la marca central,
de les ulleres estereoscòpiques i de la finestra de realitat virtual. La disposició de les imatges a la finestra principal es tria a
[«Estereoscòpia»](../configuracion/estereoscopia.md).

## Marca flotant

«Marca flotant» és la marca situada al centre de la vista de cada ull quan hi ha un parell obert. Assenyala la posició del cursor. El
botó obre un panell.

1. Tria a «Forma»: «Creu» (per defecte), «Aspa», «Punt petit», «Punt mitjà» o «Punt gran»
   (cercles de 3, 5 i 9 píxels de diàmetre).
2. Tria el color a «Color». El color per defecte és el groc.
3. Prem «Restableix» per tornar a la creu groga.

StereoSat desa la forma i el color.

## Estèreo SBS

SBS (side-by-side, costat a costat) és el format de les ulleres i els monitors 3D que reben les dues imatges
l'una al costat de l'altra. Windows ha de detectar les ulleres com un segon monitor.

1. Connecta les ulleres.
2. Prem «Estèreo SBS». StereoSat obre al monitor de les ulleres una finestra a pantalla completa amb la
   imatge esquerra a la meitat esquerra i la dreta a la meitat dreta.
3. Torna a prémer «Estèreo SBS» per tancar la finestra.

El ratolí i el teclat actuen sobre la finestra principal. La fletxa del botó obre dues entrades:

| Entrada | Efecte |
|---|---|
| «Full SBS (sense compressió horitzontal)» | La imatge de cada ull ocupa la meitat de l'amplada de la finestra, sense compressió horitzontal |
| «Half SBS (escala horitzontal del 50 %)» | Cada imatge es comprimeix a la meitat de la seva amplada i les ulleres l'estiren |

Tria la que tinguin configurada les ulleres. Amb Full SBS, el monitor ha de tenir com a mínim el doble d'amplada
que d'alçada; si no, StereoSat mostra un avís. El monitor es tria a
[«Ulleres costat a costat»](../configuracion/gafas-lado-a-lado.md).

| Missatge | Causa |
|---|---|
| «Windows només detecta un monitor. …» | Les ulleres no estan connectades com a segon monitor |
| «El monitor de les ulleres s'ha desconnectat …» | S'ha desconnectat el monitor o la finestra ha passat a un altre monitor |

## Finestra d'RV

Amb unes ulleres de realitat virtual (RV) amb un entorn d'execució d'OpenXR (l'estàndard de Khronos per a
realitat virtual), «Finestra d'RV» mostra el parell en una finestra plana fixa a l'habitació, que es veu en
relleu. Per exemple, pots fer servir unes ulleres Meta Quest connectades a l'ordinador amb Link.

1. Connecta les ulleres de realitat virtual i obre el programari del fabricant. Amb unes ulleres Meta Quest,
   inicia Link a les ulleres.
2. Prem «Finestra d'RV».
3. Fes servir StereoSat amb el ratolí i el teclat a la finestra principal.
4. Torna a prémer «Finestra d'RV» per finalitzar la sessió de realitat virtual.

L'entrada «Recentra la finestra d'RV» de la fletxa del botó, habilitada amb la sessió en marxa, torna a
situar la finestra davant del teu cap. La mida, la distància i l'opció de veure l'habitació
al voltant (passthrough) s'ajusten a [«Realitat virtual»](../configuracion/realidad-virtual.md). La
finestra de realitat virtual i la de les ulleres costat a costat no funcionen alhora: obrir-ne una tanca l'altra.

| Missatge | Què cal fer |
|---|---|
| «No hi ha cap entorn d'execució d'OpenXR disponible. …» | Instal·la el programari de les ulleres i activa'n l'entorn d'execució d'OpenXR |
| «L'entorn d'execució d'OpenXR no troba cap visor de realitat virtual. …» | Connecta les ulleres i comprova que el seu programari les detecta |

## Ordres sense botó

Les executes des del [quadre d'ordres](../cuadro-de-comandos.md) o amb una drecera.

| Ordre | Drecera per defecte | Efecte |
|---|---|---|
| «Nord a la meitat superior» | Cap | Activa o desactiva el gir de 180° (vegeu [«Estereoscòpia»](../configuracion/estereoscopia.md)) |
| «Apuja la imatge dreta» | Maj + Re Pàg | Apuja 1 píxel de pantalla la imatge de l'ull dret |
| «Abaixa la imatge dreta» | Maj + Av Pàg | Abaixa 1 píxel de pantalla la imatge de l'ull dret |

Les dues últimes corregeixen la paral·laxi vertical, el desplaçament vertical entre les dues imatges que impedeix
fusionar-les en relleu. Necessiten un parell obert i es repeteixen si mantens premuda la tecla. La correcció no
es desa.
