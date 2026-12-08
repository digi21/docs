# Orientación de los pares estereoscópicos en la pantalla
<!-- id: orientacion-de-los-pares-en-pantalla -->

Los ejemplos usan dos tipos de par estereoscópico de satélite: el par óptico que el satélite adquiere a lo largo de la traza en una sola pasada, y el par de radar de apertura sintética (SAR, *Synthetic Aperture Radar*) de ICEYE, que se forma con dos pasadas. Digi3D.AI orienta cada imagen con sus coeficientes polinómicos racionales (RPC, *Rational Polynomial Coefficients*), que transforman longitud, latitud y altura en fila y columna de la imagen. Un programa calcula todas las figuras con modelos de los sensores; los números de las figuras son resultados de ese cálculo.

## Convenciones

* Las vistas en planta tienen el norte arriba y el este a la derecha.
* En la pantalla, un giro positivo es antihorario.
* La paralaje es el desplazamiento de un punto entre la imagen izquierda y la imagen derecha. Si xI y xD son las coordenadas horizontales del punto en la pantalla en la imagen izquierda y en la imagen derecha, el relieve se ve correcto cuando xI − xD aumenta con la altura del punto: el operador percibe entonces los puntos altos más cerca que los bajos.
* El azul identifica la imagen izquierda del modelo, el naranja la imagen derecha y el verde el vector p4 − p3 que calcula Digi3D.AI (apartado 6).
* La escena de ejemplo tiene una carretera con un cruce y un paso de peatones, una parcela, una casa con tejado a dos aguas (alero a 5 m y cumbrera a 8 m sobre el suelo) y una torre de 20 m.

## 1. Órbita y traza del satélite

Los satélites ópticos de observación de la Tierra y los de ICEYE describen órbitas casi polares y heliosíncronas (la órbita pasa sobre cada latitud a la misma hora solar local), con una inclinación próxima a 98°. En cada vuelta, el satélite recorre una pasada descendente, de norte a sur, y una pasada ascendente, de sur a norte (figura 1).

![Órbita casi polar y pasadas descendente y ascendente](../../../../../images/rpc-orientacion-orbita-y-pasadas.png)

**Figura 1.** (a) Órbita casi polar con la pasada descendente (norte → sur) y la ascendente (sur → norte). (b) En planta, la traza de una pasada descendente tiene un acimut próximo a 192° y la de una pasada ascendente, próximo a 348°: las dos se desvían unos 12° al oeste del meridiano.

### Acimut de la traza

La traza es la línea que recorre sobre el terreno el punto situado en la vertical del satélite. El acimut de la traza es el ángulo de la dirección de avance del punto situado en la vertical del satélite, medido desde el norte en sentido horario: 0° es el norte, 90° el este, 180° el sur y 270° el oeste. Un acimut de 192° indica una dirección hacia el sur desviada 12° hacia el oeste. En una pasada descendente, dos causas desvían la traza hacia el oeste del meridiano (figura 2):

1. Inclinación de la órbita. Con una inclinación i de 98°, el plano de la órbita no contiene el eje de la Tierra y el satélite avanza también hacia el oeste. Sin contar la rotación de la Tierra, la dirección de avance a la latitud φ se desvía del sur un ángulo d₁ que cumple sen d₁ = |cos i| / cos φ: d₁ vale 8,0° en el ecuador, 8,5° a 20° de latitud y 10,5° a 40°.
2. Rotación de la Tierra. La superficie terrestre se desplaza hacia el este a 465 m/s en el ecuador, a 437 m/s a 20° de latitud y a 356 m/s a 40°. El satélite avanza sobre el terreno a unos 6,8 km/s a 700 km de altura y, respecto al terreno, se desplaza además hacia el oeste a la velocidad de la superficie. Esa componente desvía la traza otros 3,8° en el ecuador, 3,6° a 20° de latitud y 2,9° a 40°.

