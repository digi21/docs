# Bing Maps
<!-- id: lop.view.open-bing-maps -->
<!-- origen: 38abd0b69d7d64357a924ddb2609f56e30685543 -->

The **Bing Maps** command opens in the browser the map of the place you point at in the cloud. The command is disabled if the document has no known coordinate reference system.

## Usage

1. Open the menu of the **Google Maps** button of the **Map** group of the [Visualization tab](README.md) and choose **Bing Maps**. The status bar shows "Click a point of the cloud to open the map at that position. Press Esc to cancel the command to open the map."
2. Click with the left button on a point of the cloud.

Lot Of Points converts the coordinates of the point to latitude and longitude in the WGS 84 system (World Geodetic System 1984) and opens the browser. Bing Maps opens with the aerial view centered on the point, at zoom level 20. The command ends with the click.

If the datum (geodetic reference system) transformation needs to download a transformation grid, Lot Of Points asks you to choose the datum transformation. Errors appear in the status bar.

Press `Esc` to cancel the command before clicking.
