# GRABAR\_VIDEO\_ESTEREO
<!-- id: grabar-video-estereo -->

Graba en un archivo de vídeo MP4 lo que muestra la ventana fotogramétrica mientras te desplazas por el modelo. El vídeo usa el formato de compresión H.264 y una frecuencia de fotogramas constante. Cada fotograma contiene los dos ojos en uno de estos dos tipos de estereoscopía:

* **Lado a lado completo** (SBS, del inglés *side-by-side*): la imagen del ojo izquierdo ocupa la mitad izquierda del fotograma y la imagen del ojo derecho ocupa la mitad derecha.
* **Anaglifo rojo-cian**: una sola imagen que combina los dos ojos con el método de Dubois. Digi3D.AI codifica el ojo izquierdo en el canal rojo y el ojo derecho en los canales verde y azul (cian). La imagen se ve en 3D con gafas con el filtro rojo en el ojo izquierdo y el filtro cian en el ojo derecho.

La orden inicia la grabación y termina. La ventana fotogramétrica sigue grabando mientras te desplazas por el modelo, hasta que detengas la grabación. La orden no exige una disposición concreta en la opción [Estereoscopía](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/estereoscopia.md) ni unas gafas 3D conectadas.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | `output_file`: ruta del archivo MP4 de salida. Si la ruta no tiene extensión, la orden añade `.mp4`. Si indicas una ruta, la orden inicia la grabación sin mostrar ningún cuadro de diálogo.<br>`stop`: termina la grabación y guarda el vídeo.<br>`cancel`: termina la grabación y descarta el vídeo. Una ruta relativa llamada exactamente `stop` o `cancel`, sin carpeta ni extensión y sin distinguir mayúsculas de minúsculas, se interpreta como la palabra clave y no como una ruta. Para guardar un vídeo con uno de esos nombres, escribe la ruta completa o añade la extensión (`stop.mp4`) | Sí |
| 2 | `stereo_format`: tipo de estereoscopía. `sbs` graba lado a lado completo y `anaglyph` graba un anaglifo rojo-cian. No distingue mayúsculas de minúsculas | Sí |
| 3 | `width`: ancho del vídeo en píxeles. Con `sbs`, el ancho incluye los dos ojos, así que cada ojo ocupa la mitad. Debe ser un número entero par de al menos 64 y no superar 4096 | Sí |
| 4 | `height`: alto del vídeo en píxeles. Debe ser un número entero par de al menos 64 y no superar 2304 | Sí |
| 5 | `fps`: fotogramas por segundo. Debe ser 24, 25, 30, 50 o 60 | Sí |

Con `stop` o `cancel` como parámetro 1, la orden ignora los demás parámetros. Si omites un parámetro opcional de los números 2 a 5, la orden usa el valor que guardó la propia orden en el registro de Windows de tu usuario y, si no hay ninguno, el valor predeterminado. Si omites `width` o `height`, la orden usa el tamaño guardado para el tipo de estereoscopía que indica `stereo_format`. La orden no guarda en el registro los valores que indicas como parámetros.

Los parámetros se separan con espacios, tabuladores o el signo `=`. Escribe entre comillas dobles una ruta que contenga espacios.



| Ejecución de la orden | Resultado |
| :--- | :--- |
| Sin parámetros y sin grabación en curso en la ventana | Muestra el cuadro de configuración; si lo aceptas, muestra el cuadro de guardar archivo, y si eliges el archivo, inicia la grabación |
| Sin parámetros y con una grabación en curso en la ventana | Termina la grabación y guarda el vídeo |
| Con una ruta como parámetro 1 | Inicia la grabación sin mostrar cuadros. Si la ventana ya está grabando, muestra un globo de error |
| Con `stop` | Termina la grabación y guarda el vídeo. Si la ventana no está grabando, muestra el aviso «La ventana fotogramétrica no está grabando ningún vídeo.» |
| Con `cancel` | Termina la grabación y descarta el vídeo. Si la ventana no está grabando, muestra el aviso «La ventana fotogramétrica no está grabando ningún vídeo.» |

