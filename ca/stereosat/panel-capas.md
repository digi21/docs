# Tauler «Capes»
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

El tauler «Capes» conté les imatges carregades i els [models digitals de
superfícies](modelos-digitales-de-superficies.md) (MDS, graelles d'alçades). Hi tries quina imatge veu
cada ull.

![Tauler «Capes» amb les imatges esquerra i dreta marcades, una tercera imatge sense marcar i un MDS](../images/stereosat-capas.png)

## Botons

| Botó | Acció |
|---|---|
| «Afegeix imatges…» | Obre fitxers del teu equip (vegeu [Obrir imatges](abrir-imagenes.md)) |
| «Afegeix des d'un URL…» (icona de núvol) | Obre imatges d'un contenidor d'Azure Blob Storage |

## Fila d'una imatge

| Element | Acció |
|---|---|
| Casella («Mostra o amaga la imatge») | Mostra o amaga la representació; la imatge continua carregada |
| Nom i mida en píxels | Quan hi atures el punter, mostra el camí o l'adreça web sense la signatura d'accés |
| «E» («Imatge de l'ull esquerre») | Tria la imatge per a l'ull esquerre |
| «D» («Imatge de l'ull dret») | Tria la imatge per a l'ull dret |
| «×» («Treu la imatge») | Treu la imatge de la llista d'imatges carregades; no esborra el fitxer |

## Formar un parell

1. Prem «E» a la imatge de l'ull esquerre.
2. Prem «D» a la imatge de l'ull dret.

StereoSat mostra el parell. Cada marca és com a màxim en una imatge, i cada imatge té com a màxim una
marca. Amb una sola marca, StereoSat mostra només la imatge marcada. Si el parell no es pot formar (una
imatge sense coeficients polinòmics racionals, RPC, o dues imatges que no se superposen), StereoSat mostra
el motiu i desfà l'última assignació d'«E» o «D» a una imatge. Si treus del tauler una imatge del parell, StereoSat mostra només l'altra.

## Menú contextual d'una imatge

Fes clic amb el botó dret a la fila.

| Entrada | Acció |
|---|---|
| «Zoom extensió» | Ajusta la vista a la finestra; està habilitada si la imatge es mostra |
| «Mostra-la sola» | Mostra la imatge sense formar parell |
| «Ordre de les bandes» | Indica què és cada banda; apareix en imatges de 2 o més bandes |
| «Propietats…» | Mostra el camí o l'URL, la mida, els nivells de la piràmide (còpies reduïdes de la imatge), les bandes, els bits per mostra i l'origen dels RPC |

El doble clic a la fila executa «Zoom extensió» si la imatge es mostra i, si no, la mostra sola.

## Ordre de les bandes

Una banda és cadascun dels canals d'una imatge multiespectral, per exemple vermell o infraroig proper.
StereoSat reconeix les bandes per les metadades. Si la imatge no en té, suposa un ordre: en una imatge
de 4 bandes, blau, verd, vermell i infraroig. Si els colors són incorrectes, canvia l'ordre:

1. Fes clic amb el botó dret a la imatge.
2. Selecciona «Ordre de les bandes».
3. Tria una opció.

La primera opció comença per «Automàtic» i indica l'ordre reconegut i el seu origen. Les altres depenen del
nombre de bandes:

| Bandes | Opcions |
|---|---|
| 2 | «Gris, transparència» i «Dues bandes» |
| 4 | «Vermell, Verd, Blau, Infraroig proper 1», «Blau, Verd, Vermell, Infraroig proper 1», «Vermell, Verd, Blau, Transparència» i «Sense identificar» |
| 8 | «WorldView» (seguida de les seves bandes) i «Sense identificar» |
| Un altre nombre, 3 o més | «Sense identificar» |

Els noms de banda que fa servir StereoSat són «Blau costaner», «Blau», «Verd», «Groc», «Vermell», «Vora del vermell»,
«Infraroig proper 1», «Infraroig proper 2», «Pancromàtica» i «Transparència». Una banda sense funció
coneguda s'anomena «Banda» seguida del seu número. StereoSat recorda l'opció per a aquesta imatge. «Automàtic» esborra l'ordre de bandes desat per a la imatge seleccionada. Les bandes que es veuen en
pantalla es trien al botó [«Bandes»](pestana-inicio/imagen.md).

## Fila d'un MDS

Els MDS apareixen sota les imatges, en l'ordre de càrrega. Cada fila mostra el nom, la mida en
cel·les, el costat de la cel·la en metres i el botó «×» («Treu l'MDS»). StereoSat no dibuixa els MDS.
