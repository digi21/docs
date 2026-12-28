# Pestaña Visualización
<!-- id: lop.tab.view -->

La pestaña **Visualización** mueve la cámara, controla cómo dibuja el visor los puntos, el fondo y las fotos esféricas, abre mapas web e inicia la realidad virtual.

## Grupo Cámara

| Botón | Qué hace |
|---|---|
| **Frontal**, **Atrás**, **Izquierda** y **Derecha** | Orientan la cámara en horizontal hacia cada uno de los cuatro lados. La posición de la cámara no cambia. |
| **Arriba** | Orienta la cámara para mirar hacia abajo. La posición de la cámara no cambia. |
| **Abajo** | Orienta la cámara para mirar hacia arriba. La posición de la cámara no cambia. |
| **Zoom extensión** | Mueve la cámara para encuadrar las nubes, o la región aislada, sin cambiar la orientación. |
| **Guardar vista** | Guarda en un fichero `.lopview` las capas abiertas, la cámara y los ajustes de visualización. |
| **Abrir vista** | Sustituye las capas actuales por las de un fichero `.lopview`. No necesita un documento abierto. |
| **Ir a origen** | Acerca la cámara a un punto de referencia de la primera nube del documento. |
| [**Ir a coordenadas**](ir-a-coordenadas.md) | Mueve la cámara para mirar el punto de las coordenadas indicadas. |
| [**Orbitar**](orbitar.md) | Gira la cámara alrededor de un punto. |
| [**Desplazar la cámara**](desplazar-la-camara.md) | Desplaza la cámara al arrastrar un punto de la nube. |
| [**Rotar la cámara**](rotar-la-camara.md) | Gira la cámara sin desplazarla. |

El botón de la esquina del grupo **Cámara** muestra estos controles:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Ángulo de visión (°)** | 45 | Ángulo de visión de la cámara en grados. `Ctrl` y la rueda cambian el ángulo entre 10 y 90 grados, ambos incluidos. |
| **Distancia de la cámara al plano de recorte cercano (unidades de la nube)** | 0,3 | El visor no dibuja los puntos más cercanos a la cámara que esta distancia. |
| **Distancia de la cámara al plano de recorte lejano (unidades de la nube)** | 2000 | El visor no dibuja los puntos más lejanos que esta distancia. |

## Grupo Visualización de puntos

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Ver puntos** | Activado | Muestra u oculta los puntos. |
| **Color de los puntos** | **Cota** | Elige el dato que da color a cada punto: **RGB** (componentes rojo, verde y azul), **Clasificación**, **Intensidad**, **Cota**, **RGB × Intensidad**, **Por nube** o **Número de retorno**. Si ninguna nube tiene color, las opciones que necesitan color están deshabilitadas. |
| **Escala de colores** | **Arcoíris** | **Escala de grises**, **Arcoíris**, **Viridis**, **Turbo** o **Azul-rojo**. Está habilitada si el color elegido usa una escala. |
| **Rango de valores para el color** | **Automático** | **Automático** o **Manual**, con los valores **Mínimo** y **Máximo** en el modo manual. El botón **Restablecer** copia en **Mínimo** y **Máximo** el rango de los datos. |

El botón de la esquina del grupo muestra estos controles:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Tamaño del punto** | 1 (mínimo 0,1) | Multiplica el tamaño con que se dibujan los puntos. |
| **Nivel de detalle** | 2 píxeles | Separación máxima en pantalla entre puntos: un valor menor dibuja más puntos. |
| **Forma del punto** | **Cuadrado** | **Cuadrado**, **Redondo** o **Paraboloide**. |
| **Sombreado por profundidad (EDL)** | Desactivado | Sombrea los bordes según la profundidad (EDL, *eye-dome lighting*). |
| **Intensidad del sombreado** | 300 | Intensidad del sombreado anterior. Habilitado si el sombreado está activado. |

## Grupo Fondo

| Control | Qué hace |
|---|---|
| **Cielo** | Elige una imagen de cielo o **Ninguno**. |
| **Color** | Color del fondo, negro de forma predeterminada. Está habilitado si **Cielo** es **Ninguno**. |

## Grupo Imágenes esféricas

| Control | Qué hace |
|---|---|
| **Ver esferas** | Muestra u oculta las esferas de las fotos esféricas (desactivado de forma predeterminada). Al ocultar las esferas, la cámara sale de la foto. |
| [**Ir a la foto más cercana de este lado**](ir-a-la-foto-mas-cercana.md) | Abre la foto desde la que se ve un punto. Está habilitado si hay fotos esféricas. |

El botón de la esquina del grupo muestra **Radio de las esferas** (1 unidad de la nube de forma predeterminada; es además la distancia a la que la cámara entra en una foto) y **Color** (azul de forma predeterminada).

## Grupo Mapa

El botón dividido **Google Maps** abre [Google Maps](google-maps.md). El menú del botón contiene [Google Street View](google-street-view.md), [Google Earth](google-earth.md), [Bing Maps](bing-maps.md), [OpenStreetMap](openstreetmap.md) y [SIGPAC](sigpac.md). Los comandos de mapa están deshabilitados si el documento no tiene un sistema de referencia de coordenadas conocido.

## Grupo Realidad virtual

El botón dividido **Realidad virtual** inicia la realidad virtual en el dispositivo elegido en el menú: **Visor de realidad virtual (OpenXR)** o **Gafas estereoscópicas lado a lado**. OpenXR es la interfaz estándar de los visores de realidad virtual. Pulsa el botón otra vez para terminar la realidad virtual. El botón no necesita un documento abierto.

Por ejemplo, puedes usar un visor Meta Quest conectado al ordenador con Link. Antes de pulsar **Realidad virtual**, inicia Link en el visor. Si Lot Of Points indica que Windows no tiene ningún runtime (entorno de ejecución) de OpenXR activo, abre Meta Horizon Link en el ordenador y establécelo como runtime de OpenXR activo en sus ajustes generales.

## Comandos sin botón

Ejecuta estos comandos desde el cuadro de comandos (tecla `Intro`) o con un atajo de teclado:

* [Desplazar la cámara al objetivo](desplazar-la-camara-al-objetivo.md)
* [Tentativo (snap)](tentativo.md)
* [Ángulo de visión](angulo-de-vision.md)
* **Deseleccionar punto**: quita la marca del punto señalado.
* **Aumentar la distancia entre ojos de las gafas lado a lado** y **Reducir la distancia entre ojos de las gafas lado a lado**.
