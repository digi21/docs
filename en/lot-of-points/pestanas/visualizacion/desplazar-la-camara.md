# Move camera
<!-- id: lop.navigate.pan -->
<!-- origen: 6f7ea76ec91ff21ddef648ef704cd239c306efb7 -->

**Move camera** moves the camera by dragging a point of the cloud. Start the command with the **Move camera** button of the **Camera** group of the [Visualization tab](README.md). The **Moving the camera** mouse action (by default, dragging with the right button) performs the same movement and ends when you release the mouse button.

## Usage

1. Click **Move camera**. The status bar shows "Click on a point of the cloud and drag it without releasing the button. Esc cancels."
2. Press the left button on a point of the cloud and do not release it.
3. Drag. The camera moves so that the point follows the cursor.
4. Release the button. The command stays active.
5. Press `Esc` to finish.

If Lot Of Points does not locate any point next to the cursor, the status bar shows "No point has been located to start the displacement." and dragging does not move the camera.

## Keys and wheel

| Input | Effect |
|---|---|
| `W` / `S` | The camera moves forward or backward. |
| `A` / `D` | The camera moves sideways. |
| Wheel | The camera moves closer to or farther from the point under the cursor. |
| `Esc` | The command ends. |

The **Camera animations** section of [Settings](../../configuracion.md) contains the **Invert axes** option of this command.