Con la interfaz desatendida (por ejemplo, la que usa un guion de Python), Digi3D.AI no muestra cuadros de diálogo: si ejecutas la orden sin parámetros y sin grabación en curso con esa interfaz, la orden no inicia ninguna grabación. Con esa interfaz, indica al menos `output_file`.

### Ejemplos:

```
GRABAR_VIDEO_ESTEREO "C:\Mis vídeos\recorrido.mp4" sbs 3840 1080 30
GRABAR_VIDEO_ESTEREO stop
```

## Observaciones

### Cuadro de configuración

El cuadro **Grabar vídeo estereoscópico** contiene estos controles:

| Control | Función |
| :--- | :--- |
| **Tipo de estereoscopía** | Elige entre **Lado a lado completo (SBS)** y **Anaglifo rojo-cian** |
| **Ancho (píxeles)** y **Alto (píxeles)** | Contienen el ancho y el alto del vídeo. Cada flecha suma o resta 2 píxeles al valor del cuadro, entre 64 píxeles y el menor de estos dos máximos: el tamaño que permite OpenGL en tu tarjeta gráfica y el límite de 4096 × 2304 píxeles del vídeo. Si el valor escrito es impar, la flecha suma o resta 2 píxeles y redondea el resultado hacia abajo al número par más cercano |
| **Cada ojo: X × Y píxeles** | Muestra el tamaño de la imagen de cada ojo. Con lado a lado completo, X es la mitad del ancho; con anaglifo, X es el ancho completo |
| **Fotogramas por segundo** | Lista con 24, 25, 30, 50 y 60 |

La orden conserva un tamaño para cada tipo de estereoscopía: al cambiar de tipo, los cuadros **Ancho** y **Alto** muestran el tamaño que corresponde al nuevo tipo. Pulsa **F1** en el cuadro para abrir esta página.

Al pulsar **Aceptar**, la orden comprueba los valores:

* Si el ancho o el alto no es un número entero positivo, muestra el mensaje «Escribe el ancho y el alto como números enteros de píxeles.» y pone el foco en el cuadro con el valor no válido.
* Si la orden no puede grabar el vídeo con la configuración indicada (por ejemplo, un tamaño que supera los límites del vídeo), muestra el motivo, que aparece en la tabla de mensajes de error, y el cuadro sigue abierto.

### Valores predeterminados y valores que se recuerdan

| Valor | Predeterminado |
| :--- | :--- |
| Tipo de estereoscopía | Lado a lado completo |
| Tamaño con lado a lado completo | 3840 × 1080 píxeles (1920 × 1080 píxeles por ojo) |
| Tamaño con anaglifo rojo-cian | 1920 × 1080 píxeles |
| Fotogramas por segundo | 30 |

La orden guarda en el registro de Windows de tu usuario el tipo de estereoscopía, el tamaño de cada tipo, los fotogramas por segundo y la última carpeta en la que guardaste un vídeo. La orden guarda estos valores solo cuando eliges el archivo en el cuadro de guardar archivo. Si pulsas **Cancelar** en el cuadro de configuración o en el cuadro de guardar archivo, la orden no guarda nada. Los valores de esta orden son independientes de los de [CAPTURAR\_ESTEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md).

Si un ancho o un alto guardado en el registro no es par o queda fuera del intervalo de 64 a 16.384 píxeles, ambos incluidos, la orden usa el ancho o el alto predeterminado del tipo. Si los fotogramas por segundo guardados no son 24, 25, 30, 50 ni 60, la orden usa 30.

### Cuadro de guardar archivo y nombre del archivo

