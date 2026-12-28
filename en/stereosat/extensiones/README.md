# Extensions
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

An extension adds features to StereoSat. You install extensions from the [Store](../tienda.md). Digi21's three
extensions are paid, require a license, and offer a 7-day demo. Each creates its own
tab on the ribbon.

| Extension | What it computes | Tab | Page |
|---|---|---|---|
| DSM and dense point cloud | The digital surface model (DSM, a grid of heights) and a point cloud of the terrain covered by both images | "DSM" | [DSM and dense point cloud](mds-y-nube-densa.md) |
| Orthophoto | An image corrected for perspective and relief that aligns with a map | "Orthophoto" | [Orthophoto](ortofoto.md) |
| RPC block adjustment | Corrections to the rational polynomial coefficients (RPC) of both images based on measured points | "Adjustment" | [RPC block adjustment](ajuste-en-bloque-de-rpc.md) |

All three require an open pair with RPC.

## Install an extension

1. Open the [Store](../tienda.md).
2. Select the extension and click "Install".
3. Click "Request a demo", or activate the license you purchased (see
   ["Licenses"](../configuracion/licencias.md)).
4. Close StereoSat and open it again.

The extension's tab appears on the ribbon. If you run its command without a license, StereoSat displays
"License required".

## Choose an extension

- To compute a DSM or point cloud from the pair, use DSM and dense point cloud.
- To obtain an image that aligns with a map, use Orthophoto. The Orthophoto extension can use the DSM computed by the DSM and dense point cloud extension.
- To correct the position of the images using control points, use RPC block adjustment before
  computing the DSM or orthophoto.

The extensions compute their results using the corrections that the adjustment saves in the `.digi3d_rpcba` files.
