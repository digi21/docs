# Configuración
<!-- id: lop.configuration -->

La ventana **Configuración** reúne los ajustes de Lot Of Points. Abre la ventana con el botón **Configuración** de la barra de título y elige una sección en el menú de la izquierda. `F1` en la ventana abre esta página, salvo en las secciones que tienen una página de ayuda propia.

## Ratón

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Velocidad de rotación** | 0,1 | Grados que gira la cámara por cada píxel arrastrado. |
| **Avance de cámara por muesca** | 0,15 | Fracción de la distancia al objetivo que la cámara recorre con cada muesca de la rueda. |

La sección tiene una lista para la acción de pulsar cada botón (izquierdo, medio y derecho) y para el doble clic con cada botón, fuera de una foto esférica y dentro de una foto esférica. Las acciones posibles son **No hacer nada**, **Desplazar la cámara**, **Rotar la cámara**, **Orbitar**, **Desplazar la cámara al objetivo (punto o esfera localizados)** y **Tentativo (snap)**.

Los valores predeterminados son:

| Gesto | Fuera de una foto esférica | Dentro de una foto esférica |
|---|---|---|
| Botón izquierdo | Orbitar | Rotar la cámara |
| Botón medio | Rotar la cámara | Rotar la cámara |
| Botón derecho | Desplazar la cámara | Rotar la cámara |
| Doble clic con el botón izquierdo | Desplazar la cámara al objetivo | Desplazar la cámara al objetivo |
| Doble clic con el botón medio o el derecho | No hacer nada | No hacer nada |

## Atajos de teclado

La sección asigna combinaciones de teclas a los comandos:

1. Haz clic en la casilla **Combinación** y pulsa las teclas. Para un atajo de dos pasos, pulsa a continuación la segunda combinación.
2. Escribe en la casilla **Comando** para buscar el comando.
3. Pulsa **Asignar**. Si la combinación ya pertenece a otro comando, Lot Of Points pide confirmación antes de sustituir la asignación.

La tabla muestra las columnas **Comando**, **Identificador**, **Atajo** y **Origen**.

## Animaciones de cámara

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Segundos que dura la animación** | 0,3 | Duración mínima de la animación de la cámara. Con 0, la cámara pasa al destino sin animación. |
| **Segundos que dura la animación más larga** | 2 | Duración máxima. Lot Of Points calcula la duración según la distancia recorrida. |
| **Invertir ejes** (**Desplazar la cámara**, **Rotar la cámara** y **Orbitar**) | Desactivado | Invierte el sentido del movimiento del comando correspondiente. |
| **Centrar en pantalla el punto sobre el que se orbita** | Desactivado | Lleva el punto de giro al centro de la pantalla al orbitar. |
| **Distancia al punto seleccionado a la que situar la cámara** | 10 unidades de la nube | Distancia a la que quedan la cámara y el punto de destino en los comandos que acercan la cámara a un punto. |
| **Ajustar el zoom para encuadrar la geometría o el contenido representado por el elemento del panel Capas** | Desactivado | Al centrar una geometría o un elemento del panel **Capas**, acerca o aleja la cámara hasta que el contenido quepa en la vista. Desactivado, conserva la distancia al centro del contenido. |
| **Velocidad de movimiento (W-A-S-D)** | 1 unidad de la nube | Distancia que avanza la cámara con cada pulsación de `W`, `A`, `S` o `D`. |

## SpaceMouse

Ajustes del SpaceMouse, un mando para mover la cámara en tres dimensiones.

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Velocidad de movimiento** | 0,01 | Unidades de la nube por cada unidad que entrega el mando. |
| **Velocidad según la distancia** | Desactivado | Sustituye la velocidad fija por la velocidad relativa. |
| **Velocidad de movimiento relativa** | 0,0002 | Fracción de la distancia de referencia que se desplaza la cámara por cada unidad del mando. La distancia de referencia se mide desde la cámara hasta el punto situado en el centro del visor o, si no hay punto, hasta el centro del documento. |
| **Velocidad de rotación** | 0,01 | Grados por cada unidad que entrega el mando. |
| **Ignorar desplazamiento**, **Ignorar cabeceo** e **Ignorar guiñada** | Desactivado | Lot Of Points no aplica a la cámara, respectivamente, el desplazamiento, el giro hacia arriba y abajo ni el giro a izquierda y derecha que envía el mando. |

## Viendo una fotografía esférica

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Cambio de ángulo de visión con la rueda** | 0,01 | Grados que cambia el ángulo de visión por cada unidad que entrega la rueda; una muesca suele entregar 120 unidades. |
| **Al salir de la foto recuperar la zoom anterior** | Desactivado | Restaura el ángulo de visión que tenía la cámara al entrar en la foto. |
| **Alto de la miniatura de las imágenes esféricas** | 200 píxeles | Se aplica al abrir una nube. |
| **Alto de las imágenes esféricas** | 4096 píxeles | Se aplica al abrir una nube. |

## Visor de realidad virtual

