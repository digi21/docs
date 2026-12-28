# Panel «Capas»
<!-- id: stereosat.panel.layers -->

El panel «Capas» contiene las imágenes cargadas y los [modelos digitales de
superficies](modelos-digitales-de-superficies.md) (MDS, rejillas de alturas). En él eliges qué imagen ve
cada ojo.

![Panel «Capas» con las imágenes izquierda y derecha marcadas, una tercera imagen sin marcar y un MDS](../images/stereosat-capas.png)

## Botones

| Botón | Acción |
|---|---|
| «Añadir imágenes…» | Abre ficheros de tu equipo (ver [Abrir imágenes](abrir-imagenes.md)) |
| «Añadir desde una URL…» (icono de nube) | Abre imágenes de un contenedor de Azure Blob Storage |

## Fila de una imagen

| Elemento | Acción |
|---|---|
| Casilla («Mostrar u ocultar la imagen») | Muestra u oculta el dibujo; la imagen sigue cargada |
| Nombre y tamaño en píxeles | Al detener el puntero, muestra la ruta o la dirección web sin la firma de acceso |
| «I» («Imagen del ojo izquierdo») | Elige la imagen para el ojo izquierdo |
| «D» («Imagen del ojo derecho») | Elige la imagen para el ojo derecho |
| «×» («Quitar la imagen») | Quita la imagen de la lista de imágenes cargadas; no borra el fichero |

## Formar un par

1. Pulsa «I» en la imagen del ojo izquierdo.
2. Pulsa «D» en la imagen del ojo derecho.

StereoSat muestra el par. Cada marca está como máximo en una imagen, y cada imagen tiene como máximo una
marca. Con una sola marca, StereoSat muestra solo la imagen marcada. Si el par no se puede formar (una
imagen sin coeficientes polinómicos racionales, RPC, o dos imágenes que no se solapan), StereoSat muestra
el motivo y deshace la última asignación de «I» o «D» a una imagen. Si quitas del panel una imagen del par, StereoSat muestra solo la otra.

## Menú contextual de una imagen

Haz clic con el botón derecho en la fila.

| Entrada | Acción |
|---|---|
| «Zoom extendido» | Ajusta la vista a la ventana; está habilitada si la imagen se muestra |
| «Mostrar sola» | Muestra la imagen sin formar par |
| «Orden de las bandas» | Indica qué es cada banda; aparece en imágenes de 2 o más bandas |
| «Propiedades…» | Muestra la ruta o la URL, el tamaño, los niveles de la pirámide (copias reducidas de la imagen), las bandas, los bits por muestra y el origen de los RPC |

El doble clic en la fila ejecuta «Zoom extendido» si la imagen se muestra y, si no, la muestra sola.

## Orden de las bandas

Una banda es cada uno de los canales de una imagen multiespectral, por ejemplo rojo o infrarrojo cercano.
StereoSat reconoce las bandas por los metadatos. Si la imagen no los tiene, supone un orden: en una imagen
de 4 bandas, azul, verde, rojo e infrarrojo. Si los colores son incorrectos, cambia el orden:

1. Haz clic con el botón derecho en la imagen.
2. Selecciona «Orden de las bandas».
3. Elige una opción.

La primera opción empieza por «Automático» e indica el orden reconocido y su origen. Las demás dependen del
número de bandas:

| Bandas | Opciones |
|---|---|
| 2 | «Gris, transparencia» y «Dos bandas» |
| 4 | «Rojo, Verde, Azul, Infrarrojo cercano 1», «Azul, Verde, Rojo, Infrarrojo cercano 1», «Rojo, Verde, Azul, Transparencia» y «Sin identificar» |
| 8 | «WorldView» (seguida de sus bandas) y «Sin identificar» |
| Otro número, 3 o más | «Sin identificar» |

Los nombres de banda que usa StereoSat son «Azul costero», «Azul», «Verde», «Amarillo», «Rojo», «Borde rojo»,
«Infrarrojo cercano 1», «Infrarrojo cercano 2», «Pancromática» y «Transparencia». Una banda sin función
conocida se llama «Banda» seguida de su número. StereoSat recuerda la opción para esa imagen. «Automático» borra el orden de bandas guardado para la imagen seleccionada. Las bandas que se ven en
pantalla se eligen en el botón [«Bandas»](pestana-inicio/imagen.md).

## Fila de un MDS

Los MDS aparecen debajo de las imágenes, en el orden de carga. Cada fila muestra el nombre, el tamaño en
celdas, el lado de la celda en metros y el botón «×» («Quitar el MDS»). StereoSat no dibuja los MDS.
