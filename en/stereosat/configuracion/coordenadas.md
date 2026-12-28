# Coordinates
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

The “Coordinates” section controls which cursor coordinates StereoSat displays over the image, at the bottom
left. The cursor is the ground point at the central mark. Coordinates are displayed only when a
pair is open.

![UTM coordinates and ellipsoidal height of the cursor over the image](../../images/stereosat-coordenadas.jpg)

## Horizontal coordinates

1. Choose an option under “Horizontal coordinates”.

| Option | Displays |
|---|---|
| “None” | Nothing |
| “Geographic (WGS 84)” | Longitude and latitude in degrees with 7 decimal places, in the World Geodetic System 1984 |
| “UTM” (default) | Easting and northing in meters with 3 decimal places and the name of the Universal Transverse Mercator projection system |
| “Level 0 pixel” | Row and column in each full-resolution image, with 1 decimal place |

## Height

1. Choose an option under “Height”.

| Option | Displays |
|---|---|
| “None” | Nothing |
| “Ellipsoidal” (default) | The height in meters above the WGS 84 ellipsoid, with 3 decimal places |
| “Orthometric (EGM2008)” | The height in meters above the EGM2008 geoid (Earth Gravitational Model 2008), with 3 decimal places |

Orthometric height requires the [geoid](geoide.md) grid. Without it, StereoSat shows “EGM2008 grid
not downloaded (see Settings… → Geoid)”.

With [“Project Z”](../pestana-inicio/raton.md) enabled, the height ends in “(DSM)” if it comes from a
digital surface model, or “(image matching)” if StereoSat calculates it by comparing the two images. A value that
cannot be calculated is shown as “—”.
