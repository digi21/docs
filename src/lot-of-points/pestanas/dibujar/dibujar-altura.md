# Dibujar altura
<!-- id: lop.measure.height -->

**Dibujar altura** mide la altura de un punto sobre el punto más bajo que hay debajo. El botón está en el grupo **Medidas** de la [pestaña Dibujar](README.md) y está habilitado si hay seleccionada una tabla de medidas.

## Uso

1. Pulsa **Dibujar altura**. La barra de estado muestra «Mueve el cursor y haz clic para aceptar la medida. Esc cancela. Rueda: radio de búsqueda», seguido del radio.
2. Mueve el cursor sobre un punto elevado, por ejemplo un tejado. Lot Of Points muestra la vista previa de la altura.
3. Haz clic para aceptar la medida.

Lot Of Points busca el punto más bajo dentro de un cilindro vertical situado bajo el punto elegido, a partir de 0,20 unidades de la nube por debajo. La medida conserva la posición horizontal del punto elegido. La medida se guarda en la tabla `lop_dimensions` y el comando termina.

Si no hay suelo bajo el punto, la barra de estado muestra «No hay suelo bajo ese punto. Prueba a agrandar el radio de busqueda con la rueda» y el clic no acepta la medida.

## Teclas y ratón

| Entrada | Efecto |
|---|---|
| Rueda | Cambia el radio del cilindro de búsqueda en pasos del 10 %, entre 0,05 y 25 unidades de la nube, ambos incluidos. El valor inicial es 0,5 y Lot Of Points guarda el último radio. |
| `Esc` | Cancela la medida y termina el comando. |

Mientras el comando está activo, la rueda no acerca ni aleja la cámara.