Las dos desviaciones suman 11,8° en el ecuador, 12,1° a 20° de latitud (acimut 192,1°) y 13,4° a 40° (acimut 193,4°). Los ejemplos de esta página usan una traza descendente de acimut 192°. En una pasada ascendente, las dos causas desvían la traza hacia el oeste del norte y el acimut es de 348°, con la misma desviación. Por esta desviación, el giro que calcula Digi3D.AI en el par óptico es de +102° o de −78°, y no de ±90° (apartado 5), y el norte queda 12° por debajo o por encima de la horizontal de la pantalla.

![Contribuciones al acimut de la traza](../../../../../images/rpc-orientacion-acimut-traza.png)

**Figura 2.** Traza descendente a 20° de latitud con una inclinación de 98°. La flecha discontinua morada es la dirección de avance sin la rotación de la Tierra; la flecha roja, el desplazamiento hacia el oeste por la rotación de la Tierra, a la misma escala que la velocidad del satélite; la flecha azul, la traza sobre el terreno. El recuadro amplía 6 veces el extremo de las flechas.

## 2. Toma del par óptico a lo largo de la traza

Un par óptico a lo largo de la traza (*along-track*) se adquiere en una sola pasada. En una pasada descendente, el satélite toma primero la imagen delantera (*forward*), mirando 20° hacia delante, cuando está al norte de la escena, y segundos después la imagen trasera (*backward*), mirando 20° hacia atrás, cuando ya está al sur.

Digi3D.AI muestra cada imagen proyectada sobre el plano de referencia, a la altura H (apartado 4). En esa proyección, un punto situado a una altura h sobre el plano de referencia aparece desplazado h·tan 20° en sentido contrario a su sensor: la imagen delantera desplaza la cima de la torre 7,3 m hacia el sur y la imagen trasera, 7,3 m hacia el norte (figura 3). Los puntos del suelo no se desplazan. La paralaje es la diferencia entre los dos desplazamientos, 2·h·tan 20° = 0,728·h (14,6 m en la torre y 5,8 m en la cumbrera de la casa), y tiene la dirección de la traza.

![Toma del par óptico: rayos y desplazamientos](../../../../../images/rpc-orientacion-toma-par-optico.png)

**Figura 3.** Arriba: corte vertical por la traza con los rayos de la cumbrera y de la cima de la torre hacia el satélite en las dos posiciones. Cada rayo corta el plano de referencia en el punto donde la imagen proyectada muestra la cima. Abajo: posición de la base y de la cima de cada objeto en las dos imágenes proyectadas, calculada con el modelo de la cámara.

## 3. Toma del par de radar de ICEYE

ICEYE adquiere imágenes de radar de apertura sintética (SAR). La antena mira de lado (*side-looking*), en dirección perpendicular a la traza, y el radar sitúa cada punto en la imagen según su distancia oblicua a la antena. Un par estereoscópico de ICEYE se forma con dos pasadas distintas, próximas en el tiempo, que observan la escena desde el mismo lado con ángulos de incidencia distintos. En los ejemplos, las dos pasadas son descendentes, tienen incidencias de 30° y 35° y los dos sensores están al este de la escena. Consulta también la extensión [ICEYE](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/rpc/extensiones/iceye.md).

La cima de un objeto de altura h está más cerca de la antena que su base. El radar coloca la cima en el punto del plano de referencia que está a la misma distancia oblicua de la antena, y ese punto está desplazado hacia el sensor una distancia h / tan θ, donde θ es el ángulo de incidencia (figura 4). Este desplazamiento produce el escorzo (*foreshortening*) de las laderas orientadas al sensor y, cuando la pendiente supera el ángulo de incidencia, la inversión por relieve (*layover*): la cima aparece entre la base y el sensor. El desplazamiento de la cima hacia el sensor tiene sentido contrario al desplazamiento en una imagen óptica, que desplaza los puntos altos alejándolos del sensor.

![Toma del par de ICEYE: escorzo e inversión por relieve](../../../../../images/rpc-orientacion-toma-par-iceye.png)

