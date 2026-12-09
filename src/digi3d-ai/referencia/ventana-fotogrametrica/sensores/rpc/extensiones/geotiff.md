# GeoTIFF
<!-- id: geotiff -->

El sensor Satélite RPC puede obtener los coeficientes RPC (coeficientes polinómicos racionales) de las imágenes de satélite a partir de las RPC incrustadas en un archivo **GeoTIFF**, como las de los productos GRD (*Ground Range Detected*, imagen de radar detectada y proyectada sobre el terreno) de ICEYE.

## Archivo RPC

El archivo RPC es el propio GeoTIFF, con la extensión `.tif` o `.tiff` (en mayúsculas o en minúsculas). Puedes indicar el archivo GeoTIFF de dos formas en las propiedades del sensor:

- **En el campo de la imagen, con el campo de las RPC vacío.** Por ejemplo, en el sensor Satélite RPC (estereoscópico), indica los GeoTIFF en **Imagen izquierda** e **Imagen derecha** y deja vacíos **RPCs cámara izquierda** y **RPCs cámara derecha**. La extensión lee las RPC de cada imagen.
- **En el campo de las RPC.** El cuadro de diálogo para elegir el archivo RPC lista los archivos GeoTIFF con el filtro **GeoTIFF con coeficientes polinómicos racionales (RPC) incrustados (\*.tif;\*.tiff)**. La extensión usa como imagen el GeoTIFF indicado en el campo de las RPC: no hace falta elegir otra imagen.

Si el campo de las RPC contiene una ruta, la extensión lee las RPC únicamente del archivo de ese campo, aunque la imagen sea un GeoTIFF con la etiqueta 50844.

## Contenido que lee la extensión

La extensión lee los coeficientes de la etiqueta TIFF 50844 (`RPCCoefficientTag`) del primer directorio del archivo. Admite TIFF clásico y BigTIFF, con el byte menos significativo primero (*little-endian*, `II`) o el byte más significativo primero (*big-endian*, `MM`). Lee solo la cabecera, las entradas del primer directorio y los 736 bytes de la etiqueta; no lee los píxeles de la imagen.

La etiqueta debe contener 92 valores de tipo DOUBLE, en este orden:

1. `ERR_BIAS` y `ERR_RAND` (2 valores). La extensión no usa `ERR_BIAS` ni `ERR_RAND`.
2. Los desplazamientos y las escalas: `LINE_OFF`, `SAMP_OFF`, `LAT_OFF`, `LONG_OFF`, `HEIGHT_OFF`, `LINE_SCALE`, `SAMP_SCALE`, `LAT_SCALE`, `LONG_SCALE` y `HEIGHT_SCALE` (10 valores).
3. Los coeficientes `LINE_NUM`, `LINE_DEN`, `SAMP_NUM` y `SAMP_DEN` (20 valores cada uno).

Si el archivo no es un TIFF o su primer directorio no contiene la etiqueta 50844, la extensión no carga las RPC del archivo y otra extensión puede intentar cargarlo.

## Uso con productos de ICEYE

Los productos GRD de ICEYE incluyen sus RPC en la etiqueta 50844 de su imagen `.tif`. Con esta extensión no necesitas el archivo JSON del producto. Si prefieres usar el JSON, consulta la extensión [ICEYE](iceye.md).

## Mensajes de error

| Mensaje | Cuándo aparece |
| :--- | :--- |
| No se pudo abrir el archivo: *ruta* | La extensión no puede abrir el archivo. |
| El lector de GeoTIFF requiere un archivo con extensión .tif o .tiff: *ruta* | El archivo seleccionado no tiene la extensión `.tif` ni `.tiff`. |
| El archivo TIFF *ruta* no contiene la etiqueta 50844 de coeficientes polinómicos racionales (RPC) | El primer directorio del TIFF no contiene la etiqueta 50844. |
| La etiqueta TIFF 50844 de coeficientes polinómicos racionales (RPC) del archivo *ruta* debe contener 92 valores de tipo DOUBLE, pero contiene *n* valores de tipo *tipo* | La etiqueta no contiene exactamente 92 valores de tipo DOUBLE. |
| El intervalo de bytes indicado por la etiqueta TIFF 50844 de coeficientes polinómicos racionales (RPC) no está contenido en el archivo *ruta* | El intervalo de bytes de los datos de la etiqueta no está contenido íntegramente en el archivo. |
| No se pudieron leer los datos TIFF requeridos del archivo *ruta* | El directorio del TIFF está dañado o la lectura falla. |
