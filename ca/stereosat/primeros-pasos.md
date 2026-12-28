# Primers passos
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Aquesta pàgina explica el recorregut bàsic: obrir un model d'exemple, veure'l en estèreo, moure-t'hi i
llegir l'alçada del terreny. Un parell estereoscòpic, també anomenat model, són dues imatges del mateix
terreny preses des de posicions diferents.

## Obrir el model d'exemple

El model d'exemple és a Internet, de manera que necessites connexió.

1. Inicia StereoSat.
2. Prem el botó «Afegeix des d'un URL…», amb una icona de núvol, del tauler «Capes». Si el tauler està
   amagat a la vora esquerra, prem abans la seva pestanya «Capes».
3. Comprova que el quadre «Obre des d'un URL» té escrit l'enllaç de l'exemple i que les llistes
   «Imatge esquerra» i «Imatge dreta» mostren les imatges. Si encara no es veu cap imatge, StereoSat selecciona
   `WV3_2015-12-18_A.tif` a l'esquerra i `WV3_2015-12-18_B.tif` a la dreta.
4. Prem «Obre».

El model mostra San Fernando (Argentina) amb imatges WorldView-3, per cortesia de DigitalGlobe, del
conjunt de dades IARPA MVS3DM. Cada imatge té 8 bandes, entre les quals dues d'infraroig proper. StereoSat
baixa només les parts de les imatges que mostra.

![Quadre «Obre des d'un URL» amb l'enllaç del model d'exemple i les dues imatges triades](../images/stereosat-primeros-pasos-url.png)

Per obrir imatges pròpies, consulta [Obrir imatges](abrir-imagenes.md).

## Triar la disposició estereoscòpica

En instal·lar StereoSat, la disposició és «Monoscòpica», que mostra una sola imatge.

1. Prem el botó «Configuració» (l'engranatge de la barra de títol).
2. Selecciona la secció [«Estereoscòpia»](configuracion/estereoscopia.md).
3. Tria a «Disposició» l'opció que correspon al teu equip. Amb unes ulleres anàglif vermell i cian,
   tria «Anàglif». Amb un monitor 3D compatible amb el mode de pantalla 3D del Windows, tria
   [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

StereoSat aplica el canvi al moment. L'anàglif és una imatge que conté les dues vistes en colors
diferents, i les ulleres fan arribar a cada ull la seva.

## Moure la imatge amb el ratolí

1. Prem la barra espaiadora, o el botó «Mou la imatge amb el ratolí» del grup «Ratolí».
2. Mou el ratolí. La marca del centre avança sobre la imatge en el sentit del ratolí.
3. Gira la roda per canviar el zoom. Amb un parell, mantén premuda Maj i gira la roda per pujar o baixar
   l'alçada del cursor. Si prefereixes que la roda sola canviï l'alçada, tria «Ratolí XYZ» a la secció
   [«Ratolins»](configuracion/ratones.md) de la configuració.
4. Prem la barra espaiadora o Esc per desactivar la captura del ratolí.

Mentre mantens premuda Ctrl, el ratolí queda lliure temporalment.

Sense activar aquest mode, també pots arrossegar la imatge amb el botó esquerre o central, girar la roda
per canviar el zoom i fer doble clic per ajustar la imatge a la finestra.

## Projectar Z

Amb un parell, el cursor és un punt del terreny: té una posició horitzontal i una alçada. L'alçada és
correcta quan la marca es veu recolzada sobre el terreny en relleu.

1. Prem el botó «Projecta Z» del grup «Ratolí».
2. Mou la imatge. StereoSat col·loca el cursor automàticament sobre el terreny amb l'alçada d'un model
   digital de superfícies (MDS, una graella d'alçades) o, si cap MDS carregat no proporciona alçada en aquest
   punt, amb l'alçada que calcula per correlació de les dues imatges, és a dir, buscant-hi els mateixos detalls.
3. Llegeix l'alçada al text de la cantonada inferior esquerra de la imatge.

## Canviar el zoom

Fes servir els botons «Amplia», «Redueix», «Zoom extensió» i «Zoom 1x1» del grup «Zoom», descrits a
[Grup «Zoom»](pestana-inicio/zoom.md).

## Tornar a veure el tutorial

StereoSat mostra un tutorial en iniciar-se per primer cop. Cada pas et demana una acció, per exemple prémer un botó,
i avança quan la fas. «Omet aquest pas» passa al següent i «Surt del tutorial» el tanca. Si l'acabes
o en surts, StereoSat no el torna a mostrar automàticament. Per tornar-lo a veure, prem el botó amb el signe d'interrogació, «Mostra el
tutorial», de la barra de títol. També pots executar l'ordre «Mostra el tutorial» des del [quadre d'ordres](cuadro-de-comandos.md).
