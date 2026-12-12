# ICEYE
<!-- id: iceye -->

El sensor Satélite RPC puede obtener los coeficientes RPC (coeficientes polinómicos racionales) de las imágenes de radar de apertura sintética (SAR, *Synthetic Aperture Radar*) de **ICEYE** a partir del archivo JSON de metadatos de cada producto, y abre la imagen `.tif` que indica ese archivo.

## Archivo RPC

El archivo RPC es el archivo JSON de metadatos del producto, cuyo nombre tiene la forma `ICEYE_*.json`. El cuadro de diálogo para elegir el archivo RPC lista estos archivos con el filtro **Orientaciones RPC de ICEYE (ICEYE\_\*.json)**. La extensión comprueba que el archivo seleccionado tiene la extensión `.json`; no comprueba que su nombre empiece por `ICEYE_`.

No hace falta elegir la imagen: la extensión lee del archivo JSON la ruta de la imagen que debe abrir.

El JSON de cada producto contiene las RPC de la imagen de ese producto y la ruta de esa imagen. Por ejemplo, el JSON de un producto de vista rápida (QLK, *quicklook*) no sirve para abrir la imagen de un producto GRD (*Ground Range Detected*, imagen detectada y proyectada sobre el terreno), y viceversa: selecciona siempre el JSON del producto cuya imagen quieres abrir. Si tienes la imagen GRD y no su JSON, usa la extensión [GeoTIFF](geotiff.md).

## Contenido que lee la extensión

* **Coeficientes RPC**: el objeto `properties."iceye:rpc"` debe contener estos campos numéricos: `line_off`, `samp_off`, `lat_off`, `long_off`, `height_off`, `line_scale`, `samp_scale`, `lat_scale`, `long_scale` y `height_scale`. También debe contener estas cuatro listas de 20 números: `line_num_coeff`, `line_den_coeff`, `samp_num_coeff` y `samp_den_coeff`. Si `properties."iceye:rpc"` no existe o no es un objeto, la extensión no carga las RPC del archivo y otra extensión puede intentar cargarlo.
* **Imagen**: la extensión recorre los elementos del objeto `assets` en orden alfabético de su clave y elige el primero que cumple estas tres condiciones: su campo `roles` contiene la cadena `data`; su campo `type`, si existe y es una cadena, empieza por `image/tiff`; y su campo `href` es una ruta de archivo local, es decir, no contiene `://`.

La extensión sustituye las barras `/` de `href` por barras invertidas `\`. Si la ruta es relativa, la extensión la resuelve respecto a la carpeta del archivo JSON; si es absoluta o una ruta de red que empieza por `\\`, la usa sin cambios.

## Mensajes de error

| Mensaje | Cuándo aparece |
| :--- | :--- |
| No se pudo abrir el archivo: *ruta* | La extensión no puede abrir el archivo. |
| El archivo JSON no es válido: *ruta*. Error: *detalle* | El contenido del archivo no es JSON válido. |
| El lector de orientaciones de ICEYE requiere un archivo con extensión .json: *ruta* | El archivo seleccionado no tiene la extensión `.json`. |
| El archivo *ruta* debe contener un objeto properties.iceye:rpc y un recurso con rol data y una ruta local; si el recurso tiene type, debe empezar por image/tiff | Falta el objeto `properties."iceye:rpc"` o ningún elemento de `assets` cumple las condiciones de la imagen. |
| No se localizó el campo: *campo* en el archivo: *ruta* | Falta un campo obligatorio de `properties."iceye:rpc"`. |
| El campo *campo* del archivo *ruta* debe ser numérico | Un desplazamiento o una escala no es un número. |
| El campo *campo* del archivo *ruta* debe contener una lista | Un campo de coeficientes no es una lista. |
| Se esperaban: 20 valores y se localizaron: *n* en el campo: *campo* del archivo: *ruta* | Una lista de coeficientes no tiene 20 elementos. |
| Cada coeficiente del campo *campo* del archivo *ruta* debe ser numérico | Un elemento de una lista de coeficientes no es un número. |
