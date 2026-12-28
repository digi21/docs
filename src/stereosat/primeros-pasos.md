# Primeros pasos
<!-- id: stereosat.getting-started -->

Esta página explica el recorrido básico: abrir un modelo de ejemplo, verlo en estéreo, moverte por él y
leer la altura del terreno. Un par estereoscópico, también llamado modelo, son dos imágenes del mismo
terreno tomadas desde posiciones distintas.

## Abrir el modelo de ejemplo

El modelo de ejemplo está en Internet, así que necesitas conexión.

1. Inicia StereoSat.
2. Pulsa el botón «Añadir desde una URL…», con un icono de nube, del panel «Capas». Si el panel está
   oculto en el borde izquierdo, pulsa antes su pestaña «Capas».
3. Comprueba que el cuadro «Abrir desde una URL» tiene escrito el enlace del ejemplo y que las listas
   «Imagen izquierda» e «Imagen derecha» muestran las imágenes. Si aún no se ve ninguna imagen, StereoSat selecciona
   `WV3_2015-12-18_A.tif` a la izquierda y `WV3_2015-12-18_B.tif` a la derecha.
4. Pulsa «Abrir».

El modelo muestra San Fernando (Argentina) con imágenes WorldView-3, por cortesía de DigitalGlobe, del
conjunto de datos IARPA MVS3DM. Cada imagen tiene 8 bandas, entre ellas dos de infrarrojo cercano. StereoSat
descarga solo las partes de las imágenes que muestra.

![Cuadro «Abrir desde una URL» con el enlace del modelo de ejemplo y las dos imágenes elegidas](../images/stereosat-primeros-pasos-url.png)

Para abrir imágenes propias, consulta [Abrir imágenes](abrir-imagenes.md).

## Elegir la disposición estereoscópica

Al instalar StereoSat, la disposición es «Monoscópica», que muestra una sola imagen.

1. Pulsa el botón «Configuración» (el engranaje de la barra de título).
2. Selecciona la sección [«Estereoscopía»](configuracion/estereoscopia.md).
3. Elige en «Disposición» la opción que corresponde a tu equipo. Con unas gafas anaglifo rojo y cian,
   elige «Anaglifo». Con un monitor 3D compatible con el modo de pantalla 3D de Windows, elige
   [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

StereoSat aplica el cambio en el momento. El anaglifo es una imagen que contiene las dos vistas en colores
distintos, y las gafas entregan a cada ojo la suya.

## Mover la imagen con el ratón

1. Pulsa la barra espaciadora, o el botón «Mover la imagen con el ratón» del grupo «Ratón».
2. Mueve el ratón. La marca del centro avanza sobre la imagen en el sentido del ratón.
3. Gira la rueda para cambiar el zoom. Con un par, mantén pulsada Mayús y gira la rueda para subir o bajar
   la altura del cursor. Si prefieres que la rueda sola cambie la altura, elige «Ratón XYZ» en la sección
   [«Ratones»](configuracion/ratones.md) de la configuración.
4. Pulsa la barra espaciadora o Esc para desactivar la captura del ratón.

Mientras mantienes pulsada Ctrl, el ratón queda libre temporalmente.

Sin activar ese modo, también puedes arrastrar la imagen con el botón izquierdo o central, girar la rueda
para cambiar el zoom y hacer doble clic para ajustar la imagen a la ventana.

## Proyectar Z

Con un par, el cursor es un punto del terreno: tiene una posición horizontal y una altura. La altura es
correcta cuando la marca se ve apoyada sobre el terreno en relieve.

1. Pulsa el botón «Proyectar Z» del grupo «Ratón».
2. Mueve la imagen. StereoSat coloca el cursor automáticamente sobre el terreno con la altura de un modelo
   digital de superficies (MDS, una rejilla de alturas) o, si ningún MDS cargado da altura en ese punto, con la
   altura que calcula por correlación de las dos imágenes, es decir, buscando en ambas los mismos detalles.
3. Lee la altura en el texto de la esquina inferior izquierda de la imagen.

## Cambiar el zoom

Usa los botones «Ampliar», «Reducir», «Zoom extendido» y «Zoom 1x1» del grupo «Zoom», descritos en
[Zoom](pestana-inicio/zoom.md).

## Volver a ver el tutorial

StereoSat muestra un tutorial en el primer arranque. Cada paso te pide una acción, por ejemplo pulsar un botón,
y avanza cuando la haces. «Omitir este paso» pasa al siguiente y «Salir del tutorial» lo cierra. Si lo terminas
o sales de él, StereoSat no lo vuelve a mostrar automáticamente. Para verlo otra vez, pulsa el botón con el signo de interrogación, «Ver el
tutorial», de la barra de título. También puedes ejecutar el comando «Ver el tutorial» desde el [cuadro de comandos](cuadro-de-comandos.md).
