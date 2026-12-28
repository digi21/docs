# RPC block adjustment
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

The "RPC block adjustment" extension corrects the rational polynomial coefficients (RPC, the model that
relates each pixel to a ground point) of both images in the pair to align them with known
points. It uses control points (with known coordinates) and tie points (the same detail measured in both
images, without known ground coordinates). It requires a pair of local images with RPC and a [license](README.md).

!["RPC block adjustment" panel with the measured points and the residuals table](../../images/stereosat-ajuste-rpc.png)

## Prepare the points file

One point per line: name, X, Y, Z, and an optional description. Fields are separated by spaces,
tabs, commas, semicolons, or equals signs, and numbers use a decimal point. Files can be
`.txt`, `.csv`, or `.xyz`, in UTF-8 or Windows-1252. No two points can have the same name.

## Adjust

1. Open a pair and click "RPC block adjustment" on the "Adjustment" tab, in the "Orientation" group. The panel
   opens on the right.
2. Choose the "Coordinate system of the file": "Projected (UTM) + ellipsoidal height", "Projected (UTM) +
   EGM2008 height", or "Geographic WGS 84 + ellipsoidal height". UTM is the Universal Transverse
   Mercator projection, WGS 84 is the World Geodetic System 1984, and EGM2008 is the geoid from the Earth Gravitational Model 2008,
   which requires the [grid](../configuracion/geoide.md).
3. Click "Open points file…" under "Points file" and select the file.
4. Enable ["Move image with mouse"](../pestana-inicio/raton.md) (Spacebar).
5. Select a point, click "Measure", position the mark on the detail horizontally and in height, and click the
   left mouse button.
6. Repeat for the remaining points. For a tie point, click "Add tie point" and measure it.
7. Review the residuals.
8. Click "Apply" and confirm in "Replace the RPC corrections".

## Panel buttons and options

| Control | Action |
|---|---|
| "Measure" | Measures the selected point |
| "Add tie point" | Measures a new tie point |
| "Unmeasure" | Deletes the measurement; a tie point is removed |
| "Skip" | Selects the next control point without measuring |
| "Largest image residual" | Goes to the point with the largest error in pixels in either image |
| "Largest ground residual" | Goes to the control point with the largest error in meters |
| "Save report…" | Saves a text report (`informe-ajuste-en-bloque-de-rpc.txt` is suggested) |
| "Apply" | Writes the corrections, displays the pair again, and ends the command |
| "Automatically select the next control point and request its measurement" | Enabled by default |

The table shows the "Name", "Type" ("Control" or "Tie"), whether the point is "Measured", the pixel position in each
image ("Row L (px)", "Col. L (px)", "Row R (px)", and "Col. R (px)"; L is left and R is right), and the
coordinates "E (m)", "N (m)", and "h (m)" (easting, northing, and ellipsoidal height). "Residuals" summarizes the mean, maximum, and RMS (root mean square).

## Which parameters are adjusted

| Measured points | Adjustment |
|---|---|
| Tie points only, fewer than 3 | The left image is not adjusted; the right image is only shifted |
| One control point and at least one tie point | Only the shift (A0, B0) of each image |
| Tie points only, 3 or more, or other cases | All parameters |

## Files written

"Apply" writes `<nombre de la imagen>.digi3d_rpcba` alongside each image. StereoSat reads it every time it
opens the image. To remove the correction, delete both files. The measurement session is saved and
restored when you open the same pair.

## Common messages

| Message | What to do |
|---|---|
| "The adjustment requires local images: an image of the pair is remote." | Download the images and open them from your computer |
| "The points file … could not be read: …" | Correct the file, for example duplicate names |
| "… lines in the points file are not control points (each point requires a name, X, Y, and Z) and have been ignored." | Review those lines |
| "No result: the calculation did not converge." | Review the measurements and coordinate system |
| "There is no valid result to apply." | Measure points until there is a result |
| "… control points cannot be converted to the pair's coordinate system (latitude or longitude out of range, or no conversion available) and are not used: …" | Check the selected system |
