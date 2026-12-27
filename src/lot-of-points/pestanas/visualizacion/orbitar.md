# Orbitar
<!-- id: lop.navigate.orbit -->

**Orbitar** gira la cámara alrededor de un punto de la nube. Inicia el comando con el botón **Orbitar** del grupo **Cámara** de la [pestaña Visualización](README.md). La acción del ratón **Orbitar** (de forma predeterminada, arrastrar con el botón izquierdo) hace el mismo movimiento y termina al soltar el botón del ratón.

## Uso

1. Pulsa **Orbitar**. La barra de estado muestra «Haz clic en el punto alrededor del que orbitar y arrastra sin soltar el botón. Esc cancela.»
2. Pulsa el botón izquierdo sobre un punto de la nube y no lo sueltes. Lot Of Points marca el punto.
3. Arrastra para girar la cámara alrededor del punto.
4. Suelta el botón. El comando continúa activo para volver a orbitar.
5. Pulsa `Esc` para terminar.

Si Lot Of Points no localiza ningún punto junto al cursor, la barra de estado muestra «No se ha localizado ningún punto sobre el que orbitar». El radio de la búsqueda es el valor **Radio de búsqueda (px)** de la barra de título, 8 píxeles de forma predeterminada.

## Teclas y rueda

| Entrada | Efecto |
|---|---|
| `W` / `S` | La cámara avanza o retrocede. |
| `A` / `D` | La cámara se desplaza hacia los lados. |
| Rueda | La cámara se acerca o se aleja respecto al punto situado bajo el cursor. |
| `Esc` | El comando termina. |

## Ajustes

En [Configuración](../../configuracion.md), la sección **Animaciones de cámara** contiene **Invertir ejes** y **Centrar en pantalla el punto sobre el que se orbita**, y la sección **Ratón** contiene **Velocidad de rotación**.
