# Box
<!-- id: lop.edit.box -->
<!-- origen: 99bfe9fc11c4ace491caaa28f7768ca4fdb27f45 -->

**Box** selects the points inside a box with any orientation. The button is in the **Selection tools** group of the [Selection tab](README.md).

## Usage

1. Click **Box**.
2. Click the start of the long side of the box.
3. Click the end of the long side.
4. Click to set the width. Only the distance at right angles to the long side counts.
5. Move the mouse to give the box thickness, perpendicular to the plane of the three points, and click to review the selection.
6. Adjust the faces if needed and apply an action, as explained in [How to use a selection tool](README.md).

The status bar states at each moment which point the tool asks for. The viewer shows the sides of the box and the margin.

## Keys and mouse

| Input | Effect |
|---|---|
| Wheel | Changes the margin in 15 % steps, between 0.001 and 100 cloud units, both inclusive. |
| `Shift` and wheel | While paused, moves the face of the box pointed at by the cursor. |
| `Backspace` | Without a pause, removes the last marked point and cancels the face adjustments. |
| `Space` | Pauses or continues the selection. |
| Double-click with the right button | With no point marked, closes the tool. With points marked, pauses the selection so you can move the view. |
| Drag an arrow | While paused, moves the corresponding face. |
| `Esc` | While dragging an arrow, cancels the drag. While paused, discards the selection; without a pause, closes the tool. |
