# Example 7: Flight over a digital model and video
<!-- id: ejemplo7 -->
<!-- origen: 5706cbfd7fbb765fa8c8ac5b517b1a550d5af5fb -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder. This example has no results to compare with: you generate the video by following the process.

* Category: Maps and 3D visualization.
* Level: Basic.
* Duration: 10 minutes.

## Objective

Travel in 3D over a digital elevation model and record a video in which the camera follows a path.

## Initial files

In the *datos* folder:

* *radia.DEM*: the digital elevation model.
* *Trayectoria para radia.BIN*: the line the camera must follow.
* *7780.DEM* and *NORTE-50.DEM*: two more models to practise the 3D view. Open them from **Open folder**.

## Process

1. Open the initial data with the **Open initial data** button and activate the *radia.DEM* window.
2. Rotate and zoom the model with the mouse to see it in 3D.
3. Generate the video: **VirtuaLand** tab, **Generate video** group, **Generate video** button. Enter the output file (in the folder of the example), the frames per second and the size. In **Settings** choose **Loading from file road** with the *Trayectoria para radia.BIN* file in the *datos* folder, projected onto the model with a height above the terrain and a pitch so that the camera looks down. See [Generate video](../modulo-virtualand/generar-video.md).
4. Open the AVI video from **Open folder**.

## Expected results

* An AVI video with the flight of the camera along the path.
