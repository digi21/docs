# Ir a coordenadas
<!-- id: lop.view.go-to-coordinates -->

**Ir a coordenadas** mueve la cámara para mirar el punto de unas coordenadas del documento y marca ese punto con una cruz. El botón está en el grupo **Cámara** de la [pestaña Visualización](README.md) y necesita una nube abierta.

## Uso

1. Pulsa **Ir a coordenadas**.
2. Escribe las coordenadas `X Y` o `X Y Z`, separadas por espacios, tabuladores, saltos de línea, comas o punto y coma. Usa el punto como separador decimal.
3. Pulsa **Aceptar**.

Si omites la `Z`, Lot Of Points usa la `Z` de un punto de referencia de la primera nube o, si no hay punto de referencia, la `Z` central del documento. La cámara queda a la distancia configurada en **Distancia al punto seleccionado a la que situar la cámara** (10 unidades de la nube de forma predeterminada).

El comando continúa activo mientras la cruz está visible. La barra de estado muestra las coordenadas del punto y el aviso «Pulse Esc para quitar la cruz.». Pulsa `Esc` para quitar la cruz y terminar. El botón **Cancelar** del cuadro termina el comando.

Si el texto no contiene 2 o 3 números, el cuadro muestra «Se esperaban 2 o 3 números (X Y Z) y se han encontrado» seguido de la cantidad de números del texto.

## Ficheros de puntos

El botón **Abrir archivo de puntos...** carga un fichero de texto `.txt` o `.csv` con un punto por línea, con el formato `nombre x y z [descripción]`. Los separadores son el espacio, el tabulador, la coma, el punto y coma y el signo igual. Selecciona una fila para copiar las coordenadas del punto al cuadro. Lot Of Points recuerda el fichero entre ejecuciones y lo vuelve a leer.