Si ejecutas la orden sin parámetros y sin grabación en curso, la orden abre un cuadro de guardar archivo para vídeos MP4. El cuadro propone el nombre `Digi3D_AAAAMMDD_HHMMSS_SBS.mp4` con lado a lado completo o `Digi3D_AAAAMMDD_HHMMSS_Anaglifo.mp4` con anaglifo, donde AAAAMMDD y HHMMSS son la fecha y la hora locales en las que ejecutaste la orden. El cuadro se abre en la última carpeta en la que guardaste un vídeo con esta orden o, si todavía no has guardado ninguno, en la carpeta Vídeos de tu usuario. Si eliges un archivo que ya existe, el cuadro pide confirmación antes de sustituirlo. Si pulsas **Cancelar**, la orden no inicia la grabación.

### Qué ocurre al iniciar la grabación

Al iniciar, la orden comprueba la configuración, crea el codificador H.264 con Media Foundation (la tecnología de vídeo de Windows) y un archivo temporal en la carpeta del vídeo, y dibuja el primer fotograma. A continuación, la orden muestra un globo durante 8 segundos con el texto «Grabación iniciada en *ruta* (*ancho* × *alto* píxeles, *n* fotogramas por segundo). Para detener la grabación y guardar el vídeo, pulsa Entrar (sin Control, Mayúsculas ni Alt) en la ventana principal o vuelve a ejecutar GRABAR\_VIDEO\_ESTEREO.» y termina. La grabación continúa en la ventana fotogramétrica.

Hasta que termines la grabación y guardes el vídeo, el archivo que elegiste no cambia: Digi3D.AI escribe el vídeo en el archivo temporal y, al guardar, sustituye el archivo elegido por el archivo temporal. Si ya existía un archivo con ese nombre, conserva su contenido hasta ese momento. Cada ventana fotogramétrica graba su propio vídeo.

Si la orden no puede iniciar la grabación, muestra un globo de error con el texto «No se ha podido iniciar la grabación en *ruta*: *motivo*» y reproduce el sonido de error. La tabla de mensajes de error muestra los motivos.

### Cómo se graba

La frecuencia de fotogramas del vídeo es la que elegiste. Cada vez que la ventana fotogramétrica se dibuja y, según el reloj de la grabación, corresponde un fotograma nuevo, la ventana dibuja también la escena fuera de pantalla con el tamaño del vídeo y entrega el resultado al codificador. Si entre dos fotogramas la escena no cambia, el vídeo repite el fotograma anterior, de modo que el vídeo mantiene la frecuencia de fotogramas constante. La duración del vídeo es el número de fotogramas escritos dividido entre los fotogramas por segundo.

El contenido y el encuadre de cada fotograma son los de la imagen que guarda [CAPTURAR\_ESTEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md): las imágenes, las entidades, el índice y los puntos del modelo digital del terreno (MDT) ya proyectados, sin el cursor de Windows.

Si el equipo no puede leer o codificar los fotogramas con la rapidez que exige la grabación, Digi3D.AI descarta fotogramas. El globo final indica cuántos descartó.

### Cómo detener la grabación

Estas acciones terminan la grabación y guardan el vídeo:

* Pulsa **Entrar** sin Control, Mayúsculas ni Alt con el foco en la ventana principal. Si varias ventanas fotogramétricas están grabando, **Entrar** termina la grabación de cada una de ellas. Mientras alguna ventana graba, **Entrar** no ejecuta la orden que tenga asignada esa tecla. **Entrar** no detiene la grabación si el foco está en la línea de órdenes de la barra de estado, en el editor de la barra de coordenadas, en un editor de bases de datos, en el panel de chat, en el editor del panel de Python o en un panel .NET. Tampoco la detiene si hay un cuadro de diálogo modal abierto o si está activa la captura del nombre de una orden.
* Ejecuta de nuevo la orden sin parámetros.
* Elige en el menú el elemento **Ventana fotogramétrica/Grabar vídeo estereoscópico...**, que aparece marcado mientras la ventana graba.
* Ejecuta la orden con el parámetro `stop`.
* Cierra la ventana fotogramétrica que está grabando.