**Figura 4.** Arriba: corte perpendicular a la traza. Las líneas continuas son los rayos hacia los sensores; las discontinuas unen cada cima con el punto del plano de referencia que está a la misma distancia oblicua. Abajo: desplazamientos calculados con el modelo de radar; la cima de la torre aparece 34,6 m hacia el sensor en la imagen de 30° y 28,6 m en la de 35°.

Las dos imágenes desplazan las cimas en el mismo sentido, hacia los sensores, con magnitudes distintas: h / tan 30° = 1,732·h y h / tan 35° = 1,428·h. La paralaje del par es la diferencia, 0,304·h (6,1 m en la torre y 2,4 m en la cumbrera), y es perpendicular a la traza. Para la misma altura, la paralaje de este par es menos de la mitad que la del par óptico de 20° (0,728·h). La figura 5 muestra las dos imágenes de la escena, proyectadas y con el norte arriba.

![Imágenes SAR de 30° y 35° de la escena](../../../../../images/rpc-orientacion-imagenes-iceye.png)

**Figura 5.** Imágenes SAR de la escena con incidencias de 30° y 35°, proyectadas a la altura H con el norte arriba. Los objetos altos se inclinan hacia los sensores, situados al este-sudeste.

## 4. Proyección de las imágenes al sistema de referencia

Digi3D.AI no muestra las imágenes de satélite con sus filas y columnas originales. El sensor Satélite RPC (estereoscópico) dibuja cada imagen proyectada sobre el terreno: transforma cada píxel en longitud y latitud con la transformación inversa de la RPC de esa imagen, a la altura `HEIGHT_OFF` de esa misma RPC, y después en coordenadas del sistema de referencia de coordenadas (SRC) del modelo. El resultado es una imagen con el norte arriba y el este a la derecha, en la que las distancias de la pantalla son proporcionales a las distancias sobre el terreno. La proyección cambia tres propiedades de la imagen (figuras 6 y 7):

* La orientación. Las filas de una imagen original siguen la traza y las columnas son perpendiculares a ella, así que el norte de la imagen original forma con la vertical el ángulo de la traza: 12° en los ejemplos. Según el sentido en que crecen las filas y las columnas, la imagen original también puede aparecer girada 180°, como en una pasada ascendente cuya primera fila es la primera que adquiere el sensor, o reflejada, con el este a la izquierda. La imagen proyectada tiene siempre el norte arriba y el este a la derecha.
* La forma del píxel sobre el terreno. Si un sensor óptico muestrea ángulos iguales en filas y en columnas y mira θ grados fuera de la vertical, el píxel cubre en el terreno 1 / cos θ veces más en la dirección de la mirada que en la dirección perpendicular: 1,064 veces con θ = 20°, un 6,4 % más. En una imagen de radar en distancia oblicua, un píxel de tamaño Δρ cubre Δρ / sen θ sobre el terreno en la dirección perpendicular a la traza: 2,00 veces Δρ con 30° de incidencia y 1,74 veces con 35°. Sin proyectar, las dos imágenes de ese par tendrían en esa dirección escalas que difieren un 15 %. Los productos de radar que ya vienen remuestreados a distancia sobre el terreno, como los GRD (*Ground Range Detected*), no tienen este alargamiento.
* El sistema común. Las dos imágenes quedan en el mismo SRC y con la misma orientación. Digi3D.AI calcula el giro en ese SRC (apartado 6) y aplica el mismo giro a las dos imágenes.

La proyección usa una sola altura por imagen, así que no elimina el desplazamiento de los puntos que están a otra altura: ese desplazamiento es la paralaje que permite ver el relieve. La proyección usa las RPC que Digi3D.AI carga al abrir el par; el [ajuste en bloque de RPCs](/digi3d-ai/referencia/ventana-fotogrametrica/sensores/rpc/ajuste-en-bloque-de-rpcs.md) no modifica la proyección.

Para dibujar cada imagen proyectada, Digi3D.AI calcula el rectángulo envolvente de las cuatro esquinas de la imagen proyectadas y un factor de escala igual al número de píxeles del lado más largo de la imagen original dividido por el lado más largo de ese rectángulo, en unidades del SRC. Cada imagen tiene su propio factor: las dos imágenes se ven con la misma escala cuando los dos factores coinciden, como en los pares de las figuras 6 y 7.

