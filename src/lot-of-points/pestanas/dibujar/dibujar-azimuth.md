# Dibujar azimuth
<!-- id: lop.measure.azimuth -->

**Dibujar azimuth** mide el azimut de la línea que va de un primer punto a un segundo punto: el ángulo horizontal desde el norte (el sentido positivo del eje Y) hasta la línea, en sentido horario. El botón está en el grupo **Medidas** de la [pestaña Dibujar](README.md) y está habilitado si hay seleccionada una tabla de medidas.

## Uso

1. Pulsa **Dibujar azimuth**. La barra de estado muestra «Haz clic en el primer punto. Esc cancela.»
2. Haz clic en el punto de origen.
3. Haz clic en el punto final.

Lot Of Points guarda la medida en la tabla `lop_azimuths` y el comando termina.

## Teclas y ratón

| Entrada | Efecto |
|---|---|
| `Retroceso` | Quita el punto de origen. |
| `Esc` | Cancela la medida y termina el comando. |
