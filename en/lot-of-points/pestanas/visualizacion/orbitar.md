# Orbit
<!-- id: lop.navigate.orbit -->
<!-- origen: eb11fff9c269847dc18b56760dd88d5decef88be -->

**Orbit** turns the camera around a point of the cloud. Start the command with the **Orbit** button of the **Camera** group of the [Visualization tab](README.md). The **Orbit** mouse action (by default, dragging with the left button) performs the same movement and ends when you release the mouse button.

## Usage

1. Click **Orbit**. The status bar shows "Click on the point to orbit around and drag without releasing the button. Esc cancels."
2. Press the left button on a point of the cloud and do not release it. Lot Of Points marks the point.
3. Drag to turn the camera around the point.
4. Release the button. The command stays active so that you can orbit again.
5. Press `Esc` to finish.

If Lot Of Points does not locate any point next to the cursor, the status bar shows "No point has been located on which to orbit." The search radius is the **Search radius (px)** value in the title bar, 8 pixels by default.

## Keys and wheel

| Input | Effect |
|---|---|
| `W` / `S` | The camera moves forward or backward. |
| `A` / `D` | The camera moves sideways. |
| Wheel | The camera moves closer to or farther from the point under the cursor. |
| `Esc` | The command ends. |

## Settings

In [Settings](../../configuracion.md), the **Camera animations** section contains **Invert axes** and **Center the orbiting point on the screen**, and the **Mouse** section contains **Rotating speed**.
