# Abrir imágenes
<!-- id: stereosat.open-images -->

StereoSat abre imágenes de tu equipo y de un contenedor de Azure Blob Storage (un almacén de ficheros en
la nube de Microsoft). Cada imagen abierta aparece en el [panel «Capas»](panel-capas.md).

## Formatos

| Formato | Desde tu equipo | Desde una dirección web (URL) |
|---|---|---|
| TIFF teselado (dividido en bloques cuadrados) | Sí | Sí |
| COG (Cloud Optimized GeoTIFF, un TIFF teselado con niveles reducidos) | Sí | Sí |
| TIFF en tiras (dividido en filas) | Sí, tras convertirlo en COG | No |
| JPEG 2000 (`.jp2`, `.j2k`) | Sí, tras convertirlo en COG | No |
| Producto DIMAP (formato de entrega de imágenes como las Pléiades; se abre su fichero `DIM_*.XML`) con imágenes JPEG 2000 | Sí, tras convertirlo en COG | No |

Las muestras deben ser enteros sin signo de 8 o 16 bits (12 bits con compresión JPEG).

## Coeficientes RPC

Para formar un par, las dos imágenes necesitan sus coeficientes polinómicos racionales (RPC), el modelo
que relaciona cada píxel con un punto del terreno. StereoSat los busca en:

- la propia imagen (etiqueta TIFF 50844);
- los ficheros de la misma carpeta `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` y `DIM_*.xml`.

Si StereoSat no encuentra los RPC de una imagen de un par, te pide que elijas el fichero. Si hay un
fichero `<nombre de la imagen>.digi3d_rpcba` junto a la imagen, StereoSat aplica esa corrección a los RPC.
Ese fichero lo escribe el [ajuste en bloque de RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Abrir ficheros de tu equipo

1. Pulsa «Añadir imágenes…» en el panel «Capas».
2. Selecciona uno o varios ficheros.
3. Pulsa «Abrir» en el selector de ficheros.

Si todavía no se ve ninguna imagen en el centro de la ventana:

- Con un fichero, StereoSat muestra esa imagen.
- Con dos ficheros, StereoSat los muestra como un par estereoscópico: el primero es la imagen del ojo
  izquierdo y el segundo, la del ojo derecho.
- Con tres o más, StereoSat muestra la primera imagen y añade las demás a la lista del panel «Capas».

Si ya se ve una imagen o un par, StereoSat no cambia lo que estás viendo: añade las imágenes nuevas a la
lista del panel «Capas». Para verlas, usa los botones de su fila (ver [Panel «Capas»](panel-capas.md)).

El comando «Abrir imagen…» del [cuadro de comandos](cuadro-de-comandos.md) abre el mismo selector de ficheros
que «Añadir imágenes…».
El comando «Abrir par estereoscópico…» pide dos ficheros, uno detrás de otro: primero la imagen izquierda y
después la derecha.

Un fichero TIFF local con una sola banda de coma flotante de 32 bits se carga como
[modelo digital de superficies](modelos-digitales-de-superficies.md), no como imagen.

## Convertir un TIFF en tiras

StereoSat muestra el cuadro «¿Convertir el TIFF en un COG?». El fichero original no se modifica.

1. Pulsa «Convertir» para crear `<nombre>_cog.tif` en la carpeta de la imagen, o «Elegir ubicación…» para
   guardarlo en otra carpeta.
2. Espera a que termine la conversión. StereoSat carga la copia.

## Convertir un JPEG 2000 o un producto DIMAP

Cuando vuelves a abrir una imagen JPEG 2000 o un producto DIMAP, StereoSat reutiliza el COG existente,
salvo que los ficheros originales hayan cambiado.

1. Lee en el cuadro «¿Convertir la imagen JPEG 2000 en un COG?» la ruta del COG, su tamaño estimado y el
   espacio libre necesario.
2. Pulsa «Convertir» o «Elegir ubicación…».
3. Sigue el progreso en [Tareas en segundo plano](tareas-en-segundo-plano.md).

Las conversiones se ejecutan de una en una. Las partes de un producto DIMAP forman una sola imagen. En un
par, StereoSat carga las dos imágenes cuando terminan las dos conversiones. «Convertir» está deshabilitado
si el destino no es válido, y el cuadro indica el motivo (por ejemplo, el disco no tiene espacio).

## Abrir desde una dirección web

El enlace debe ser el de un contenedor público o llevar una firma de acceso compartido (SAS, un permiso
temporal incluido en el enlace) que permita leer y listar. El enlace puede terminar en una carpeta del
contenedor.

1. Pulsa «Añadir desde una URL…» en el panel «Capas».
2. Pega el enlace en «Enlace del contenedor».
3. Pulsa «Mostrar imágenes». Las listas muestran los ficheros `.tif` y `.tiff`.
4. Selecciona la imagen izquierda y la derecha. Para cargar una sola imagen, elige «(ninguna)» en
   «Imagen derecha».
5. Pulsa «Abrir».

El comando «Abrir imagen desde una URL…» muestra el cuadro con una lista de imágenes.
El comando «Abrir un par desde una URL…» muestra el cuadro con listas separadas para las imágenes izquierda
y derecha. StereoSat no guarda la firma SAS en el registro ni en la configuración.

## Mensajes de error

| Mensaje | Qué hacer |
|---|---|
| «La firma de acceso del enlace caducó el … Pide un enlace nuevo.» | Pide un enlace nuevo al propietario del contenedor |
| «La firma de acceso debe permitir leer y listar (sp=rl).» | Pide un enlace con permisos de lectura y listado |
| «El contenedor no tiene imágenes .tif ni .tiff.» | Comprueba la carpeta del enlace |
| «La imagen no está teselada» | Con una imagen remota, conviértela en COG y súbela al contenedor |
| «No se encontraron los coeficientes RPC» | Copia el fichero RPC junto a la imagen o elígelo cuando StereoSat lo pida |
| «Las imágenes no se solapan» | Elige dos imágenes que cubran el mismo terreno |
| «Las dos imágenes son el mismo fichero» | Elige dos imágenes distintas |
| «Compresión no admitida», «Modelo de color no admitido» o «Formato de muestra no admitido» | Convierte la imagen a un formato admitido |

Si la firma SAS caduca con la imagen abierta, StereoSat pide un enlace nuevo del mismo contenedor.
