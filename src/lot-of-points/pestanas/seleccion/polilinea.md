# Polilínea
<!-- id: lop.edit.polyline -->

**Polilínea** selecciona los puntos situados a menos de un radio de una línea de varios vértices. El botón está en el grupo **Herramientas de selección** de la [pestaña Selección](README.md). La herramienta no permite aislar la selección.

## Uso

1. Pulsa **Polilínea**. La barra de estado muestra las instrucciones de la herramienta.
2. Haz clic en cada vértice. La selección incluye también los puntos cercanos al tramo entre el último vértice y el cursor.
3. Haz doble clic con el botón derecho para revisar la selección. La selección en revisión no tiene en cuenta ese tramo.
4. Aplica una acción, como explica [Cómo se usa una herramienta de selección](README.md).

## Teclas y ratón

| Entrada | Efecto |
|---|---|
| Botón izquierdo | Añade un vértice. |
| `Retroceso` | Sin pausa, quita el último vértice. |
| Rueda | Cambia el radio en pasos del 15 %, entre 0,001 y 10.000 unidades de la nube, ambos incluidos. |
| `Espacio` | Pone la selección en pausa o continúa. |
| Doble clic con el botón derecho | Con dos vértices o más, pone la selección en pausa. Con menos de dos vértices, cierra la herramienta. |
| `Esc` | En pausa, descarta la selección; sin pausa, cierra la herramienta. |

El visor muestra el radio y la longitud del recorrido.
