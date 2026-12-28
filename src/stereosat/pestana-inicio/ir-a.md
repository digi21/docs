# Grupo «Ir a»
<!-- id: stereosat.view.go-to-coordinates -->

El grupo «Ir a» de la pestaña «Inicio» lleva el cursor, el punto del terreno de la marca central, a una
posición. Los dos botones necesitan un par abierto y no tienen atajo por defecto. La escala y el giro de la
vista no cambian.

## Ir a origen

«Ir a origen» coloca el cursor en el punto de origen del modelo: la longitud, la latitud y la altura de
referencia de los coeficientes polinómicos racionales (RPC, el modelo matemático de la imagen) de la imagen
izquierda.

## Ir a coordenadas

![Cuadro «Ir a coordenadas» con los tres sistemas de coordenadas y un archivo de puntos abierto](../../images/stereosat-ir-a-coordenadas.png)

1. Pulsa «Ir a coordenadas».
2. Elige una opción en «Sistema de coordenadas».
3. Escribe las coordenadas en el cuadro de texto, titulado «X Y [Z]» o, con coordenadas geográficas,
   «Longitud Latitud [h]». El cuadro se abre con la posición actual del cursor.
4. Pulsa «Aceptar».

| Sistema | Qué escribes |
|---|---|
| «Proyectadas (UTM) + altura elipsoidal» | X (este), Y (norte) y Z en metros. UTM significa Universal Transversa de Mercator |
| «Proyectadas (UTM) + altura EGM2008» | X e Y en metros, y Z en metros sobre el geoide EGM2008, el modelo gravitatorio terrestre de 2008 |
| «Geográficas WGS 84 + altura elipsoidal» | Longitud y latitud en grados decimales del sistema geodésico mundial de 1984 (WGS 84), y altura en metros |

La altura elipsoidal se mide sobre el elipsoide WGS 84. La opción EGM2008 está deshabilitada si no has
descargado la malla del geoide en [«Geoide»](../configuracion/geoide.md).

Escribe 2 o 3 números separados por espacios, comas, puntos y coma o tabuladores. Usa el punto como
separador decimal, porque la coma separa números. Sin el tercer número, el cursor conserva la altura
actual. Si «Proyectar Z» está activado y hay altura en el destino, el cursor toma esa altura.

Si las coordenadas no son válidas o el punto queda fuera de una de las imágenes, el cuadro sigue abierto y
muestra el motivo en rojo, por ejemplo «El punto … queda fuera de al menos una de las dos imágenes del
par.» o «Se esperaban 2 o 3 números (X Y Z) y se han encontrado …».

StereoSat recuerda el último sistema elegido.

## Elegir el punto de un archivo

1. Pulsa «Abrir archivo de puntos…» en el cuadro.
2. Selecciona un fichero de texto.
3. Haz clic en un punto de la lista, que muestra «Nombre», X, Y, Z y «Descripción». Sus coordenadas pasan
   al cuadro de texto.
4. Comprueba que «Sistema de coordenadas» es el del fichero. StereoSat no convierte las coordenadas.
5. Pulsa «Aceptar».

El fichero tiene un punto por línea, con el nombre, X, Y, Z y una descripción opcional, separados por
espacios, tabuladores, comas, puntos y coma o el signo igual. Usa el punto decimal. StereoSat ignora una
primera línea de cabecera y muestra el número de las líneas no válidas. Ejemplo:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
