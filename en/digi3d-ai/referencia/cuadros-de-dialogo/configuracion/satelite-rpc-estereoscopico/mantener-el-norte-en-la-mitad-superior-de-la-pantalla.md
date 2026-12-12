# Keep north in the upper half of the screen
<!-- id: mantener-el-norte-en-la-mitad-superior-de-la-pantalla -->
<!-- origen: d58721e571669b381853fb0466913c5dcd08bb4a -->

Specifies whether Digi3D.AI rotates the two images of an RPC Satellite (stereoscopic) sensor pair by 180 degrees when north would be in the lower half of the screen. RPC stands for Rational Polynomial Coefficients.

When a pair is loaded, the sensor rotates the two images so that the parallax (the difference in position of the same ground point between the left image and the right image) is horizontal. Depending on the imaging geometry, north can end up in any direction on the screen. See [Orientation of stereo pairs on the screen](../../../ventana-fotogrametrica/sensores/rpc/orientacion-de-los-pares-en-pantalla.md).

Digi3D.AI reads this option each time it loads a pair. Changing the option does not modify the pair that is already loaded: the change applies when you load another pair or load the same pair again.

## Possible values

* **Yes**. Digi3D.AI calculates the angle between north and the vertical of the screen, in sexagesimal degrees and clockwise: 0 degrees if north points up, 90 degrees if it points right, and −90 degrees if it points left. If that angle is less than or equal to −90 degrees or greater than 90 degrees, north would be in the lower half of the screen. In that case, Digi3D.AI rotates the two images by 180 degrees and toggles the **Swap eyes** option of the [Display properties](../../../paneles/propiedades-de-visualizacion.md) pane, so that the left image is shown to the right eye and relief is not inverted. If the angle is in the interval (−90, 90] degrees, Digi3D.AI does not rotate the images beyond the rotation that makes the parallax horizontal.
* **No** \(default\). Digi3D.AI only rotates the images to make the parallax horizontal, and north can end up in any direction on the screen.

## North direction with the option set to Yes

With the option set to **Yes**, north is in the upper half of the screen. The exact direction depends on the imaging:

* In descending passes of sun-synchronous satellites (satellites whose orbit passes over each latitude at the same local solar time), north is at the upper right.
* In ascending passes of those satellites, north is at the upper left.
* In ICEYE synthetic aperture radar (SAR) pairs, north is at the top. See the [ICEYE](../../../ventana-fotogrametrica/sensores/rpc/extensiones/iceye.md) extension.

<details>
<summary>Where it is stored</summary>

| Registry | `HKEY_CURRENT_USER\Software\Digi21\Digi3D.NET\Digi3D\Extensiones\Digi3D.RPC` |
| :--- | :--- |
| Value | `MantenerNorteEnMitadSuperior` |
| Type | `REG_DWORD` |
| Default value | 0 |

Digi3D.AI stores `MantenerNorteEnMitadSuperior` in the registry of each _Windows_ user: it is not in the Digi3DNET.db file, and Structured Query Language (SQL) statements in the [Advanced configuration](../../configuracion-avanzada.md) dialog do not modify it.

</details>
