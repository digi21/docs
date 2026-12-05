# Ejemplo 10: Automatizar MDTopX con un guion de Python
<!-- id: ejemplo10 -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre los puntos de la carpeta *datos* y **Abrir resultados esperados**, el resultado de la carpeta *resultados*.

* Categoría: Automatización.
* Nivel: Avanzado.
* Duración: 10 minutos.

## Objetivo

Ejecutar dentro de MDTopX un guion de Python que abre unos puntos, los triangula y calcula la cota de una lista de puntos sobre el modelo digital del terreno. El mismo esquema sirve para encadenar herramientas y procesar muchos ficheros sin repetir los pasos a mano.

## Ficheros iniciales

En la carpeta *datos*:

* *Radia.pts*: los puntos del taquimétrico en formato TopCal (los mismos del [ejemplo 1](ejemplo1.md)).
* *puntos.csv*: los puntos de los que se quiere la cota (`nombre;x;y`), por ejemplo los de un replanteo. Uno de ellos cae fuera del modelo a propósito.
* *cotas_sobre_mdt.py*: el guion de Python.

## Proceso

1. Abra la carpeta del ejemplo con el botón **Abrir carpeta** y abra *cotas_sobre_mdt.py* con el Bloc de notas para leer el guion. Usa el módulo `mdtopx` de la ventana de guiones:
   * `mdtopx.ask_file` pide *Radia.pts*.
   * `mdtopx.open_view` lo abre en una ventana.
   * `triangulate` lo triangula.
   * `mdtopx.current_view` devuelve la ventana de la triangulación.
   * `dtm.project` calcula la cota de todos los puntos sobre su modelo; devuelve `None` para los que caen fuera.
2. Muestre la ventana de guiones: pestaña **Inicio**, grupo **Ventana**, casilla **Guion Python**. Si la ventana ya estaba visible, la casilla la oculta: vuelva a marcarla.
3. En la ventana **Guion Python**, pulse el botón **Carga un guion Python** y elija *cotas_sobre_mdt.py*, de la carpeta *datos* de su copia del ejemplo (en *Documentos\MDTopX\Ejemplos\Ejemplo10*).
4. Pulse **Ejecuta el guion Python**. El guion le pide *Radia.pts*: elíjalo en la misma carpeta *datos*. Se abren los puntos y su triangulación, y un mensaje dice cuántos puntos tienen cota y cuántos caen fuera del modelo.
5. Abra *puntos con cota.csv* (en la carpeta *datos*) con el Bloc de notas o con una hoja de cálculo y compárelo con el resultado esperado.
6. Pruebe a añadir puntos a *puntos.csv* y a ejecutar de nuevo el guion.

## Resultados esperados

En la carpeta *resultados*:

* *puntos con cota.csv*: los 10 puntos de la alineación con su cota (entre 917,8 y 929,8 m) y el punto FUERA marcado como «fuera del modelo».

En MDTopX quedan abiertas una ventana con los puntos de *Radia.pts* y otra con su triangulación.
