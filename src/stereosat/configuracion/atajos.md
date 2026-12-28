# Atajos de teclado
<!-- id: stereosat.config.atajos -->

La sección «Atajos de teclado» asigna teclas a los comandos. Un atajo puede ser una combinación, como
Ctrl+K, o dos combinaciones seguidas, como Ctrl+K y después Ctrl+L. Los atajos por defecto están en la tabla
del [cuadro de comandos](../cuadro-de-comandos.md).

![Sección «Atajos de teclado» con los campos para asignar una combinación y la tabla de comandos](../../images/stereosat-atajos.png)

La tabla muestra «Comando», «Nombre del comando», «Atajo», «Por defecto» y «Nota». La nota indica si el atajo
por defecto no se aplica porque entra en conflicto con otro atajo. «Buscar por comando, nombre del comando o teclas»
filtra la tabla.

## Asignar un atajo

1. Haz clic en la casilla «Combinación» y pulsa las teclas. Para un atajo de dos pasos, pulsa a continuación
   la segunda combinación.
2. Elige el comando en «Comando».
3. Pulsa «Asignar».
4. Si las teclas ya pertenecen a otro comando, confirma en «¿Sustituir el atajo?» con «Sustituir».

El botón «Borrar la combinación» vacía la casilla.

## Botones de cada fila

| Botón | Acción |
|---|---|
| «Seleccionar este comando para capturar un atajo» | Lleva el comando al campo «Comando» |
| «Quitar este atajo» | Deja el comando sin ese atajo |
| «Restablecer los atajos de este comando a su atajo por defecto» | Recupera el atajo por defecto |

Los cambios se aplican sin reiniciar StereoSat.

## Teclas especiales

- F1 es el atajo por defecto del comando `help`, que abre la ayuda. Puedes asignar otro atajo al comando `help` o quitar el atajo de ese comando.
- Esc sin Ctrl ni Alt no puede ser el segundo paso de un atajo, porque cancela la espera del segundo paso.
- El primer paso de un atajo de dos pasos no puede ser a la vez un atajo de un paso.
- Sin Ctrl ni Alt, algunas teclas las usa el ribbon para moverse por él con el teclado. Si las asignas, el
  ribbon deja de recibirlas.

Los atajos no actúan mientras escribes en una caja de texto o hay un cuadro o un menú abierto. El atajo de
`help` sí actúa en esos casos si es una tecla de función (F1 a F24) o una combinación con Ctrl o Alt que no se
use para editar texto. Las combinaciones usadas para editar texto, como Ctrl+C, quedan excluidas.
