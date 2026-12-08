# Forzar a que la coordenada Z sea perpendicular al SRC
<!-- id: forzar-z-perpendicular-al-src -->

La opción **Ventana fotogramétrica/Plano de movimiento/Forzar a que la coordenada Z sea perpendicular al SRC** indica si, al cambiar la coordenada Z con el dispositivo de entrada, el punto medido se desplaza en vertical en el sistema de referencia de coordenadas (SRC) del modelo o a lo largo del rayo de la imagen izquierda.

## Qué hace

El plano de movimiento determina cómo Digi3D.AI convierte un movimiento del dispositivo de entrada en los ejes X, Y y Z en un desplazamiento en el terreno. Digi3D.AI representa esa conversión con una matriz de nivelación de 3 × 3. Con la opción **El calculado automáticamente por el sensor** del submenú **Plano de movimiento**, la matriz de nivelación es la que calcula el sensor.

* **Opción activada** (valor por defecto). Digi3D.AI anula en la matriz de nivelación las componentes horizontales (X e Y) de la tercera columna y las componentes verticales (Z) de las dos primeras columnas. Un cambio de la coordenada Z solo modifica la Z del terreno, y un cambio de la coordenada X o Y del dispositivo no modifica la Z del terreno.
* **Opción desactivada**. Digi3D.AI conserva la matriz de nivelación que calcula el sensor. Con los sensores Satélite RPC (estereoscópico) y Cónico, la tercera columna representa la dirección del rayo del píxel central de la imagen izquierda: al cambiar la coordenada Z, el punto medido recorre ese rayo. Al cambiar la Z, el píxel central de la imagen izquierda permanece fijo y la imagen derecha solo se mueve por la paralaje. Si el rayo no es vertical, al cambiar la coordenada Z también cambian la X y la Y del terreno.

Al marcar o desmarcar la opción, Digi3D.AI recalcula el plano de movimiento en ese momento y guarda el valor para las sesiones siguientes.

## Cuándo desactivar la opción

Desactiva la opción con pares de imágenes de satélite en los que, al cambiar la coordenada Z con la opción activada, las dos imágenes se desplazan en X en el mismo sentido varios píxeles por metro, y quieres que el píxel central de la imagen izquierda permanezca fijo al cambiar la Z. Ocurre, en especial, con imágenes de radar de apertura sintética (SAR, *Synthetic Aperture Radar*) de ICEYE tomadas desde el mismo lado: el relieve desplaza los puntos elevados en la imagen de radar (*layover*), y ese desplazamiento mueve las dos imágenes en el mismo sentido.

En un par de ICEYE medido con la opción activada, un metro de cambio en la Z desplazaba una imagen 7,05 píxeles y la otra 9,51 píxeles. La diferencia entre los dos desplazamientos, 2,46 píxeles, es la paralaje. Con la opción desactivada, el píxel central de la imagen izquierda permanece fijo al cambiar la Z y la imagen derecha se desplaza solo por la paralaje.

Digi3D.AI usa la dirección del rayo del píxel central de la imagen izquierda para calcular el movimiento al cambiar la coordenada Z. En puntos alejados del centro de la imagen, el punto medido puede desplazarse en la imagen izquierda.

## Cuándo está disponible

La opción del menú solo está habilitada si está seleccionada **El calculado automáticamente por el sensor** y la opción **Bloquear** del plano de movimiento no está activada. En los demás casos, la opción está deshabilitada.

## Sensores a los que afecta

La opción modifica la matriz de nivelación con cualquier sensor, mientras el plano de movimiento sea **El calculado automáticamente por el sensor**. Estos sensores calculan su propia matriz de nivelación:

* **Satélite RPC (estereoscópico)**. La tercera columna es la dirección del rayo del píxel central de la imagen izquierda, dividida por su componente Z. El sensor Satélite RPC estereoscópico calcula la matriz de nivelación únicamente si el modelo tiene orientación absoluta; si no la tiene, la matriz es la matriz identidad.
* **Cónico**. La tercera columna es el eje óptico de la cámara izquierda. El sensor Cónico calcula la matriz de nivelación a partir de la orientación de la cámara únicamente cuando proyecta las imágenes (consulta [Modo de presentación de imágenes](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/sensor-conico/modo-de-presentacion-de-imagenes.md)).

Con los demás sensores, incluidos el Satélite RPC monoscópico y el tri-estereoscópico, y con el sensor Cónico cuando no proyecta las imágenes, Digi3D.AI calcula la matriz a partir del plano que forman tres píxeles consecutivos de la imagen. Con esos sensores, la opción solo cambia el resultado si la matriz calculada tiene distintas de cero alguna de las componentes que la opción anula.

<details>
<summary>Dónde se almacena</summary>

| Registro | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Configuration` |
| :--- | :--- |
| Valor | `ZPlanoDeComparacionPerpendicularSrc` |
| Tipo | `REG_DWORD` |
| Valor por defecto | 1 |

Es un valor de cada usuario de _Windows_: no está en el archivo Digi3DNET.db y las sentencias SQL del cuadro de diálogo [Configuración avanzada](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion-avanzada.md) no lo modifican. Si el valor no existe en el registro, la opción está activada.

</details>
