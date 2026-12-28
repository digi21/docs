# Digital surface models
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

A digital surface model (DSM) is a grid that stores the height of the terrain and the objects on it
(buildings, trees). StereoSat uses loaded DSMs to place the cursor at the correct height, and
extensions use them to calculate orthophotos. StereoSat does not render DSMs.

## File requirements

- A local TIFF file with a single band of 32-bit floating-point numbers.
- GeoTIFF georeferencing (the grid's position on the ground), north-up and without rotation.
- A projected coordinate reference system with an EPSG code (the coordinate system registry
  maintained by the International Association of Oil & Gas Producers (IOGP)).
- Ellipsoidal heights (measured above the ellipsoid, like those used by rational polynomial
  coefficients, or RPCs) or EGM2008 heights (relative to the geoid of the Earth Gravitational Model 2008,
  EPSG code 3855).

## Load a DSM

1. Click “Add images…” in the [“Layers” panel](panel-capas.md).
2. Select the DSM file. You can select images and DSMs at the same time.

The DSM appears below the images. To remove it, click the “×” button in its row.

## Use the DSM with “Project Z”

1. Open a stereo pair.
2. Click [“Project Z”](pestana-inicio/raton.md).

The cursor takes its height from the first DSM in the list that has a height at its position, interpolated between the
4 neighboring cells. Where no DSM has a height, StereoSat calculates the height through image matching
between the two images. StereoSat adds “(DSM)” or “(image matching)” after the height displayed over the image.

## DSMs with EGM2008 heights

Using EGM2008 heights requires the geoid grid (933 MB), which contains the difference between
ellipsoidal and EGM2008 heights. If you load an EGM2008 DSM without the grid, StereoSat displays the
“EGM2008 geoid grid not downloaded” dialog:

1. Click “Yes” to download the grid in the background, or “No” to download it later in the
   [“Geoid”](configuracion/geoide.md) section of settings.

Without the grid, the DSM row ends with “· EGM2008 (grid not downloaded)”, and “Project Z” does not use that DSM.

## Loading errors

The “The DSM could not be loaded” dialog explains the reason:

| Message text | Cause |
|---|---|
| “can't be opened as a TIFF” | The file cannot be read |
| “is not a supported DSM” | It does not have a single 32-bit floating-point band |
| “has no GeoTIFF georeferencing” | The file does not specify the grid's location |
| “the grid must be north-up, without rotation” | The grid is rotated |
| “must be projected” or “has no EPSG code” | The coordinate system is not supported |
| “has a vertical coordinate reference system” | The vertical system is not EGM2008 |
| “The coordinate reference system EPSG can't be created” | StereoSat does not recognize that code |

## Create a DSM

The [DSM and dense point cloud](extensiones/mds-y-nube-densa.md) extension calculates a DSM from a stereo pair. If
“Load DSM when calculation finishes” is enabled, StereoSat loads it into the “Layers” panel.
