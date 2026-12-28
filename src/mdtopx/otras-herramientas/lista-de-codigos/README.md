# Lista de códigos
<!-- id: lista-de-codigos -->

En este cuadro de diálogo aparecen los códigos que el programa utilizará para pintar las entidades en pantalla. Si algún código en los documentos no estuviera en esta lista, el color de la entidad sería gris y con grosor por defecto.

Los códigos listados pueden ser referentes a textos o a líneas, pudiéndose especificar el grosor, color y estilo de la línea.

La columna **Relleno** indica si se rellenan las entidades cerradas de cada código: vacía, no se rellenan; **Perímetro**, con el color de la línea; con tres números, con ese color (rojo, verde y azul). Se cambia al editar el código, en el grupo [Relleno](codigo-nuevo.md).

Este listado se puede almacenar o cargar desde un archivo de texto. El archivo guarda también el relleno de cada código; los códigos de un archivo de una versión anterior, que no lo tiene, se cargan sin relleno.

Se pueden añadir códigos nuevos y editar o eliminar alguno de los existentes. Al pulsar el botón **Nuevo** o **Editar** aparece un [cuadro de diálogo](codigo-nuevo.md), donde se podrán dar las características de visualización del código.

También se pueden cargar los códigos almacenados en la tabla DIGI.TAB perteneciente al programa DIGI. Para ello se deberá pulsar el botón [Carga Digi.Tab](cargar-digi.tab.md).

Los cambios efectuados sólo serán válidos si pulsa el botón **Aceptar** para salir.

Al aceptar, solo se vuelven a dibujar los documentos que tienen alguno de los códigos cambiados. Los límites de los dibujos y de los MDT usan el código `LIMITE`. Cambiar solo la descripción de un código no redibuja nada. Las imágenes sin dibujos de referencia no se redibujan. En las nubes de puntos y en los MDT y las imágenes de trabajo, las referencias solo se vuelven a dibujar si alguna lleva uno de esos códigos; los puntos de una nube se pintan con la lista de clases, no con esta.