![Proyección del par óptico al SRC](../../../../../images/rpc-orientacion-proyeccion-optico.png)

**Figura 6.** Par óptico de la pasada descendente. (a) Recorte de cada imagen original, con la fila 0 arriba: el norte forma 12° con la vertical y el píxel mide 0,50 m × 0,53 m en el terreno. (b) Huella del recorte en el terreno, con una línea cada 40 píxeles, y rectángulo envolvente de sus cuatro esquinas (línea discontinua). (c) Imagen proyectada: el rectángulo envolvente con el norte arriba. Las dos imágenes proyectadas tienen el mismo factor de escala, 1,69 píxeles por metro.

![Proyección del par de ICEYE al SRC](../../../../../images/rpc-orientacion-proyeccion-iceye.png)

**Figura 7.** Par de ICEYE con incidencias de 30° y 35°, en distancia oblicua. (a) Recorte de cada imagen original: las columnas crecen con la distancia al sensor, así que el este queda a la izquierda (imagen reflejada), y la escena aparece comprimida en la dirección de las columnas un factor sen θ (0,50 con 30° y 0,57 con 35°). (b) Huella del recorte en el terreno. (c) Imagen proyectada, con el mismo factor de escala en las dos imágenes, 1,69 píxeles por metro.

## 5. Por qué Digi3D.AI gira las imágenes

Los ojos del operador están separados en horizontal. El operador fusiona las dos imágenes en estéreo cuando la paralaje es horizontal en la pantalla; una componente vertical de la paralaje impide la fusión. Las figuras 8 a 11 muestran la escena de ejemplo tal como la presentaría Digi3D.AI a cada ojo sin girar las imágenes y después del giro que calcula, y una superposición de las dos imágenes: el rojo es la imagen que ve el ojo izquierdo y el cian la que ve el ojo derecho, como en un anaglifo. Δx y Δy son las diferencias x(ojo izquierdo) − x(ojo derecho) e y(ojo izquierdo) − y(ojo derecho) de la cima de cada objeto, en metros de terreno.

### Par óptico

En un par a lo largo de la traza, la paralaje tiene la dirección de la traza, próxima a la dirección norte-sur. Sin girar las imágenes, con el norte arriba, la cima de la torre aparece 14,2 m más abajo en la imagen del ojo izquierdo que en la del ojo derecho, y la cumbrera 5,7 m: esa paralaje vertical impide la fusión. Digi3D.AI gira las dos imágenes el mismo ángulo para que la traza quede horizontal. Después del giro, la paralaje de la torre es de +14,6 m en horizontal y de 0 m en vertical. Los elementos del suelo coinciden en las dos imágenes, y la separación horizontal crece con la altura del objeto: 5,8 m en la cumbrera, a 8 m, y 14,6 m en la torre, a 20 m.

![Caso A sin girar y girado](../../../../../images/rpc-orientacion-giro-caso-a.png)

**Figura 8.** Caso A: par óptico de la pasada descendente con la imagen delantera a la izquierda. Arriba, sin girar: las cimas se separan casi en vertical. Abajo, después del giro de +102°: las cimas se separan solo en horizontal y el norte apunta a la izquierda.

El signo del giro depende de cuál de las dos imágenes es la imagen izquierda del modelo. En el caso A, la imagen izquierda es la delantera y Digi3D.AI gira el par +102°; en el caso B, la imagen izquierda es la trasera y el giro es de −78° (figura 9). Los dos giros difieren en 180°: el norte queda a la izquierda en el caso A y a la derecha en el caso B.

![Caso B sin girar y girado](../../../../../images/rpc-orientacion-giro-caso-b.png)

**Figura 9.** Caso B: la imagen izquierda es la trasera. Después del giro de −78°, la paralaje es horizontal y el norte apunta a la derecha.

### Par de ICEYE

