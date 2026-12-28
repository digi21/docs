# Tareas en segundo plano
<!-- id: stereosat.panel.background-tasks -->

El panel «Tareas en segundo plano», debajo de la imagen, muestra los trabajos largos que StereoSat ejecuta
mientras sigues usando el programa:

- la conversión de imágenes JPEG 2000 y productos DIMAP (formato de entrega de imágenes de satélite) a COG
  (Cloud Optimized GeoTIFF);
- la descarga de la malla del geoide EGM2008 (la diferencia entre alturas elipsoidales y alturas sobre el
  geoide);
- los cálculos de las extensiones: MDS (modelo digital de superficies), nube de puntos y ortofoto.

![Panel «Tareas en segundo plano» con una tarea finalizada, una con error y otra en curso](../images/stereosat-tareas.png)

Sin tareas, el panel muestra «No hay tareas en segundo plano». El panel pide atención cuando empieza una
tarea.

## Elementos de una fila

Cada tarea tiene un nombre, un estado, una barra de progreso y un botón.

| Estado | Significado |
|---|---|
| Texto de la fase en curso, por ejemplo «Escribiendo el COG» | La tarea sigue en marcha |
| «Cancelando…» | Has pulsado el botón de cancelar |
| «Tarea finalizada» | La tarea ha finalizado sin errores |
| «Cancelada» | La tarea se ha cancelado |
| «Error: …» | La tarea ha fallado; el texto indica el motivo |

## Cancelar o quitar una tarea

1. Pulsa el botón «Cancelar» de una tarea en curso para detenerla. StereoSat borra los ficheros
   temporales.
2. Pulsa el botón «Quitar» de una tarea terminada para eliminar su fila.
3. Pulsa «Quitar las tareas terminadas» para eliminar todas las filas que no están en curso.

StereoSat no quita ninguna fila automáticamente. Una solicitud de cancelación recibida mientras la tarea escribe
los ficheros de destino puede no interrumpir la escritura; en ese caso, la tarea finaliza y escribe los
ficheros de destino.

## Cerrar StereoSat con tareas en curso

StereoSat muestra el cuadro «¿Cerrar StereoSat?» con el número de tareas en curso.

1. Pulsa «No cerrar StereoSat» para seguir trabajando. Es la opción predeterminada.
2. Pulsa «Cancelar las tareas y cerrar» para detenerlas. StereoSat espera hasta 30 segundos a que terminen
   y muestra «Cancelando las tareas en segundo plano antes de cerrar StereoSat…».
