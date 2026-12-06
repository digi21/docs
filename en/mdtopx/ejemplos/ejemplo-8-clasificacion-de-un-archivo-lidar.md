# Example 8: Classify vegetation and buildings in a LiDAR file
<!-- id: ejemplo-8-clasificacion-de-un-archivo-lidar -->
<!-- origen: 689a8093a1370002194f484b668f023f3ddacad5 -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the point cloud in the *datos* folder. This example has no results to compare with: you obtain the classified cloud by following the process.

* Category: LiDAR.
* Level: Intermediate.
* Duration: 10 minutes.

## Objective

Classify the points of a LiDAR flight: first the ground, then the elevated points as vegetation and, among them, those that form flat surfaces as buildings.

## Initial files

In the *datos* folder:

* *instituto.LAS*: the LiDAR point cloud.
* *ejemplo.LAS*: another cloud to practise with. Open it from **Open folder**.

## Process

1. Open the initial data with the **Open initial data** button.
2. Classify the ground: **LiDAR classification** tab, **Ground only** button. The flat surface search measures the height of the roofs above these points. See [Ground only](../modulo-laser/buscar-puntos/solo-suelo.md).
3. Find the elevated points: **LiDAR classification** tab, **Elevated** button. With no filter, set a minimum elevation height of 3 metres and **Vegetation** as the target type. See [Find elevated points](../modulo-laser/buscar-puntos/buscar-puntos-elevados.md).
4. Find the roofs: **LiDAR classification** tab, **Flat surfaces** button. Choose **Vegetation** as the source typology and **Building** as the target type, with a minimum area of 100 m² and a maximum slope of 30°. See [Find points on flat surfaces](../modulo-laser/buscar-puntos/buscar-puntos-en-superficies-planas.md).
5. Check the result by colouring the cloud by classification.

## Expected results

* The classified cloud: ground, vegetation (the elevated points that do not form flat surfaces) and buildings (the roofs).
