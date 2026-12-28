# Pestaña Dibujar
<!-- id: lop.tab.draw -->

La pestaña **Dibujar** mide sobre la nube y dibuja puntos y líneas en las capas.

## Antes de medir o dibujar

1. Crea un grupo de capas en el panel **Capas** con **Nueva capa a partir de un esquema** si no hay ninguno.
2. Selecciona en el panel **Capas** la tabla en la que quieres guardar las medidas o las geometrías: una tabla de medidas para medir, una tabla de puntos para dibujar puntos o una tabla de líneas o de polígonos para dibujar líneas.

Si al grupo de capas seleccionado le falta una tabla de medidas, añade las tablas con la [pestaña Tablas de medidas](../tablas-de-medidas/README.md).

## Grupo Medidas

Los botones de este grupo están habilitados si hay seleccionada una tabla de medidas (`lop_dimensions`, `lop_angles` o `lop_azimuths`).

| Botón | Qué mide |
|---|---|
| [**Dibujar distancia**](dibujar-distancia.md) | La distancia entre dos puntos. |
| [**Dibujar altura**](dibujar-altura.md) | La altura de un punto sobre el suelo. |
| [**Dibujar azimuth**](dibujar-azimuth.md) | El azimut de la línea entre dos puntos. |
| [**Dibujar ángulo**](dibujar-angulo.md) | El ángulo formado por tres puntos. |

Cada medida se guarda en la tabla de su tipo del grupo de la tabla seleccionada: las distancias y las alturas en `lop_dimensions`, los ángulos en `lop_angles` y los azimuts en `lop_azimuths`. Con la licencia `lop.gis` y un grupo guardado en un GeoPackage (fichero `.gpkg` de datos geográficos), Lot Of Points escribe la medida en el fichero; en otro caso, la medida queda solo en memoria. Sin la licencia, si el GeoPackage no contiene la tabla del tipo de la medida, Lot Of Points muestra un error y no guarda la medida.

El botón de la esquina del grupo muestra estos controles:

| Control | Predeterminado | Qué hace |
|---|---|---|
| **Tamaño del texto (px)** | 20 | Altura mínima del texto de las medidas, en píxeles. |
| **Etiquetas** | **Distancia 3D** (en tres dimensiones), **Distancia en planta** y **Desnivel** activadas; **Coordenadas** desactivada | Elige los datos que muestran las etiquetas de las distancias y las alturas. |

## Grupo Geometrías

| Botón | Cuándo está habilitado |
|---|---|
| [**Punto**](punto.md) | Con una tabla de puntos seleccionada. |
| [**Línea**](linea.md) | Con una tabla de líneas o de polígonos seleccionada. |

Lot Of Points guarda la geometría en la tabla seleccionada con los valores del panel **Atributos a digitalizar**. El panel se abre al activar una herramienta de dibujo, salvo que desactives esa opción en [Configuración](../../configuracion.md).

## Barra de título

| Control | Qué hace |
|---|---|
| **Radio de búsqueda (px)** | Radio en píxeles, 8 de forma predeterminada, con el que los comandos buscan un punto junto al cursor. |
| **Deshacer** | Revierte el último cambio, también el dibujo de una geometría. |
| **Rehacer** | Vuelve a aplicar el último cambio deshecho. |
| **Historial** | Muestra los cambios registrados. |

El botón **Identificar** del panel **Geometría seleccionada** inicia el comando [Identificar](identificar.md).
