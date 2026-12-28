# “Go to” group
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

The “Go to” group on the “Home” tab moves the cursor, the ground point at the central mark, to a
position. Both buttons require an open pair and have no default keyboard shortcut. The view's scale and
rotation stay the same.

## Go to origin

“Go to origin” places the cursor at the model's origin: the reference longitude, latitude, and height of
the left image's rational polynomial coefficients (RPC, the image's mathematical model).

## Go to coordinates

![“Go to coordinates” dialog with the three coordinate systems and an open points file](../../images/stereosat-ir-a-coordenadas.png)

1. Click “Go to coordinates”.
2. Choose an option under “Coordinate system”.
3. Enter the coordinates in the text box labeled “X Y [Z]” or, for geographic coordinates,
   “Longitude Latitude [h]”. The box opens with the cursor's current position.
4. Click “OK”.

| System | What to enter |
|---|---|
| “Projected (UTM) + ellipsoidal height” | X (easting), Y (northing), and Z in meters. UTM stands for Universal Transverse Mercator |
| “Projected (UTM) + EGM2008 height” | X and Y in meters, and Z in meters above the EGM2008 geoid, the Earth Gravitational Model 2008 |
| “Geographic WGS 84 + ellipsoidal height” | Longitude and latitude in decimal degrees in the World Geodetic System 1984 (WGS 84), and height in meters |

Ellipsoidal height is measured above the WGS 84 ellipsoid. The EGM2008 option is disabled if you have not
downloaded the geoid grid under [“Geoid”](../configuracion/geoide.md).

Enter 2 or 3 numbers separated by spaces, commas, semicolons, or tabs. Use a period as the
decimal separator, because commas separate numbers. Without a third number, the cursor keeps its
current height. If “Project Z” is enabled and the destination includes a height, the cursor uses that height.

If the coordinates are invalid or the point falls outside either image, the dialog stays open and
shows the reason in red, for example, “The point … falls outside at least one of the two images in the
pair.” or “Expected 2 or 3 numbers (X Y Z) and found …”.

StereoSat remembers the last system you chose.

## Choose a point from a file

1. Click “Open points file…” in the dialog.
2. Select a text file.
3. Click a point in the list, which shows “Name”, X, Y, Z, and “Description”. Its coordinates are copied
   to the text box.
4. Check that “Coordinate system” matches the file. StereoSat does not convert the coordinates.
5. Click “OK”.

The file contains one point per line, with a name, X, Y, Z, and an optional description, separated by
spaces, tabs, commas, semicolons, or equals signs. Use a decimal point. StereoSat ignores an
initial header line and shows the line numbers of invalid lines. Example:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
