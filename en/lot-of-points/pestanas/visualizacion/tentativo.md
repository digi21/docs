# Snap
<!-- id: lop.navigate.snap -->
<!-- origen: 810f5e40a5e8d8134ede36e76bf40c1e43ad599b -->

**Snap** lets you check and adjust a point of the cloud before handing it to another command that asks for a point, such as a [measurement](../dibujar/README.md) or a map. Snap has no button. Run snap with the **Snap** mouse action assigned in [Settings](../../configuracion.md), from the command box or with a keyboard shortcut.

If no active command asks for a point, snap ends without doing anything.

## Usage

1. Start a command that asks for a point.
2. Run snap and press on a point of the cloud. Lot Of Points marks the point and shows the preview in the command. The status bar shows "Left button confirm, middle button orbit, right button cancel".
3. Drag with the middle button to orbit around the point and check the position of the point.
4. Click with the left button to hand the point to the command, or with the right button to discard the point.

The `Esc` key ends snap without handing over the point. If there is no point next to the cursor, the status bar shows "No point has been located on which to orbit."
