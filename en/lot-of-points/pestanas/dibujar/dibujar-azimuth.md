# Draw azimuth
<!-- id: lop.measure.azimuth -->
<!-- origen: 85606b6451aeff80237d325103360eae1679e22f -->

**Draw azimuth** measures the azimuth of the line from a first point to a second point: the horizontal angle from north (the positive direction of the Y axis) to the line, clockwise. The button is in the **Measures** group of the [Drawing tab](README.md) and is enabled if a measurement table is selected.

## Usage

1. Click **Draw azimuth**. The status bar shows "Click on the first point. Esc cancels."
2. Click the origin point.
3. Click the end point.

Lot Of Points saves the measurement in the `lop_azimuths` table and the command ends.

## Keys and mouse

| Input | Effect |
|---|---|
| `Backspace` | Removes the origin point. |
| `Esc` | Cancels the measurement and ends the command. |