En un par de ICEYE, la paralaje es perpendicular a la traza, próxima a la dirección este-oeste, y ya es casi horizontal con el norte arriba: Digi3D.AI gira el par un ángulo próximo a 0° o a 180°. La diferencia respecto a 0° o a 180° es el ángulo entre la traza y el meridiano, 12° en el ejemplo. En el caso C, la imagen izquierda es la de 30°: el giro es de +12° y el norte queda arriba (figura 10). En el caso D, la imagen izquierda es la de 35°: el giro es de −168° y el norte queda abajo (figura 11).

![Caso C sin girar y girado](../../../../../images/rpc-orientacion-giro-caso-c.png)

**Figura 10.** Caso C: par de ICEYE con la imagen de 30° a la izquierda. Sin girar, la paralaje de la torre ya es casi horizontal (Δx = +5,9 m, Δy = −1,3 m). Después del giro de +12°, Δy es 0.

![Caso D sin girar y girado](../../../../../images/rpc-orientacion-giro-caso-d.png)

**Figura 11.** Caso D: la imagen izquierda es la de 35°. Sin girar, Δx es negativo (−5,9 m) y el relieve se vería invertido. Después del giro de −168°, Δx = +6,1 m y el norte apunta hacia abajo.

### Qué imagen es la izquierda: los sensores en planta

En los casos calculados, el giro deja a la derecha de la pantalla la base del par: el vector, en planta, que va del sensor de la imagen izquierda al sensor de la imagen derecha. Las figuras 12 a 15 muestran, para cada caso, los sensores en planta, el vector p4 − p3 que calcula Digi3D.AI (apartado 6) y la pantalla después del giro.

* Caso A: la imagen izquierda es la delantera, tomada al norte de la escena. La base apunta hacia el sur y el norte queda a la izquierda.
* Caso B: la imagen izquierda es la trasera. La base apunta hacia el norte y el norte queda a la derecha.
* En una pasada ascendente, el satélite toma la imagen delantera al sur de la escena: con la imagen delantera a la izquierda, el norte queda a la derecha (caso G de la tabla 1); con la imagen trasera a la izquierda, el norte queda a la izquierda (caso H).
* Caso C: el sensor de la imagen izquierda (30°) está al oeste del sensor de la imagen derecha (35°). La base apunta al este y el norte queda arriba.
* Caso D: el sensor de la imagen izquierda (35°) está al este del sensor de la imagen derecha. La base apunta al oeste y el norte queda abajo.
* Si los sensores de las dos pasadas están al oeste de la escena (casos E y F de la tabla 1), la relación con el ángulo de incidencia se invierte: con la imagen de 30° a la izquierda, el norte queda abajo.

![Caso A en planta y en la pantalla](../../../../../images/rpc-orientacion-planta-caso-a.png)

**Figura 12.** Caso A en planta (izquierda) y en la pantalla después del giro de +102° (derecha). El vector p4 − p3 apunta hacia el sur, del sensor izquierdo al derecho; en la pantalla apunta a la derecha.

![Caso B en planta y en la pantalla](../../../../../images/rpc-orientacion-planta-caso-b.png)

**Figura 13.** Caso B. El vector p4 − p3 apunta hacia el norte; después del giro de −78° apunta a la derecha de la pantalla, y el norte también.

![Caso C en planta y en la pantalla](../../../../../images/rpc-orientacion-planta-caso-c.png)

**Figura 14.** Caso C: la imagen izquierda se adquirió en la pasada de incidencia de 30°; el sensor de esa imagen está al oeste del sensor de la imagen de 35°. El vector p4 − p3 apunta hacia el este-sudeste; después del giro de +12°, el norte queda arriba.

![Caso D en planta y en la pantalla](../../../../../images/rpc-orientacion-planta-caso-d.png)

**Figura 15.** Caso D: la imagen izquierda se adquirió en la pasada de incidencia de 35°. El vector p4 − p3 apunta hacia el oeste-noroeste; después del giro de −168°, el norte queda abajo.

## 6. Cómo calcula Digi3D.AI el giro

