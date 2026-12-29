# GO\_TO\_SAVED\_COORDINATE
<!-- id: ir-a-coordenada-grabada -->
<!-- origen: 9923a959356e3335d3863dea3d1adb23f8ef47a1 -->

GO_TO_SAVED_COORDINATE moves the cursor of the photogrammetric window to the terrain coordinate saved with the [SAVE\_COORDINATE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-coordenada.md) command.

## Parameters

None.

## Notes

The command moves the cursor to the saved coordinate from any position, without recording any point in the active command, and beeps. If the [animated pan](https://www.digi21.net/Ayuda/p/duracion-minima-del-desplazamiento-animado) is enabled, the photogrammetric window animates the pan.

The final Z coordinate of the cursor can differ from the saved Z if [automatic Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/z/z-automatica.md) is enabled, if the [Z is locked](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/b/bloquea-z.md) or if the [digital terrain models modify the Z](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/m/mdt-mueve-digi3d.md) of the cursor.

For example, on a very large image pair you can save the cursor position before going to look at another area and then return to that position without zooming out.

The command has no menu option or button. You can assign the command to a key with the [KEY](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/tecla.md) command.

## Warnings

In these cases, the command shows the **Go to saved coordinate** balloon:

| Case | Warning | Effect |
| :--- | :--- | :--- |
| There is no saved coordinate | **There is no saved coordinate. Run SAVE\_COORDINATE before running GO\_TO\_SAVED\_COORDINATE.** | The command does not move the cursor and plays the error sound |
| The coordinate system description of the loaded model does not match that of the model in which the coordinate was saved | **The coordinate system description of the loaded model does not match that of the model in which the coordinate was saved. Check that the cursor is at the saved point.** | The command moves the cursor and beeps |

Two models with the same coordinate system can have different descriptions: for example, a pair of conical images whose absolute orientation specifies the coordinate system and a single conical image of the same project. If both models use the same coordinate system, the cursor is at the saved X and Y coordinates. If the two models are in different coordinate systems, for example in two Universal Transverse Mercator (UTM) zones, the cursor is at another terrain point, because the command does not transform the coordinate.

If the photogrammetric window has no model loaded, the command plays the error sound without showing any balloon.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [SAVE\_COORDINATE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/g/grabar-coordenada.md), [GO\_TO\_ORIGIN\_POINT](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-origen.md) |
| Internal name | {E4C96F28-3D17-4B8A-B0F1-7A52D8E6190C} |
