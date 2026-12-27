# Grupo «Visión estereoscópica»
<!-- id: stereosat.group.stereo-viewing -->

El grupo «Visión estereoscópica», a la derecha de la pestaña «Inicio», contiene los controles de la marca
central, de las gafas estereoscópicas y de la ventana de realidad virtual. La disposición de las imágenes en la ventana principal se elige en
[«Estereoscopía»](../configuracion/estereoscopia.md).

## Índice

«Índice» es la marca situada en el centro de la vista de cada ojo cuando hay un par abierto. Señala la posición del cursor. El
botón abre un panel.

1. Elige en «Forma»: «Cruz» (por defecto), «Aspa», «Punto pequeño», «Punto mediano» o «Punto grande»
   (círculos de 3, 5 y 9 píxeles de diámetro).
2. Elige el color en «Color». El color por defecto es amarillo.
3. Pulsa «Restablecer» para volver a la cruz amarilla.

StereoSat guarda la forma y el color.

## Estéreo SBS

SBS (side-by-side, lado a lado) es el formato de las gafas y los monitores 3D que reciben las dos imágenes
una junto a otra. Windows debe detectar las gafas como un segundo monitor.

1. Conecta las gafas.
2. Pulsa «Estéreo SBS». StereoSat abre en el monitor de las gafas una ventana a pantalla completa con la
   imagen izquierda en la mitad izquierda y la derecha en la mitad derecha.
3. Pulsa «Estéreo SBS» de nuevo para cerrar la ventana.

El ratón y el teclado actúan sobre la ventana principal. La flecha del botón abre dos entradas:

| Entrada | Efecto |
|---|---|
| «Full SBS (sin compresión horizontal)» | La imagen de cada ojo ocupa la mitad del ancho de la ventana, sin compresión horizontal |
| «Half SBS (escala horizontal del 50 %)» | Cada imagen se comprime a la mitad de su ancho y las gafas la estiran |

Elige la que tengan configurada las gafas. Con Full SBS, el monitor debe medir al menos el doble de ancho
que de alto; si no, StereoSat muestra un aviso. El monitor se elige en
[«Gafas lado a lado»](../configuracion/gafas-lado-a-lado.md).

| Mensaje | Causa |
|---|---|
| «Windows solo detecta un monitor. …» | Las gafas no están conectadas como segundo monitor |
| «El monitor de las gafas se ha desconectado …» | Se ha desconectado el monitor o la ventana ha cambiado de monitor |

## Ventana de RV

Con unas gafas de realidad virtual (RV) con un entorno de ejecución de OpenXR (el estándar de Khronos para
realidad virtual), «Ventana de RV» muestra el par en una ventana plana fija en la habitación, que se ve en
relieve. Por ejemplo, puedes usar unas Meta Quest conectadas al ordenador con Link.

1. Conecta las gafas de realidad virtual y abre el software de su fabricante. Con unas Meta Quest, inicia Link
   en las gafas.
2. Pulsa «Ventana de RV».
3. Maneja StereoSat con el ratón y el teclado en la ventana principal.
4. Pulsa «Ventana de RV» de nuevo para finalizar la sesión de realidad virtual.

La entrada «Recentrar la ventana de RV» de la flecha del botón, habilitada con la sesión en marcha, vuelve a
colocar la ventana delante de tu cabeza. El tamaño, la distancia y la opción de ver la habitación
alrededor (passthrough) se ajustan en [«Realidad virtual»](../configuracion/realidad-virtual.md). La
ventana de realidad virtual y la de las gafas lado a lado no funcionan a la vez: abrir una cierra la otra.

| Mensaje | Qué hacer |
|---|---|
| «No hay ningún entorno de ejecución de OpenXR disponible. …» | Instala el software de las gafas y activa su entorno de ejecución de OpenXR |
| «El entorno de ejecución de OpenXR no encuentra ningún visor. …» | Conecta las gafas y comprueba que su software las detecta |

## Comandos sin botón

Los ejecutas desde el [cuadro de comandos](../cuadro-de-comandos.md) o con un atajo.

| Comando | Atajo por defecto | Efecto |
|---|---|---|
| «Norte en la mitad superior» | Ninguno | Activa o desactiva el giro de 180° (ver [«Estereoscopía»](../configuracion/estereoscopia.md)) |
| «Subir la imagen derecha» | Mayús + Re Pág | Sube 1 píxel de pantalla la imagen del ojo derecho |
| «Bajar la imagen derecha» | Mayús + Av Pág | Baja 1 píxel de pantalla la imagen del ojo derecho |

Los dos últimos corrigen la paralaje vertical, el desplazamiento vertical entre las dos imágenes que impide
fundirlas en relieve. Necesitan un par abierto y se repiten al mantener pulsada la tecla. La corrección no
se guarda.
