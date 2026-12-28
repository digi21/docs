# Polyline
<!-- id: lop.edit.polyline -->
<!-- origen: 612bc7ec1f99d1d50194e5ea83af7ef409af92ac -->

**Polyline** selects the points closer than a radius to a line with several vertices. The button is in the **Selection tools** group of the [Selection tab](README.md). The tool does not allow isolating the selection.

## Usage

1. Click **Polyline**. The status bar shows the instructions of the tool.
2. Click each vertex. The selection also includes the points close to the segment between the last vertex and the cursor.
3. Double-click with the right button to review the selection. The selection under review does not take that segment into account.
4. Apply an action, as explained in [How to use a selection tool](README.md).

## Keys and mouse

| Input | Effect |
|---|---|
| Left button | Adds a vertex. |
| `Backspace` | Without a pause, removes the last vertex. |
| Wheel | Changes the radius in 15 % steps, between 0.001 and 10,000 cloud units, both inclusive. |
| `Space` | Pauses or continues the selection. |
| Double-click with the right button | With two or more vertices, pauses the selection. With fewer than two vertices, closes the tool. |
| `Esc` | While paused, discards the selection; without a pause, closes the tool. |

The viewer shows the radius and the length of the path.
