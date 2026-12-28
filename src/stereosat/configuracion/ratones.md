# Ratones
<!-- id: stereosat.config.ratones -->

La sección «Ratones» asigna una función a cada ratón o trackball (ratón de bola) conectado. Un segundo
dispositivo puede controlar la altura del cursor, el punto del terreno de la marca central, mientras el
principal mueve la imagen. Con un solo ratón, la función «Ratón XYZ» cambia la altura con la rueda. La
función se aplica mientras está activado [«Mover la imagen con el ratón»](../pestana-inicio/raton.md); la
rueda de un ratón XYZ cambia la altura también sin activar ese modo.

## Asignar una función

1. Elige el dispositivo en «Ratón».
2. Elige su función en «Función».

| Función | Qué hace el dispositivo |
|---|---|
| «Ratón XY: mueve el cursor» (por defecto) | Desplaza la imagen; la rueda cambia el zoom |
| «Ratón XYZ: mueve el cursor y la rueda cambia su altura» | Desplaza la imagen; la rueda sube y baja el cursor |
| «Ratón de Z: el movimiento horizontal cambia la altura del cursor» | Su movimiento horizontal sube y baja el cursor |
| «Ratón de Z: el movimiento vertical cambia la altura del cursor» | Su movimiento vertical sube y baja el cursor |

Un ratón de Z no desplaza la imagen. Un dispositivo que no está conectado aparece como «(no conectado)».

## Cambiar el zoom con un ratón XYZ

Al elegir «Ratón XYZ», un aviso debajo de «Función» recuerda que la rueda ya no cambia el zoom. Para
cambiarlo:

- Pulsa «Ampliar» o «Reducir» en el grupo [«Zoom»](../pestana-inicio/zoom.md).
- Pulsa Av Pág para ampliar o Re Pág para reducir. Puedes cambiar estas teclas en
  [«Atajos de teclado»](atajos.md); el aviso muestra las que están asignadas.
- Mantén pulsada Mayús y gira la rueda.

## Pasos de altura por recuento

«Pasos de altura por recuento» está habilitado para un ratón de Z. Indica cuánto cambia la altura con cada
recuento del sensor del ratón (la unidad de movimiento que envía el dispositivo), en pasos. Un paso es el
cambio de altura de una muesca de la rueda. Admite de -100 a 100, ambos incluidos; el valor por defecto es 1.
Un valor negativo invierte el sentido.

## Rueda

| Situación | Rueda | Mayús + rueda |
|---|---|---|
| Ratón XY, con un par | Zoom | Altura del cursor |
| Ratón XYZ o ratón de Z, con un par | Altura del cursor | Zoom |
| Sin un par | Zoom | Zoom |

Sin capturar el ratón, StereoSat no distingue qué ratón gira la rueda: si uno de los ratones conectados es
un ratón XYZ, la rueda de cualquiera de ellos cambia la altura.

El factor «Velocidad en Z» de [«Ajustes de velocidad»](../pestana-inicio/raton.md) multiplica el cambio de
altura.

## Mostrar el mensaje de captura del ratón

«Mostrar el mensaje de captura del ratón», activado por defecto, muestra sobre la imagen cómo terminar la
captura y cómo liberar el ratón temporalmente con Ctrl.