Digi3D.AI no aplica las reglas del apartado 5: calcula el giro al abrir el modelo, a partir de las RPC de las dos imágenes, con el método del apartado 3.1 del artículo «Epipolar resampling of linear pushbroom satellite imagery by a new epipolarity model» (dirección de la línea epipolar). El mismo cálculo sirve para imágenes ópticas y de radar, porque solo usa dos transformaciones de cada RPC: la directa, de terreno a fila y columna, y la inversa, de fila y columna a terreno a una altura dada. Digi3D.AI ejecuta estos pasos (figura 16):

1. Toma el punto de normalización de la RPC izquierda (`LONG_OFF`, `LAT_OFF`, `HEIGHT_OFF`), que está aproximadamente en el centro de la imagen izquierda, y calcula con la RPC izquierda su posición a (fila y columna) en la imagen izquierda. La altura H del cálculo es `HEIGHT_OFF`.
2. Calcula con la RPC izquierda los puntos del terreno p1 y p2 que se proyectan en a a las alturas H + 10 m y H − 10 m. Los dos puntos están en el rayo de a.
3. Calcula con la RPC derecha las posiciones b y c de p1 y p2 en la imagen derecha.
4. Calcula con la RPC derecha los puntos del terreno p3 y p4 que se proyectan en b y c a la altura H.
5. Transforma p3 y p4 de longitud y latitud al SRC del terreno del modelo y calcula el acimut del vector p4 − p3. Este vector es la dirección de la línea epipolar en el terreno: indica hacia dónde se mueve, en la imagen derecha proyectada a la altura H, un punto del rayo de a cuando su altura disminuye.
6. Gira las dos imágenes el ángulo acimut − 90°, en sentido antihorario. Después del giro, p4 − p3 apunta a la derecha de la pantalla: un punto más alto aparece en la imagen derecha desplazado hacia la izquierda respecto a la imagen izquierda, y el operador lo percibe más cerca.

Si alguna transformación inversa no converge, Digi3D.AI no aplica este giro.

![Pasos del cálculo del giro](../../../../../images/rpc-orientacion-calculo-del-giro.png)

**Figura 16.** Los seis pasos del cálculo en el caso A. Pasos 1 a 4: corte vertical por el plano que contiene los dos rayos, con la escala vertical exagerada; en cada viñeta, los elementos del paso tienen el color intenso. Paso 5: acimut de p4 − p3 en el SRC. Paso 6: pantalla después del giro.

### Comprobación numérica

Un programa reproduce los pasos 1 a 6 con dos modelos de sensor sobre Tierra plana: una cámara de empuje (*pushbroom*) a 700 km de altura con un ángulo de mirada de ±20° a lo largo de la traza, y un radar a 560 km con incidencias de 30° y 35° y Doppler cero. La traza tiene un acimut de 192° en las pasadas descendentes y de 348° en las ascendentes (casos G y H), y H = 500 m. La columna «xI − xD» de la tabla 1 da la diferencia horizontal en la pantalla, en metros de terreno, de un punto 50 m más alto que H; es positiva en los ocho casos, con la opción «Mantener el norte en la mitad superior de la pantalla» activada o desactivada, y la diferencia vertical es inferior a 10⁻¹⁰ m. El mismo programa dibuja las figuras con las posiciones que calcula y se detiene si una figura no coincide con el cálculo.

## 7. Opción «Mantener el norte en la mitad superior de la pantalla»

La versión beta 2027.0.0.436 añade la opción [Mantener el norte en la mitad superior de la pantalla](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/satelite-rpc-estereoscopico/mantener-el-norte-en-la-mitad-superior-de-la-pantalla.md). Después del giro epipolar, Digi3D.AI mide el ángulo del norte en la pantalla respecto a la vertical, positivo en sentido horario. Si la opción está activada y ese ángulo queda fuera del intervalo (−90°, 90°], es decir, si el norte quedaría en la mitad inferior de la pantalla (casos A, D, E y G de la tabla 1), Digi3D.AI hace dos cambios a la vez:

* suma 180° al giro de las dos imágenes, e
* intercambia los ojos: muestra la imagen izquierda del modelo al ojo derecho y la imagen derecha al ojo izquierdo.

