# Dibujar distancia
<!-- id: lop.measure.distance -->

**Dibujar distancia** mide la distancia entre dos puntos de la nube. El botón está en el grupo **Medidas** de la [pestaña Dibujar](README.md) y está habilitado si hay seleccionada una tabla de medidas.

## Uso

1. Pulsa **Dibujar distancia**. La barra de estado muestra «Haz clic en el primer punto. Esc cancela.»
2. Haz clic en el primer punto. Lot Of Points muestra la vista previa de la medida hasta el cursor.
3. Haz clic en el segundo punto.

Lot Of Points guarda la medida en la tabla `lop_dimensions` y el comando termina. La medida contiene la distancia en tres dimensiones (3D), la distancia en planta y el desnivel.

## Teclas y ratón

| Entrada | Efecto |
|---|---|
| `Retroceso` | Quita el primer punto. |
| `Esc` | Cancela la medida y termina el comando. |

Puedes usar el [tentativo](../visualizacion/tentativo.md) para ajustar cada punto.