La orden con el parámetro `cancel` termina la grabación y descarta el vídeo: Digi3D.AI borra el archivo temporal, no modifica el archivo elegido y muestra el globo «Grabación descartada: no se ha guardado ningún archivo.».

Cuando guardas con **Entrar**, con la orden o con el menú, Digi3D.AI espera a que se escriban los fotogramas pendientes, cierra el archivo MP4 y muestra durante 8 segundos un globo con el texto «Vídeo estereoscópico guardado en *ruta* (*ancho* × *alto* píxeles, *duración* segundos, *n* fotogramas).». Si Digi3D.AI descartó fotogramas, el globo muestra un icono de advertencia y añade el texto «Se descartaron *n* fotogramas porque no había un búfer libre para leer el framebuffer (la imagen dibujada fuera de pantalla) o para entregar los píxeles al grabador.». Si no puede cerrar el archivo, muestra el globo de error «No se ha podido terminar la grabación: *motivo*».

Cuando cierras la ventana fotogramétrica que graba, Digi3D.AI guarda el vídeo y muestra durante 10 segundos el globo «Se ha guardado el vídeo estereoscópico *ruta* (*ancho* × *alto* píxeles, *duración* s).» con el título «Grabación de vídeo estereoscópico». Si no puede guardar el vídeo, el globo muestra «No se ha podido guardar el vídeo estereoscópico: *motivo*».

### Fallo del codificador durante la grabación

Si el codificador o la escritura del archivo fallan mientras grabas (por ejemplo, porque el disco está lleno), Digi3D.AI detiene la grabación sin esperar una orden tuya e intenta guardar el vídeo. A continuación, muestra durante 10 segundos un globo de error con el título «Grabación de vídeo estereoscópico». El globo contiene el texto «La grabación del vídeo estereoscópico se ha detenido por un error: *motivo*» y, en otra línea, el resultado del guardado: «Se ha guardado el vídeo estereoscópico *ruta* (*ancho* × *alto* píxeles, *duración* s).» o «No se ha podido guardar el vídeo estereoscópico: *motivo*». Si falló la escritura de los fotogramas, Digi3D.AI no guarda el vídeo y borra el archivo temporal.

### Límites del vídeo

El vídeo cumple estos límites, que corresponden al nivel 5.2 del codificador H.264:

* El ancho y el alto son números pares de al menos 64 píxeles.
* El ancho no supera 4096 píxeles y el alto no supera 2304 píxeles. Con lado a lado completo, el ancho incluye los dos ojos, así que cada ojo mide como máximo 2048 píxeles de ancho.
* Los fotogramas por segundo son 24, 25, 30, 50 o 60.
* El número de macrobloques por segundo no supera 2.073.600. Un macrobloque es un cuadrado de 16 × 16 píxeles en el que el codificador divide cada fotograma. El número de macrobloques por segundo es ⌈ancho / 16⌉ × ⌈alto / 16⌉ × fotogramas por segundo, donde ⌈x⌉ es el resultado de obtener el menor número entero mayor o igual que x.

Además, el tamaño del vídeo no puede superar el máximo que permite OpenGL en tu tarjeta gráfica y debe caber en la memoria gráfica libre. El framebuffer (la imagen fuera de pantalla en la que se dibuja cada fotograma) contiene los dos ojos uno al lado del otro.

Ejemplos de combinaciones de tamaño y fotogramas por segundo:

| Tamaño del vídeo | Macrobloques por fotograma | Fotogramas por segundo que admite |
| :--- | :--- | :--- |
| 1920 × 1080 (anaglifo predeterminado) | 8160 | 24, 25, 30, 50 y 60 |
| 3840 × 1080 (lado a lado predeterminado) | 16.320 | 24, 25, 30, 50 y 60 |
| 3840 × 2160 | 32.400 | 24, 25, 30, 50 y 60 |
| 4096 × 2304 | 36.864 | 24, 25, 30 y 50 |

