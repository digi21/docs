# SAVE\_COORDINATE
<!-- id: grabar-coordenada -->
<!-- origen: 40d4fa7bd87b021e3901a45312e065a65763ee9b -->

SAVE_COORDINATE saves the X, Y and Z terrain coordinates at which the cursor of the photogrammetric window is located.

## Parameters

None.

## Notes

When you run the command, Digi3D.AI saves the coordinate, shows the **Save coordinate** balloon with the X, Y and Z values, and beeps. If the photogrammetric window has no model loaded, the command plays the error sound and saves nothing.

Digi3D.AI keeps a single saved coordinate for all photogrammetric windows: if the photogrammetric window has a model loaded, each run of SAVE\_COORDINATE replaces the previously saved coordinate. The saved coordinate is kept when you load another model and is lost when you close Digi3D.AI. The [GO\_TO\_SAVED\_COORDINATE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) command moves the cursor to the saved coordinate.

For example, on a very large image pair you can save the cursor position before going to look at another area and then return to that position without zooming out.

The command has no menu option or button. You can assign the command to a key with the [KEY](/digi3d-ai/referencia/ventana-de-dibujo/ordenes/t/tecla.md) command.

## Command characteristics

| Command type | [Immediate command](/digi3d-ai/referencia/ordenes/ordenes-no-interactivas.md) |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | _This command has no associated menu option_ |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [GO\_TO\_SAVED\_COORDINATE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) |
| Internal name | {0B7E5A1D-6C42-4F39-8A5E-91D3C2F4B760} |
