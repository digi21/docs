# LOCK_Z
<!-- id: bloquea-z -->
<!-- origen: 5515ebbe72ac14b1a57e0a7195ab3be7de735a0b -->

LOCK_Z locks the photogrammetric window's _Z_ coordinate at its exact value when the command runs, so it stays unchanged as you move.

Unlike [FIXZ](/digi3d-ai/referencia/ventana-de-dibujo/variables/f/fijaz.md) in the drawing window, which locks _Z_ to the nearest multiple of the contour interval, **LOCK_Z** keeps your exact _Z_ coordinate. The photogrammetric window does not handle contours or contour intervals.

The command toggles the lock: running it while _Z_ is locked unlocks the coordinate so it can change again.

## Parameters

None.

## Command characteristics

| Command type | Conmutador |
| :--- | :--- |
| Repeats automatically | No |
| Menu option | Photogrammetric window/Block Z |
| Toolbar | _This command has no associated toolbar button_ |
| Extension | Digi3D.CommonCommands.dll |
| Implementation | Native |
| Related variables | No related variables |
| Related commands | [AUTO\_Z](/digi3d-ai/referencia/ventana-fotogrametrica/ordenes/z/z-automatica.md), which does not change Z while it is locked |
