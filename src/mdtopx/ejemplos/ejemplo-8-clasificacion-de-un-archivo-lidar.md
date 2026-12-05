# Ejemplo 8: Clasificar vegetación y edificios en un archivo LiDAR
<!-- id: ejemplo-8-clasificacion-de-un-archivo-lidar -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre la nube de la carpeta *datos*. Este ejemplo no trae resultados para comparar: la nube clasificada la obtiene usted al seguir el proceso.

* Categoría: LiDAR.
* Nivel: Intermedio.
* Duración: 10 minutos.

## Objetivo

Clasificar los puntos de un vuelo LiDAR: primero el suelo, luego los puntos elevados como vegetación y, entre ellos, los que forman superficies planas como edificios.

## Ficheros iniciales

En la carpeta *datos*:

* *instituto.LAS*: la nube de puntos LiDAR.
* *ejemplo.LAS*: otra nube para practicar. Ábrala desde **Abrir carpeta**.

## Proceso

1. Abra el dato inicial con el botón **Abrir datos iniciales**.
2. Clasifique el suelo: pestaña **Clasificar LiDAR**, botón **Solo suelo**. La búsqueda de superficies planas mide la altura de las cubiertas sobre estos puntos. Vea [Solo suelo](../modulo-laser/buscar-puntos/solo-suelo.md).
3. Busque los puntos elevados: pestaña **Clasificar LiDAR**, botón **Elevados**. Sin filtro, ponga 3 metros de altura mínima de elevación y **Vegetación** como tipología destino. Vea [Buscar puntos elevados](../modulo-laser/buscar-puntos/buscar-puntos-elevados.md).
4. Busque las cubiertas: pestaña **Clasificar LiDAR**, botón **Superficies planas**. Elija **Vegetación** como tipología origen y **Edificio** como destino, con 100 m² de área mínima y 30° de pendiente máxima. Vea [Buscar puntos en superficies planas](../modulo-laser/buscar-puntos/buscar-puntos-en-superficies-planas.md).
5. Revise el resultado coloreando la nube por clasificación.

## Resultados esperados

* La nube clasificada: suelo, vegetación (los puntos elevados que no forman superficies planas) y edificios (las cubiertas).
