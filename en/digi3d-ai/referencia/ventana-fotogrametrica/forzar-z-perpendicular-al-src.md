# Forcing the Z coordinate to be perpendicular to the CRS
<!-- id: forzar-z-perpendicular-al-src -->
<!-- origen: 319a1050226bf840d942e77602cbe95fcaf8e051 -->

The **Photogrammetric window/Plane of motion/Forcing the Z coordinate to be perpendicular to the CRS** option sets whether, when you change the Z coordinate with the input device, the measured point moves vertically in the model's coordinate reference system (CRS) or along the ray of the left image.

## What it does

The plane of motion determines how Digi3D.AI converts a movement of the input device along the X, Y and Z axes into a displacement on the terrain. Digi3D.AI represents that conversion with a 3 × 3 leveling matrix. With the **The one automatically calculated by the sensor** option of the **Plane of motion** submenu, the leveling matrix is the one the sensor calculates.

* **Option enabled** (default). In the leveling matrix, Digi3D.AI zeroes the horizontal components (X and Y) of the third column and the vertical components (Z) of the first two columns. A change of the Z coordinate modifies only the terrain Z, and a change of the device X or Y coordinate does not modify the terrain Z.
* **Option disabled**. Digi3D.AI keeps the leveling matrix that the sensor calculates. With the RPC Satellite (stereoscopic) and Conical sensors, the third column represents the ray direction at the central pixel of the left image: when you change the Z coordinate, the measured point travels along that ray. When you change Z, the central pixel of the left image remains fixed and the right image moves only because of parallax. If the ray is not vertical, changing the Z coordinate also changes the terrain X and Y.

When you check or clear the option, Digi3D.AI recalculates the plane of motion at that moment and saves the value for later sessions.

## When to disable the option

Disable the option with satellite image pairs in which, when you change the Z coordinate with the option enabled, both images move in X in the same direction by several pixels per meter, and you want the central pixel of the left image to remain fixed when you change Z. This happens especially with ICEYE synthetic aperture radar (SAR) images taken from the same side: relief displaces elevated points in the radar image (*layover*), and that displacement moves both images in the same direction.

In an ICEYE pair measured with the option enabled, a one-meter change in Z moved one image 7.05 pixels and the other 9.51 pixels. The difference between the two displacements, 2.46 pixels, is the parallax. With the option disabled, the central pixel of the left image remains fixed when you change Z and the right image moves only because of parallax.

Digi3D.AI uses the ray direction at the central pixel of the left image to calculate movement when you change the Z coordinate. At points far from the image center, the measured point may move in the left image.

## When it is available

The menu option is enabled only if **The one automatically calculated by the sensor** is selected and the **Lock** option of the plane of motion is not active. In all other cases, the option is disabled.

## Sensors it affects

The option modifies the leveling matrix with any sensor, as long as the plane of motion is **The one automatically calculated by the sensor**. These sensors calculate their own leveling matrix:

* **RPC Satellite (stereoscopic)**. The third column is the direction of the ray of the central pixel of the left image, divided by its Z component. The stereoscopic RPC Satellite sensor calculates the leveling matrix only if the model has absolute orientation; otherwise the matrix is the identity matrix.
* **Conical**. The third column is the optical axis of the left camera. The Conical sensor calculates the leveling matrix from the camera orientation only when the sensor projects the images (see [Image display mode](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion/sensor-conico/modo-de-presentacion-de-imagenes.md)).

With the other sensors, including the monoscopic and tri-stereoscopic RPC Satellite sensors, and with the Conical sensor when it does not project the images, Digi3D.AI calculates the matrix from the plane formed by three consecutive pixels of the image. With those sensors, the option changes the result only if the calculated matrix has a nonzero value in any of the components that the option zeroes.

<details>
<summary>Where it is stored</summary>

| Registry | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Configuration` |
| :--- | :--- |
| Value | `ZPlanoDeComparacionPerpendicularSrc` |
| Type | `REG_DWORD` |
| Default value | 1 |

This is a per-user _Windows_ value: it is not in the Digi3DNET.db file, and SQL statements in the [Advanced configuration](/digi3d-ai/referencia/cuadros-de-dialogo/configuracion-avanzada.md) dialog do not modify it. If the registry value does not exist, the option is checked by default.

</details>