Un giro de 180° mantiene la paralaje horizontal, pero cambia su signo: la diferencia x(ojo izquierdo) − x(ojo derecho) de un punto alto pasa a ser negativa, y el operador percibe los puntos altos más lejos que los bajos. Este relieve invertido se llama pseudoestéreo. El intercambio de ojos vuelve a cambiar el signo de la diferencia y restituye el relieve. Por eso Digi3D.AI no aplica el giro de 180° sin el intercambio de ojos. La figura 17 muestra cómo el giro de 180° y el intercambio de las imágenes entre los ojos afectan al relieve en el caso A.

![Giro de 180° con y sin intercambio de ojos](../../../../../images/rpc-orientacion-pseudoestereo.png)

**Figura 17.** Caso A. Superposición de la imagen del ojo izquierdo (rojo) y la del ojo derecho (cian) con el giro calculado (+102°), con el giro de −78° (+102° + 180°) sin intercambiar los ojos y con el intercambio de ojos. Las flechas negras van de la cima en la imagen del ojo izquierdo a la cima en la imagen del ojo derecho.

Con la opción activada, el norte queda en la mitad superior de la pantalla en los ocho casos (figura 18). En las pasadas descendentes (A y B) queda arriba a la derecha, a +78° de la vertical con la traza de acimut 192°; en las ascendentes (G y H), arriba a la izquierda, a −78° con la traza de acimut 348°; y en los pares de ICEYE (C a F), arriba, a −12°.

![Dirección del norte en cada caso sin la opción y con la opción](../../../../../images/rpc-orientacion-opcion-norte-arriba.png)

**Figura 18.** Pantalla de cada caso de la tabla 1 sin la opción y con la opción. La zona sombreada es la mitad inferior de la pantalla. El ángulo del norte se mide respecto a la vertical, en sentido horario.

**Tabla 1.** Resultados del cálculo numérico. «Norte» es el ángulo del norte en la pantalla respecto a la vertical, positivo en sentido horario, y la mitad de la pantalla en la que queda. xI − xD corresponde a un punto 50 m más alto que H. Las tres últimas columnas dan el resultado con la opción activada («sí»: intercambia los ojos).

| Caso | Par | Imagen izquierda | p4 − p3 (E; N), m | Acimut | Giro | Norte | xI − xD (m) | Giro (opción) | Norte (opción) | Ojos (opción) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A | Óptico, descendente | delantera (al norte) | −3,03; −14,24 | 192,0° | +102,0° | −102° (inferior) | +36,4 | −78,0° | +78° (superior) | sí |
| B | Óptico, descendente | trasera (al sur) | +3,03; +14,24 | 12,0° | −78,0° | +78° (superior) | +36,4 | −78,0° | +78° (superior) | no |
| C | ICEYE, sensores al este | 30° (sensor más al oeste) | +5,95; −1,26 | 102,0° | +12,0° | −12° (superior) | +15,2 | +12,0° | −12° (superior) | no |
| D | ICEYE, sensores al este | 35° (sensor más al este) | −5,95; +1,26 | 282,0° | −168,0° | +168° (inferior) | +15,2 | +12,0° | −12° (superior) | sí |
| E | ICEYE, sensores al oeste | 30° (sensor más al este) | −5,95; +1,26 | 282,0° | −168,0° | +168° (inferior) | +15,2 | +12,0° | −12° (superior) | sí |
| F | ICEYE, sensores al oeste | 35° (sensor más al oeste) | +5,95; −1,26 | 102,0° | +12,0° | −12° (superior) | +15,2 | +12,0° | −12° (superior) | no |
| G | Óptico, ascendente | delantera (al sur) | −3,03; +14,24 | 348,0° | −102,0° | +102° (inferior) | +36,4 | +78,0° | −78° (superior) | sí |
| H | Óptico, ascendente | trasera (al norte) | +3,03; −14,24 | 168,0° | +78,0° | −78° (superior) | +36,4 | +78,0° | −78° (superior) | no |
