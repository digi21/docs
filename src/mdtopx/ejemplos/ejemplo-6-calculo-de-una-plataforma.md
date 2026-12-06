# Ejemplo 6: Cálculo de una plataforma con sus taludes
<!-- id: ejemplo-6-calculo-de-una-plataforma -->

[Ejemplos](/mdtopx/ejemplos/)

Este ejemplo se abre desde el botón **?**, opción **Ejemplos**. En el cuadro de los ejemplos, el botón **Abrir datos iniciales** abre el terreno de la carpeta *datos*. Este ejemplo no trae resultados para comparar: los obtiene usted al seguir el proceso.

* Categoría: Obra civil.
* Nivel: Intermedio.
* Duración: 10 minutos.

## Objetivo

Proyectar una plataforma (explanación) sobre el modelo digital del terreno, con taludes y bermas, y cubicar el movimiento de tierras.

## Ficheros iniciales

En la carpeta *datos*:

* *Terreno original.MDT*: el modelo digital del terreno original.
* *limite explanacion.bin*: el límite de la plataforma, en formato BIN de Digi.

## Proceso

1. Abra el terreno con el botón **Abrir datos iniciales**.
2. Calcule la plataforma: pestaña **Herramientas MDT**, grupo **Productos civil**, botón **Plataformas**. Indique como fichero de la plataforma *limite explanacion.bin*, de la carpeta *datos*, y que es el límite de la plataforma. Vea [Plataformas](../herramientas-mdt/plataformas.md).
3. En el mismo cuadro, ponga talud 1-2 en desmonte y en terraplén, con una berma cada 4 metros de medio metro de ancho en los dos, y active la cubicación.

   ![cuadro de diálogo Plataformas](../../images/image-180.png)

## Resultados esperados

* *Plataforma de Terreno original*: el modelo digital con la plataforma y sus taludes.

  ![plataforma de Terreno original](../../images/image-181.png)

* *Cubicación de Plataforma de Terreno original*: la comparación con el terreno original (desmonte y terraplén).

  ![cubicación de la plataforma](../../images/image-182.png)
