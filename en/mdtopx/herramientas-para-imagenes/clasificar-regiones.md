# Classify regions
<!-- id: clasificar-regiones -->

[Calculate](/mdtopx/fichas-de-herramientas/ficha-de-herramientas-imagen/imagen-calcular.md)

This tool splits an image into regions and gives each region a class: road, sidewalk, building, vegetation, water… It then draws the polygons of each class with its code. Besides the color of the image, it can use the near infrared of another image on the same grid and the height above the ground of a point cloud, which is what tells a roof from the road, or a lawn from a tree crown.

It is used from the view of an image: an orthophoto or a conical image.

![Classify regions dialog](../../images/image-189.png)

## How it works

1. **Bands.** The tool starts from the RGB color of the image and, if requested, adds:
   * the near infrared (NIR) of another image with the same size in pixels, such as the CIR image of an aerial camera, and with it the NDVI vegetation index;
   * the height: the height above the ground of the points of a point cloud with the ground classified (class 2). In an orthophoto, each pixel takes the height of the highest point that falls in it; in a conical image, that of the point closest to the camera among those seen from it. The ground is a 1 m grid with the lowest ground point of each cell; under buildings, it takes the height of the nearest cell with ground. Occlusions are computed as in [Assign RGB color to points](../modulo-laser/editar/asignar-color-rgb-a-puntos.md). Pixels without a point take the height of the nearest pixel with a point.
2. **Regions.** Pixels are grouped into small regions with the same algorithm as [Image segmentation](segmentar-imagen.md), with the color and the height. If requested, neighboring regions are merged by scale, from the one that increases heterogeneity least to the one that increases it most, with all the bands and the shape of the region (the Baatz and Schäpe method of multiresolution segmentation). The larger the scale, the larger the regions: a roof, a stretch of street.
3. **Classes.** Features are computed for each region: the mean and standard deviation of each band, the size, the compactness and the elongation.
   * **With samples**: the regions that touch the samples, from a drawing or from a classified point cloud, teach the classifier, which classifies the rest. With few samples per class (fewer than five regions in some class) the k nearest neighbors are used; with more, a random forest.
   * **Without samples**: the regions are grouped into the requested number of groups with k-means. Each group gets a code, GRUP01, GRUP02…, so that the right one can be given to it afterwards.
4. **Polygons.** Neighboring regions of the same class are joined, and those smaller than the **Minimum area** go to the neighbor they share most border with. The polygons cover the image without gaps or overlaps, as in Image segmentation.

Pure black or pure white pixels connected to the border of the image have no data: what lies outside a rotated orthophoto, for example. Those inside the image, such as a saturated white roof, do have data. No region mixes pixels with and without data, and regions without data are not classified and give no polygon.

The tool needs about 100 bytes of memory per pixel: an aerial image of 106 million pixels, about 11 GB. If there is not enough free memory, it warns before starting and asks whether to continue.

## Classes and codes

The table of the dialog relates each LAS class to the code of its polygons. By default it holds the urban classes with the codes of the catalog:

| LAS class | Code |
|---|---|
| 11 Road | LIMCAL |
| 64 Sidewalk | LIMACE |
| 66 Other paved | LIMOAS |
| 6 Building | HUELLA |
| 5 High vegetation | COPA |
| 4 Medium vegetation | ARBUST |
| 3 Low vegetation | ZVERDE |
| 2 Ground | SUELO |
| 9 Water | AGUA |

Rows can be added, changed and removed. **Default** puts back the table of the catalog.

## Samples

Samples can come from a drawing or from a point cloud that is already classified.

### From a drawing

Samples are drawn in a drawing document with the codes of the table, for example over the image set as background ([Background image](../modulo-mms/imagen-de-fondo.md)):

* a closed polygon marks all the pixels inside it;
* an open line marks the pixels it goes through;
* a point marks its pixel.

A region gives a sample of the class with most sample pixels in it, if they are at least half of its sample pixels. A few well spread samples of each class are enough: in shadow and in the sun, in the different streets and roofs.

### From a classified point cloud

Samples come from the points of a classified point cloud, in LAS, LAZ or E57, that have the LAS classes of the table. Each pixel takes the class of the point that is seen in it, as for the height: in an orthophoto, the highest one; in a conical image, the one closest to the camera among those seen from it. A point of a class that is not in the table hides what lies below it, but gives no sample: an unclassified car on the road gives no road sample. Pixels without a point give no sample either.

A region gives a sample of a class if at least 80 % of its pixels with a point, whatever their class, are of that class. The pixels with a point of a class that is not in the table count against it. This way only the clear regions teach, and the classifier decides the mixed ones and those without points. As the image has a higher resolution than the cloud, the borders between classes stay where they are in the image.

The classes of the table that are not in the cloud never come out. For example, if the cloud has all the ground in class 2, the road (11) and the sidewalk (64) have no samples, and all the ground comes out with the code of class 2.

If the cloud of the samples is the same as the cloud of the height, it is read only once. When this option is chosen with an empty field, the cloud of the height is proposed.

For the height or the samples from a cloud, the image must be an orthophoto or a conical image.

## Results

* **Polygons**: a new drawing document opens, «Classes of» and the name of the image. The outer outline of each polygon has the code of its class, and its islands, the code LIMINT. The drawing has a table with one row per polygon, and each polygon has an attribute with its row. The columns are:
  * `index`: number of the region.
  * `claseLAS`: LAS class (-1 for the groups without samples).
  * `grupo`: row of the class table, or number of the group.
  * `cPixel`: number of pixels.
  * `mR`, `mG`, `mB` and, if present, `mNIR`, `mNDVI` and `mheight`: mean of each band (the height, in meters).
