# Grupo «Ratón»
<!-- id: stereosat.group.mouse -->

El grupo «Ratón» de la pestaña «Inicio» controla cómo mueves la imagen y la altura del cursor. El cursor es
el punto del terreno que señala la marca fija del centro de la zona de la imagen.

## Mover la imagen con el ratón

Este modo captura el ratón: el puntero desaparece y el movimiento del ratón desplaza la imagen. Tiene el
atajo de teclado barra espaciadora.

1. Pulsa «Mover la imagen con el ratón» o la barra espaciadora.
2. Mueve el ratón. La marca avanza sobre la imagen en el sentido del ratón.
3. Pulsa la barra espaciadora o Esc para desactivar la captura del ratón.

| Acción con el ratón capturado | Resultado |
|---|---|
| Girar la rueda | Cambia el zoom; con un par y un ratón XYZ, la altura del cursor |
| Mayús + rueda, con un par | Cambia la altura del cursor; con un ratón XYZ, el zoom |
| Mantener pulsada Ctrl | Libera el ratón temporalmente |
| Botón izquierdo, mientras una extensión pide un punto | Mide el punto en la posición del cursor |

Mientras el modo está activado, StereoSat muestra sobre la imagen el mensaje «Captura del ratón activada.
Pulsa … o Esc para desactivar la captura del ratón. Mantén pulsada Ctrl para liberar el ratón
temporalmente.», con el atajo en el lugar de los puntos suspensivos. Puedes ocultar el mensaje en la
sección [«Ratones»](../configuracion/ratones.md). En esa sección también eliges que la rueda cambie la
altura («Ratón XYZ») o asignas esa función a un segundo ratón o trackball.

Sin capturar el ratón, puedes arrastrar la imagen con el botón izquierdo o central, cambiar el zoom con la
rueda, cambiar la altura con Mayús + rueda (con un par) y ajustar la vista con un doble clic. Con un ratón
XYZ y un par, la rueda cambia la altura y Mayús + rueda, el zoom.

## Ajustes de velocidad

El botón «Ajustes de velocidad» abre dos deslizadores, cada uno con un factor de 0,1 a 10, ambos incluidos.
El factor 1 no cambia la velocidad.

| Control | Multiplica |
|---|---|
| «Velocidad en XY» | El desplazamiento de la imagen con el ratón capturado |
| «Velocidad en Z» | El cambio de la altura del cursor con la rueda, los ratones de Z y Mayús + rueda |

1. Mueve el deslizador hasta el factor que quieras. El panel muestra el valor, por ejemplo ×1,00.
2. Pulsa «Restablecer» para restablecer ambos factores a 1.

StereoSat guarda los dos factores. No cambian el arrastre con el puntero, el zoom ni los comandos.

## Proyectar Z

«Proyectar Z» es un botón de alternancia. Está habilitado con un par abierto y desactivado cada vez que
arranca StereoSat. No tiene atajo por defecto.

1. Pulsa «Proyectar Z».
2. Mueve la imagen. La altura del cursor se actualiza en cada posición.

StereoSat toma la altura del primer modelo digital de superficies (MDS, una rejilla de alturas) cargado que
la tiene en esa posición. Si ninguno la tiene, calcula la altura por correlación, es decir, buscando los
mismos detalles en las dos imágenes. StereoSat añade «(MDS)» o «(correlación)» a la altura mostrada sobre la imagen.

- Donde un MDS o la correlación dan la altura, la rueda y los ratones de Z no la cambian.
- Donde no se puede calcular, el cursor conserva la altura anterior.
- La altura por correlación puede ser aproximada hasta que termina el cálculo del punto.
- Un MDS con alturas EGM2008 (referidas al geoide del modelo gravitatorio de 2008) necesita la malla del
  geoide (ver [«Geoide»](../configuracion/geoide.md)).
