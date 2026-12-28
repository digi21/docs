# COMBINACION\_DE\_BANDAS
<!-- id: combinacion-de-bandas -->

Cambia la combinación de bandas que se dibuja en las imágenes de la ventana fotogramétrica. Las combinaciones son las de la sección [Bandas](/digi3d-ai/referencia/paneles/propiedades-de-visualizacion.md#bandas) del panel **Propiedades de visualización**.

## Parámetros

| Número de parámetro | Descripción | Opcional |
| :--- | :--- | :--- |
| 1 | Número de la combinación: un único dígito del 1 al 5, que puede tener espacios o tabuladores delante y detrás | Sí |

| Valor | Combinación |
| :--- | :--- |
| `1` | Color natural |
| `2` | Falso color infrarrojo |
| `3` | Agua y costa |
| `4` | Una banda en grises |
| `5` | Personalizada |

Sin parámetro, la orden selecciona la combinación disponible siguiente, en el orden de la tabla, a la que dibuja la imagen izquierda y, después de la última, vuelve a la primera. Las combinaciones disponibles son las que ofrece la lista **Combinación** del panel con **Ambas imágenes**. La orden salta las combinaciones que no se pueden dibujar en las dos imágenes y las que dibujan las mismas bandas que la actual. También salta **Personalizada** si no has elegido antes sus bandas en el panel de la misma ventana fotogramétrica, o si esas bandas no se pueden dibujar en las dos imágenes. Si ninguna combinación cambia las bandas dibujadas, la orden selecciona **Una banda en grises** con una banda que cambie las bandas dibujadas en alguna de las dos imágenes. Por ejemplo, si Digi3D.AI dibuja la primera banda de una imagen de dos bandas, la orden selecciona la segunda banda. `COMBINACION_DE_BANDAS=`, sin nada detrás, equivale a ejecutar la orden sin parámetro.

La orden aplica la combinación a las dos imágenes de la ventana fotogramétrica que la recibe, con independencia del valor de **Imágenes a las que aplicar el cambio**, y actualiza la sección **Bandas** del panel. No necesita que el panel esté abierto.

La ventana fotogramétrica recuerda, hasta que se cierra, las últimas bandas que has elegido en las listas **Banda**, **Rojo**, **Verde** y **Azul** del panel para **Una banda en grises** y para **Personalizada**. Al aplicar una de esas dos combinaciones, con parámetro o sin él, la orden usa las bandas recordadas para esa combinación si se pueden dibujar en las dos imágenes. En otro caso, elige las bandas así:

* Con `4`, la banda que la imagen izquierda dibuja en el canal rojo. Si esa banda no se puede dibujar en las dos imágenes, o si es la que ya se dibuja en gris con otra combinación, la primera banda de la imagen izquierda que se puede dibujar en las dos y que cambia las bandas dibujadas en alguna de ellas.
* Con `5`, las bandas que la imagen izquierda dibuja en los canales rojo, verde y azul. Si esas bandas no se pueden dibujar en las dos imágenes, o si la imagen izquierda se dibuja con **Una banda en grises**, las del color natural de la imagen izquierda.

Si un canal dibuja la banda de transparencia, la orden usa en ese canal la primera banda que no es de transparencia. Para elegir otras bandas, usa el [panel](/digi3d-ai/referencia/paneles/propiedades-de-visualizacion.md#combinaciones).

### Ejemplo

`COMBINACION_DE_BANDAS=2`

## Avisos

En estos casos, la orden no cambia el dibujo, muestra el globo **Combinación de bandas** y suena la música de error:

| Caso | Aviso |
| :--- | :--- |
| Alguna imagen no tiene al menos dos bandas que elegir o el sensor dibuja sus propios datos | **Las imágenes no tienen al menos dos bandas que elegir, o el sensor dibuja sus propios datos.** |
| La combinación pedida no se puede dibujar en las dos imágenes | **La combinación «nombre» no está disponible en estas imágenes.** |
| El parámetro, sin los espacios y tabuladores iniciales y finales, no es un único dígito del 1 al 5 | **El parámetro debe ser un único dígito del 1 al 5: 1 color natural, 2 falso color infrarrojo, 3 agua y costa, 4 una banda en grises, 5 personalizada.** |

## Características de la orden

| Tipo de orden | [Orden inmediata](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repite automáticamente | No |
| Opción del menú donde aparece la orden | _Esta orden no tiene asociada ninguna opción de menú_ |
| Barra de herramientas en la que aparece la orden | _Esta orden no tiene asociado ningún botón en ninguna barra de herramientas_ |
| Extensión | Digi3D.CommonCommands.dll |
| Implementación | Nativa |
| Variables relacionadas | No tiene variables relacionadas |
| Nombre interno | {6500DF26-742B-431C-80CF-472018984E24} |