* **Class image**: if **Open the class image** is checked, a new image document opens with each pixel in the color of its LAS class in the class table. Classes can be [picked](#pick-classes) on it.
* **Report**: if a file name is written, a report is saved with the bands, the parameters, the samples, the classification method and, per class, the number of polygons and the area. If the name ends in `.html` or `.htm`, it is in HTML; otherwise, in text. By default the name of the image followed by `_clases.html` is proposed, in the folder of the image.

Vertices go to ground coordinates as in [Image segmentation](segmentar-imagen.md#georreferencia-de-los-poligonos).

## Pick classes

On the class image, classes can be corrected by hand and recalculated without segmenting again:

![Pick classes dialog](../../images/image-191.png)

1. With the class image active, click **Pick classes** (Image ribbon, Calculate group). A dialog opens with the classes of the table.
2. Choose a class and click on the image the regions that belong to it. Each picked region takes the class and its color at once. With Ctrl + click, the region loses the picked class.
3. **Recalculate** classifies all the regions again with the samples of the tool and the picked ones. It does not segment again, so it is immediate. The picked regions keep the class given to them.
4. **Polygons** creates a new drawing document with the polygons of the current classes, with their table, and writes the report again if one was requested. If something was picked after recalculating, it recalculates first.

The regions that are picked are those before joining the ones of the same class: a piece of roof, of street or of crown. You can start without samples (k-means) and pick a few regions of each class: when recalculating, the classification is done with samples and with the codes of the table.

Pick classes only works on the class image that the tool has just created, while it is open. If it is closed, Classify regions has to be run again.

## Classes to cloud

With the class image active, **Classes to cloud** (Image ribbon, Calculate group) passes the classes of the image to the points of an open point cloud. It is used, for example, to split the ground of an aerial point cloud into road, sidewalk and other asphalt, which the image tells apart by their color and the point cloud does not.

![Classes to cloud dialog](../../images/image-190.png)

1. Open the point cloud that receives the classes: a drawing document with points.
2. With the class image active, click **Classes to cloud** and fill in the dialog:
   * **Cloud**: the open document that receives the classes.
   * **Classes of the points that may change**: the LAS classes of the points that may take another one, separated by commas. By default, 2, 11, 64, 66: the ground and the pavements. The points of the other classes (buildings, vegetation, noise…) never change.
   * **Classes the image may give**: the classes of the table that pass to the points. By default, road (11), sidewalk (64) and other asphalt (66). A point that falls in a region of another class does not change.
   * **Away from the borders between classes**: the point only changes if all the pixels at that distance, in pixels, have the same class as its own. This way, a small misalignment between the point cloud and the image does not give the point the class of the neighbouring region. With 0, its own pixel is enough.
   * **In an orthophoto, a point is hidden by one higher than**: an orthophoto shows what is highest. A point is hidden if another point of the cloud, in its pixel or in a neighbouring one, is higher than that height, in meters: the street under the deck of an overpass, or the ground next to a car. Hidden points do not change.
3. When it finishes, a message gives how many points fall in the image, how many are hidden, how many belong to the source classes, how many are in a region of a target class and how many change their class, by class.

The points take the class shown in the class image, with the picked regions. If something was picked after recalculating, it recalculates first. In a conical image, a point is seen if the point cloud itself does not hide it, with the occlusions of [Assign RGB color to points](../modulo-laser/editar/asignar-color-rgb-a-puntos.md). The change is undone in the point cloud with **Undo**.

By default the ground (2) is not among the classes the image may give: if the classes of the image were computed with samples from the same point cloud, the image is less accurate than the point cloud in the classes the cloud already has, and it would turn part of the road back into ground. What the image adds is what the point cloud does not tell apart, such as the sidewalk or other asphalt: for that, pick a few regions of those classes in the class image and recalculate before passing them to the point cloud.

The classes of the image must have a LAS class. If it was classified without samples (k-means groups), pick first some region of each class and recalculate.

## Parameters

### Bands

* **Near infrared (NIR) from another image on the same grid**: the image with the infrared. It must have the same size in pixels as the image.
* **Band**: the channel of that image with the infrared. In a CIR image it is usually red (R).
* **Add the NDVI**: adds the vegetation index (NIR − R) / (NIR + R), with the red of the image.
* **Height**: the point cloud, in LAS, LAZ or E57, with the ground in class 2.
* **One meter of height weighs as**: the color levels (0 to 255) that one meter of height is worth when grouping and merging regions. With 10, one meter of height difference counts as 10 levels of color difference.

### Regions

* **Smoothing (sigma)**, **Scale (k)** and **Minimum region**: those of [Image segmentation](segmentar-imagen.md#parametros). A smaller scale than in Image segmentation (200) is better here, because the regions are merged afterwards.
* **Merge by scale**: the scale of the region merge. The larger the scale, the larger the regions.
* **Shape weight**: 0 to 0.9. With 0 only color counts; with more, shape counts too, and regions come out more compact and with smoother borders.

### Classes

* **Samples from a drawing with the codes of the table**: the drawing with the samples.
* **Samples from a cloud with the LAS classes of the table**: the classified point cloud, in LAS, LAZ or E57.
* **No samples: k-means with … groups**: the number of groups, 2 to 64. Without samples the class table is not used.

### Results

* **Minimum area**: area in m² below which a region goes to the neighbor it shares most border with. With 0 none goes.
* **Open the class image**: creates the image document with the classes.
* **Report**: the report file. If left empty, there is no report.
* **Default values**: puts the usual values in the dialog. It does not change the files or the class table.

See also:

* [Image segmentation](segmentar-imagen.md)
* [NDVI](ndvi.md)