| Ajuste | Predeterminado | Rango | Qué ajusta |
|---|---|---|---|
| **Máximo de puntos por ojo** | 2.000.000 | De 250.000 a 8.000.000 | Número máximo de puntos que dibuja Lot Of Points para cada ojo. |
| **Número de teselas automático** | Activado | | Ajusta las teselas (bloques de puntos) por ojo según el tiempo de dibujo. |
| **Muestras por píxel** | 4 | 1, 4 u 8 | Suavizado de los bordes; se aplica al iniciar la sesión siguiente. |
| **Modo de desplazamiento** | Teletransporte | **Teletransporte** o **Desplazamiento libre** | Forma de desplazarte con los mandos. |
| **Modo de giro** | Por pasos | **Por pasos** o **Continuo** | Forma de girar con los joysticks. |
| **Ángulo del paso (grados)** | 30 | De 15 a 90 | Ángulo de cada giro por pasos. |
| **Velocidad del giro continuo (grados por segundo)** | 60 | De 10 a 180 | Velocidad máxima del giro continuo. |
| **Velocidad del desplazamiento libre (metros por segundo)** | 1,5 | De 0,1 a 20 | Velocidad máxima; se duplica con el joystick izquierdo pulsado. |
| **Oscurecer los bordes de la imagen** | Activado | | Oscurece los bordes durante el desplazamiento libre y el giro continuo. |
| **Invertir los ejes de la órbita con el joystick** | Desactivado | | Invierte los giros de la órbita del joystick derecho. |
| **Semiángulo del cono del rayo (grados)** | 1,5 | De 0,5 a 5 | Amplitud de la búsqueda de puntos del mando derecho. |

Los rangos de la tabla incluyen ambos extremos.

## Gafas lado a lado

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Monitor de las gafas** | **Automático** | Monitor en el que se abre la ventana de los dos ojos; se aplica al iniciar el modo de gafas. |
| **Disposición de los ojos** | **Full SBS (ancho completo)** | SBS significa *side by side*, lado a lado. **Half SBS** comprime la imagen de cada ojo a la mitad de su ancho. |
| **Distancia entre ojos (m)** | 0,063 | Distancia entre las cámaras de los dos ojos, de 0,001 a 100 metros, ambos incluidos. |

## Digitalización

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Abrir el panel de atributos al empezar a dibujar** | Activado | Abre el panel de atributos al activar una herramienta de dibujo. |
| **Color del volumen de la selección** | | Color de la esfera, el cilindro o la caja de las [herramientas de selección](pestanas/seleccion/README.md). |

## Asistente de IA

La sección tiene, por cada proveedor de inteligencia artificial (IA), su **URL** (dirección base de la interfaz de programación del proveedor) y su **Clave de API**. API significa interfaz de programación de aplicaciones. Si la URL está vacía, Lot Of Points usa la URL predeterminada del proveedor.

| Ajuste | Predeterminado | Qué ajusta |
|---|---|---|
| **Mostrar el código Python que ejecuta el asistente** | Desactivado | Muestra en el chat el código y la salida del código. |
| **Mostrar el contador de tokens** | Desactivado | Muestra el número de tokens (unidades de texto) que procesa el modelo. |
| **Confirmar las operaciones peligrosas** | Activado | Pide confirmación antes de borrar o clasificar puntos, escribir o borrar archivos, ejecutar programas o acceder a la red. |
| **Permitir el acceso a internet** | Activado | Permite al asistente buscar en la web y descargar páginas. |
| **Consultar los ejemplos del kit de desarrollo de software (SDK)** | Activado | Permite al asistente leer los ejemplos de programación. |
| **Servidor MCP**: **Activado** | Desactivado | Inicia el servidor MCP (*Model Context Protocol*, protocolo de contexto de modelos) para clientes del equipo. |
| **Puerto** | 4458 | Puerto del servidor, que solo acepta conexiones del propio equipo. |
| **Token** | | El botón **Regenerar** crea un token nuevo para autenticar a los clientes. |
| **Claude Code** | | El botón **Copiar** copia la orden que registra el servidor en Claude Code. |

## Extensiones y parámetros de algoritmos

La sección **Extensiones** aparece cuando hay comandos de extensiones instaladas, y permite habilitar o deshabilitar cada extensión y cada comando. Los algoritmos y comandos que declaran parámetros añaden sus propias secciones.

## Esquemas de capas

La sección edita los esquemas de capas: las tablas, los campos, los valores posibles, los códigos y el rótulo de los puntos de cada tabla. El botón **Añadir tablas de medidas** añade al esquema las tablas de medidas y el botón **Guardar** guarda los cambios.

## Licencias

La sección muestra el estado de la licencia del equipo y los módulos con licencia, y permite registrar el equipo y renovar la autorización de uso en lotofpoints.xyz.

## Acerca de

La sección muestra la información de Lot Of Points, los enlaces de ayuda y soporte, los créditos y la opción **Ofrecer el envío de informes de error al iniciar Lot Of Points**.
