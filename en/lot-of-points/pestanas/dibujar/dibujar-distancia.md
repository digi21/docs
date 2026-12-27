# Draw distance
<!-- id: lop.measure.distance -->
<!-- origen: cff18caa6a7f8530ca8766cf2e3fbd3c070fad14 -->

**Draw distance** measures the distance between two points of the cloud. The button is in the **Measures** group of the [Drawing tab](README.md) and is enabled if a measurement table is selected.

## Usage

1. Click **Draw distance**. The status bar shows "Click on the first point. Esc cancels."
2. Click the first point. Lot Of Points shows the preview of the measurement up to the cursor.
3. Click the second point.

Lot Of Points saves the measurement in the `lop_dimensions` table and the command ends. The measurement contains the three-dimensional (3D) distance, the horizontal distance and the height difference.

## Keys and mouse

| Input | Effect |
|---|---|
| `Backspace` | Removes the first point. |
| `Esc` | Cancels the measurement and ends the command. |

You can use [snap](../visualizacion/tentativo.md) to adjust each point.