### Mensajes de error

| Mensaje | Causa y solución |
| :--- | :--- |
| El sensor de la ventana fotogramétrica no admite estereoscopía. | El sensor de la ventana no admite estereoscopía o la ventana muestra una sola imagen (visualización monoscópica). Ejecuta la orden en una ventana que muestre un par estereoscópico |
| El ancho y el alto deben ser números pares de al menos 64 píxeles. | El ancho o el alto es impar o menor que 64. Indica valores pares de 64 o más |
| Los fotogramas por segundo deben ser 24, 25, 30, 50 o 60. | El parámetro 5 tiene otro valor. Indica uno de los cinco valores |
| El vídeo supera los límites del codificador H.264: como máximo 4096 × 2304 píxeles y 2.073.600 macrobloques (de 16 × 16 píxeles) por segundo. Reduce el tamaño o los fotogramas por segundo. | El ancho, el alto o los fotogramas por segundo superan los límites de la sección anterior |
| La tarjeta gráfica o su controlador no admiten el dibujo fuera de pantalla que necesita la captura (objetos framebuffer y objetos de búfer de píxeles). | La tarjeta gráfica o su controlador no permiten crear el dibujo fuera de pantalla. Actualiza el controlador de la tarjeta gráfica |
| El tamaño pedido supera los límites de OpenGL o la memoria gráfica disponible. El máximo que permiten los límites de OpenGL es X × Y píxeles; con poca memoria gráfica libre, el máximo real puede ser menor. | El tamaño del vídeo es mayor que el máximo que permite OpenGL en tu tarjeta gráfica o que el que cabe en la memoria gráfica libre. Reduce el ancho o el alto |
| Windows no puede crear un codificador de vídeo H.264 con esta configuración. | Media Foundation no puede crear el codificador con el tamaño y los fotogramas por segundo elegidos. Prueba con un tamaño menor |
| No se puede crear o escribir el archivo de destino. | La carpeta no existe, no tienes permiso para escribir en ella o el archivo elegido está bloqueado por otro programa. Elige otra ruta |
| La ventana fotogramétrica ya está grabando un vídeo. Para detener la grabación y guardar el vídeo, pulsa Entrar (sin Control, Mayúsculas ni Alt) en la ventana principal o vuelve a ejecutar GRABAR\_VIDEO\_ESTEREO. | Ejecutaste la orden con una ruta mientras la ventana grababa. Detén la grabación antes de iniciar otra |
| La ventana fotogramétrica no está grabando ningún vídeo. | Ejecutaste la orden con `stop` o `cancel` y la ventana no estaba grabando |
| El parámetro stereo\_format debe ser sbs o anaglyph, y se ha recibido «*valor*». | El parámetro 2 no es `sbs` ni `anaglyph` |
| El parámetro *width*, *height* o *fps* debe ser un número entero, y se ha recibido «*valor*». | El parámetro 3, 4 o 5 no es un número entero |
| Esta versión de la ventana fotogramétrica no permite capturar imágenes ni vídeo estereoscópicos. | La ventana en la que ejecutas la orden no ofrece la grabación estereoscópica |

Con el cuadro de configuración, la orden muestra los mensajes de las seis primeras filas en un cuadro de aviso al pulsar **Aceptar**. Con parámetros, la orden muestra todos los mensajes en un globo. En los errores de las filas del codificador, del archivo de destino, de la tarjeta gráfica y de los límites de OpenGL, el globo añade en otra línea el detalle del error en inglés, si lo hay.

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | Ventana fotogramétrica/Grabar vídeo estereoscópico... |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Órdenes relacionadas | [CAPTURAR\_ESTEREO\_SBS](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/c/capturar-estereo-sbs.md) |
| Nombre interno | {2177CD46-C6F7-4647-A65D-6A136F1D3912} |
