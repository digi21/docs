# GeoTIFF
<!-- id: geotiff -->
<!-- origen: 88a16357d836ca561b96ab3fbdd54dbb01065247 -->

The RPC Satellite sensor can read the RPC (rational polynomial coefficients) of satellite images from the RPC embedded in a **GeoTIFF** file, such as those of ICEYE GRD (*Ground Range Detected*, a detected radar image projected onto the terrain) products.

## RPC file

The RPC file is the GeoTIFF itself, with the `.tif` or `.tiff` extension (uppercase or lowercase). You can specify the GeoTIFF file in the sensor properties in two ways:

- **In the image field, with the RPC field empty.** For example, in the RPC Satellite (stereoscopic) sensor, specify the GeoTIFF files in **Left image** and **Right image** and leave **Left camera RPCs** and **Right camera RPCs** empty. The extension reads the RPC from each image.
- **In the RPC field.** The dialog box for choosing the RPC file lists GeoTIFF files with the filter **GeoTIFF with embedded rational polynomial coefficients (RPC) (\*.tif;\*.tiff)**. The extension uses the GeoTIFF specified in the RPC field as the image: you do not need to choose another image.

If the RPC field contains a path, the extension reads the RPC only from the file in that field, even if the image is a GeoTIFF with tag 50844.

## Content the extension reads

The extension reads the coefficients from TIFF tag 50844 (`RPCCoefficientTag`) in the first directory of the file. It supports classic TIFF and BigTIFF, with the least significant byte first (little-endian, `II`) or the most significant byte first (big-endian, `MM`). It reads only the header, the entries of the first directory and the 736 bytes of the tag; it does not read the image pixels.

The tag must contain 92 values of type DOUBLE, in this order:

1. `ERR_BIAS` and `ERR_RAND` (2 values). The extension does not use `ERR_BIAS` or `ERR_RAND`.
2. The offsets and scales: `LINE_OFF`, `SAMP_OFF`, `LAT_OFF`, `LONG_OFF`, `HEIGHT_OFF`, `LINE_SCALE`, `SAMP_SCALE`, `LAT_SCALE`, `LONG_SCALE` and `HEIGHT_SCALE` (10 values).
3. The coefficients `LINE_NUM`, `LINE_DEN`, `SAMP_NUM` and `SAMP_DEN` (20 values each).

If the file is not a TIFF or its first directory does not contain tag 50844, the extension does not load the RPC from the file and another extension can try to load it.

## Use with ICEYE products

ICEYE GRD products include their RPC in tag 50844 of their `.tif` image. With this extension you do not need the product's JSON file. If you prefer to use the JSON file, see the [ICEYE](iceye.md) extension.

## Error messages

| Message | When it appears |
| :--- | :--- |
| The file could not be opened: *path* | The extension cannot open the file. |
| The GeoTIFF reader requires a file with the .tif or .tiff extension: *path* | The selected file has neither the `.tif` nor the `.tiff` extension. |
| The TIFF file *path* does not contain tag 50844 for rational polynomial coefficients (RPC) | The first directory of the TIFF does not contain tag 50844. |
| TIFF tag 50844 for rational polynomial coefficients (RPC) in file *path* must contain 92 values of type DOUBLE, but it contains *n* values of type *type* | The tag does not contain exactly 92 values of type DOUBLE. |
| The byte range specified by TIFF tag 50844 for rational polynomial coefficients (RPC) is not contained within file *path* | The byte range of the tag data is not entirely contained within the file. |
| The required TIFF data could not be read from file *path* | The TIFF directory is damaged or the read fails. |
