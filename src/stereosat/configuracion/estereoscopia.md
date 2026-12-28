# Estereoscopía
<!-- id: stereosat.config.estereoscopia -->

La sección «Estereoscopía» elige cómo dibuja la ventana principal las dos imágenes de un par (un par son dos
imágenes del mismo terreno, una para cada ojo).

## Disposición

Elige una opción en «Disposición».

| Opción | Cómo se dibujan las imágenes |
|---|---|
| «Monoscópica» (por defecto) | Una sola imagen en toda la zona de la imagen |
| «Dividido horizontal» | La del ojo izquierdo en la mitad izquierda y la del derecho en la mitad derecha, comprimidas horizontalmente a la mitad |
| «Estereoscopio» | La del ojo izquierdo en la mitad izquierda y la del derecho en la mitad derecha, sin compresión |
| «Dividido vertical» | La del ojo izquierdo en la franja inferior y la del derecho en la franja superior |
| «Anaglifo» | Las dos en toda la zona de la imagen, cada una en sus canales de color; se ve con gafas anaglifo rojo y cian |
| «Quad-buffer» | Las dos en toda la zona de la imagen, con todos sus colores; la tarjeta gráfica entrega cada una a su ojo en un monitor 3D |

La disposición se aplica en el momento y es la disposición con la que arranca StereoSat. Mientras la ventana
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (gafas lado a lado) está abierta, la ventana
principal muestra una sola imagen.

## Quad-buffer

Con «Quad-buffer», la tarjeta gráfica envía al monitor 3D una imagen para cada ojo, sin comprimirlas ni
cambiar sus colores. Necesitas una tarjeta gráfica, un controlador y un monitor compatibles con el modo de
pantalla 3D de Windows, y las gafas del monitor.

1. Abre la Configuración de Windows y entra en «Sistema» > «Pantalla».
2. Activa «Modo de pantalla 3D». Si la opción no aparece, la tarjeta gráfica, el controlador o el monitor no
   son compatibles con el modo de pantalla 3D de Windows.
3. En StereoSat, elige «Quad-buffer» en «Disposición».

Si desactivas el modo de pantalla 3D, StereoSat muestra una sola imagen y la sección «Estereoscopía» indica el
motivo. Cuando activas de nuevo el modo de pantalla 3D, StereoSat vuelve al estéreo sin reiniciarse.

## Norte en la mitad superior

Al formar un par, StereoSat gira las imágenes para que el desplazamiento entre las dos vistas de un mismo
punto, que produce el relieve, sea horizontal en pantalla. Ese giro puede dejar el norte del terreno en la mitad inferior.

Si activas «Norte en la mitad superior» y el norte queda abajo, StereoSat gira las dos imágenes 180° y cambia cuál ve cada ojo, de modo que el
relieve sigue siendo correcto. La opción está desactivada por defecto. El comando «Norte en la mitad
superior» (`north_in_upper_half`) la activa y la desactiva desde el [cuadro de
comandos](../cuadro-de-comandos.md).
