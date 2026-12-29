# GO\_TO\_ORIGIN\_POINT
<!-- id: ir-a-punto-origen -->
<!-- origen: a36240a5165bdac05f75ea2dff144618f8347622 -->

GO_TO_ORIGIN_POINT moves the plotter to the center of the stereoscopic model.

## Parameters

None.

## Notes

Use **GO\_TO\_ORIGIN\_POINT** to move the plotter to the model origin when it is outside the model or you want to move it to that point.

## Origin point on the terrain

When you open a **Conical (Stereoscopic)** or **RPC Satellite (stereoscopic)** model that has no remembered position, Digi3D.AI uses image matching of the two images to search for a terrain point close to the model origin and, if the search finds a point, moves the cursor to the X, Y and Z coordinates of the point found. A model has no remembered position the first time you open it, or when the [Memorize parameters](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/ventana-fotogrametrica/memorizar-parametros.md) option is disabled.

* The search starts at the model origin. If the model origin lies outside either image, the search starts at the center of the area covered by both images.
* Digi3D.AI tries points at increasing distances from the starting point of the search, up to a maximum of 480 pixels measured in the left image, and discards the points where the two images do not match, for example on water or clouds.
* The search is canceled if you move the cursor, press a pedal, lock the Z or enable automatic Z.
* If Digi3D.AI does not find any point, the cursor stays at the model origin. If you close the model before the search has found a point and without moving the cursor from the model origin, Digi3D.AI does not remember the cursor position and repeats the search the next time you open the model.

If the search finds a point and the model orientation does not change after the search, the **GO\_TO\_ORIGIN\_POINT** command moves the plotter to the point found.

## Command characteristics

| Command type | Immediate command |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Go to point of origin |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [GO\_TO\_CONTROL\_POINT](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-punto-apoyo.md), [GO\_TO\_SAVED\_COORDINATE](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/i/ir-a-coordenada-grabada.md) |
| Internal name | {20CA2596-E778-4d10-9AF6-5B7EBFD70E0A} |
