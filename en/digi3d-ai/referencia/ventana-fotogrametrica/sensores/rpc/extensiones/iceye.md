# ICEYE
<!-- id: iceye -->
<!-- origen: f75c6337feed62aa109b360866aeb93d273a5ed8 -->

The RPC Satellite sensor can read the RPC (rational polynomial coefficients) of **ICEYE** synthetic aperture radar (SAR) images from the JSON metadata file of each product, and opens the `.tif` image that file specifies.

## RPC file

The RPC file is the product's JSON metadata file, whose name has the form `ICEYE_*.json`. The dialog box for choosing the RPC file lists these files with the filter **ICEYE RPC files (ICEYE\_\*.json)**. The extension checks that the selected file has the `.json` extension; it does not check that the file name starts with `ICEYE_`.

You do not need to choose the image: the extension reads the path of the image to open from the JSON file.

The JSON file of each product contains the RPC of that product's image and the path to that image. For example, the JSON file of a quicklook (QLK) product cannot be used to open the image of a GRD (*Ground Range Detected*, a detected radar image projected onto the terrain) product, and vice versa: always select the JSON file of the product whose image you want to open. If you have the GRD image but not its JSON file, use the [GeoTIFF](geotiff.md) extension.

## Content the extension reads

* **RPC coefficients**: the `properties."iceye:rpc"` object must contain these numeric fields: `line_off`, `samp_off`, `lat_off`, `long_off`, `height_off`, `line_scale`, `samp_scale`, `lat_scale`, `long_scale` and `height_scale`. It must also contain these four lists of 20 numbers: `line_num_coeff`, `line_den_coeff`, `samp_num_coeff` and `samp_den_coeff`. If `properties."iceye:rpc"` does not exist or is not an object, the extension does not load the RPC from the file and another extension can try to load it.
* **Image**: the extension goes through the elements of the `assets` object in alphabetical order of their key and picks the first one that meets these three conditions: its `roles` field contains the string `data`; its `type` field, if it exists and is a string, starts with `image/tiff`; and its `href` field is a local file path, that is, it does not contain `://`.

The extension replaces the `/` characters in `href` with backslashes `\`. If the path is relative, the extension resolves it against the folder of the JSON file; if it is absolute or a network path starting with `\\`, the extension uses it unchanged.

## Error messages

| Message | When it appears |
| :--- | :--- |
| The file could not be opened: *path* | The extension cannot open the file. |
| The JSON file is not valid: *path*. Error: *detail* | The file content is not valid JSON. |
| The ICEYE reader requires a file with the .json extension: *path* | The selected file does not have the `.json` extension. |
| File *path* must contain a properties.iceye:rpc object and a data asset with a local image path; if the asset has a type, it must start with image/tiff | The `properties."iceye:rpc"` object is missing, or no element of `assets` meets the image conditions. |
| Field not found: *field* in file: *path* | A required field of `properties."iceye:rpc"` is missing. |
| Field *field* in file *path* must be a number | An offset or a scale is not a number. |
| Field *field* in file *path* must be an array | A coefficient field is not a list. |
| Expected: 20 values and found: *n* in field: *field* of file: *path* | A coefficient list does not have 20 elements. |
| Each coefficient in field *field* of file *path* must be a number | An element of a coefficient list is not a number. |
