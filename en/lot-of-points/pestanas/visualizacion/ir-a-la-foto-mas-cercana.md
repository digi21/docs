# Go to the nearest photo on this side
<!-- id: lop.navigate.best-sphere -->
<!-- origen: a51dad8ad52c3c5d370d275a7988e0def9fecbe0 -->

**Go to the nearest photo on this side** opens the spherical photo nearest to a point among the photos located on the same side of the point as the camera. The button is in the **Spherical images** group of the [Visualization tab](README.md) and is enabled if there are spherical photos.

## Usage

1. Click **Go to the nearest photo on this side**. The status bar shows "Click on what you want to see up close. Esc cancels."
2. Click with the left button on the point you want to see.

Lot Of Points opens the photo looking towards the point and the command ends. Only the photos whose direction from the point forms an angle of less than 90 degrees with the direction from the point to the camera count. If there is none, the status bar shows "There is no sphere on this side of it." and the camera does not move.

Press `Esc` to cancel the command.
