# MDS y nube densa
<!-- id: stereosat.dense-matching.compute-dsm -->

La extensión «Calcular MDS» calcula las alturas de la zona que cubren las dos imágenes del par. Busca en las
dos los mismos detalles (correlación densa) y guarda el resultado como modelo digital de superficies (MDS,
una rejilla con la altura del terreno y de lo que hay sobre él), como nube de puntos LAS (formato de
intercambio de nubes de puntos) o los dos. Necesita un par con coeficientes polinómicos racionales (RPC) y
una [licencia](README.md). Las alturas son elipsoidales, como las de los RPC.

## Calcular

![Cuadro «Calcular MDS» con el lado de celda, los ficheros de salida y la estimación del número de puntos](../../images/stereosat-mds.png)

1. Abre un par.
2. Pulsa «Calcular MDS» en la pestaña «MDS», grupo «Correlación densa».
3. Ajusta las opciones y pulsa «Calcular».
4. Elige dónde guardar cada fichero.
5. Sigue el progreso en [Tareas en segundo plano](../tareas-en-segundo-plano.md).

| Opción | Efecto | Por defecto |
|---|---|---|
| «Lado de celda (m)» | El lado de cada celda del MDS. Un lado menor da más detalle y tarda más | El tamaño en el terreno de un píxel de la imagen izquierda |
| «Guardar el MDS como GeoTIFF» | Escribe un GeoTIFF (TIFF con georreferencia) | Activada |
| «Cargar el MDS al finalizar el cálculo» | Añade el MDS al panel «Capas» | Activada; solo con el GeoTIFF |
| «Guardar una nube de puntos LAS con el color de la imagen izquierda» | Escribe la nube de puntos | Desactivada |

Si activas la salida de nube de puntos LAS, el cuadro indica el número máximo de puntos y el tamaño estimado
del fichero LAS.

## Ficheros que escribe

| Fichero | Nombre propuesto | Contenido |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Alturas en metros almacenadas en coma flotante de 32 bits, en el sistema de coordenadas del par; -32767 indica una celda sin altura |
| LAS 1.2 | El nombre del GeoTIFF con `.las`, o `<imagen izquierda>_nube.las` | Un punto en el centro de cada celda con altura, con el color de la imagen izquierda |

La cancelación borra los ficheros temporales y conserva los ficheros de destino que existieran.

## Zonas sin altura

Una celda queda sin altura si las dos imágenes no permiten encontrar el mismo detalle: superficies uniformes,
agua, sombras o zonas ocultas. Los píxeles con todas las bandas al valor máximo, como el borde blanco de una
imagen, se consideran sin dato.

## Mensajes frecuentes

| Mensaje | Qué hacer |
|---|---|
| «El lado de celda debe ser un número mayor que 0 m.» | Escribe un número |
| «Elige al menos una salida: el GeoTIFF o la nube de puntos LAS.» | Activa una casilla de guardado |
| «El GeoTIFF y el archivo LAS no pueden ser el mismo fichero. Elige una ruta distinta para cada fichero.» | Elige dos rutas |
| «Con un lado de celda de … m, el MDS tendría más de … celdas por lado. Elige un lado de celda mayor.» | Aumenta el lado de celda |
| «Con este lado de celda, la rejilla tiene … celdas, más de los … puntos que admite un archivo LAS 1.2. Elige un lado de celda mayor.» | Aumenta «Lado de celda (m)» o desmarca «Guardar una nube de puntos LAS con el color de la imagen izquierda» |
| «No se puede abrir el GeoTIFF en exclusiva para escritura. Si el MDS está cargado en el panel «Capas», quítalo del panel y vuelve a calcularlo. Detalle: …» | Quita el MDS del panel |
| «No se pudo leer la imagen …: …» | Comprueba que la imagen sigue accesible |
| «Los intervalos de alturas de los RPC de las dos imágenes (HEIGHT_OFF ± HEIGHT_SCALE) no se solapan o no son válidos.» | Comprueba que cada RPC es el de su imagen |
