# Draw height
<!-- id: lop.measure.height -->
<!-- origen: 45f7833b5839e93535ad68720179df695c110d8e -->

**Draw height** measures the height of a point above the lowest point below it. The button is in the **Measures** group of the [Drawing tab](README.md) and is enabled if a measurement table is selected.

## Usage

1. Click **Draw height**. The status bar shows "Move the cursor and click to accept the measurement. Esc cancels. Wheel: search radius", followed by the radius.
2. Move the cursor over a raised point, for example a roof. Lot Of Points shows the preview of the height.
3. Click to accept the measurement.

Lot Of Points looks for the lowest point inside a vertical cylinder located below the chosen point, starting 0.20 cloud units below. The measurement keeps the horizontal position of the chosen point. The measurement is saved in the `lop_dimensions` table and the command ends.

If there is no ground below the point, the status bar shows "No ground below that point. Try a larger search radius with the wheel" and the click does not accept the measurement.

## Keys and mouse

| Input | Effect |
|---|---|
| Wheel | Changes the radius of the search cylinder in 10 % steps, between 0.05 and 25 cloud units, both inclusive. The initial value is 0.5 and Lot Of Points saves the last radius. |
| `Esc` | Cancels the measurement and ends the command. |

While the command is active, the wheel does not move the camera closer or farther.
