# OpenStreetMap
<!-- id: lop.view.open-openstreetmap -->
<!-- origen: 0f41d0aed7c58921bd35c262b906224e57645ebd -->

The **OpenStreetMap** command opens in the browser the map of the place you point at in the cloud. The command is disabled if the document has no known coordinate reference system.

## Usage

1. Open the menu of the **Google Maps** button of the **Map** group of the [Visualization tab](README.md) and choose **OpenStreetMap**. The status bar shows "Click a point of the cloud to open the map at that position. Press Esc to cancel the command to open the map."
2. Click with the left button on a point of the cloud.

Lot Of Points converts the coordinates of the point to latitude and longitude in the WGS 84 system (World Geodetic System 1984) and opens the browser. OpenStreetMap opens centered on the point, at zoom level 19. The command ends with the click.

If the datum (geodetic reference system) transformation needs to download a transformation grid, Lot Of Points asks you to choose the datum transformation. Errors appear in the status bar.

Press `Esc` to cancel the command before clicking.
