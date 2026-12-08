# CAPTURAR\_ESTEREO\_SBS
<!-- id: capturar-estereo-sbs -->

Guarda lo que muestra la ventana fotogramétrica en un archivo JPEG lado a lado completo (Full SBS): la vista para el ojo izquierdo en la mitad izquierda del JPEG y la vista para el ojo derecho en la mitad derecha.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | Ruta del archivo JPEG de salida. Si no se indica, la orden abre un cuadro de diálogo para elegir el archivo | Sí |

## Observaciones

La orden captura lo que muestra la ventana fotogramétrica en el momento de ejecutarla. Requiere que la opción [Estereoscopía](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) tenga uno de estos valores:

* **Estereoscopio o 3D lado a lado completo (Full SBS)**: el JPEG tiene el tamaño del área cliente de la ventana fotogramétrica.
* **3D lado a lado a medio ancho (Half SBS)**: Digi3D.AI repite dos veces cada columna de píxeles, así que el JPEG tiene el doble de ancho que el área cliente y la misma altura que el área cliente.

Con cualquier otra disposición de la opción Estereoscopía, la orden muestra un globo que indica que se debe seleccionar **Estereoscopio o 3D lado a lado completo (Full SBS)** o **3D lado a lado a medio ancho (Half SBS)**, y no guarda ningún archivo. Si la ventana fotogramétrica muestra una sola imagen (visualización monoscópica), la orden muestra un globo que indica que no hay imagen estereoscópica que capturar, y no guarda ningún archivo.

El archivo se guarda con calidad JPEG 95. Contiene los metadatos EXIF (Exchangeable Image File Format) `DateTime`, con la fecha y la hora locales de la captura, y `Orientation`, con el valor 1. Cuando termina, la orden muestra un globo y imprime un mensaje con la ruta del archivo y su tamaño en píxeles. Si no puede guardar el archivo, muestra un globo con la ruta y el motivo.

### Nombre del archivo

Si no indicas el parámetro 1, la orden abre un cuadro de diálogo para guardar el archivo. El cuadro propone el nombre `Digi3D_AAAAMMDD_HHMMSS_SBS.jpg`, donde AAAAMMDD y HHMMSS son la fecha y la hora locales de la captura. El cuadro se abre en la última carpeta en la que guardaste una captura con esta orden o, si todavía no has guardado ninguna captura con esta orden, en la carpeta Imágenes de tu usuario. Si pulsas **Cancelar**, la orden no guarda ningún archivo.

### Gafas XREAL y XREAL Beam Pro

El JPEG se puede copiar a un XREAL Beam Pro para ver en 3D, con unas gafas XREAL y sin ordenador, la imagen capturada. La galería del Beam Pro muestra en 3D los archivos JPEG cuyo nombre contiene `SBS` sin que tengas que pulsar el botón **3D** de la galería. Si cambias el nombre propuesto, conserva `SBS` en él; si no, pulsa el botón **3D** de la galería para ver la imagen en 3D. Para elegir la disposición de unas gafas 3D, consulta la página [Pantalla completa](/digi3d-ai/referencia/ventana-fotogrametrica/pantalla-completa.md).

### Contenido de la imagen

La imagen contiene lo que Digi3D.AI dibuja en la ventana fotogramétrica antes de mostrar ese contenido en pantalla: las imágenes, el índice y las entidades. No contiene el cursor de Windows. Tampoco contiene los puntos del modelo digital del terreno (MDT) que la proyección en segundo plano calcula después de dibujar la imagen capturada; sí contiene los puntos del MDT que ya estaban proyectados.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ventana fotogramétrica/Capturar imagen estereoscópica lado a lado... |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | No tiene órdenes relacionadas |
| Nombre interno | {98A4F191-66AD-4847-B108-7B1AD6553A9C} |
