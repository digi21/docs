# SIGPAC
<!-- id: lop.view.open-sigpac -->
<!-- origen: b2ad6742d48c4519a3de2e0595ad0c817a4e8b71 -->

The **SIGPAC** command opens in the browser the map of the place you point at in the cloud. The command is disabled if the document has no known coordinate reference system.

## Usage

1. Open the menu of the **Google Maps** button of the **Map** group of the [Visualization tab](README.md) and choose **SIGPAC**. The status bar shows "Click a point of the cloud to open the map at that position. Press Esc to cancel the command to open the map."
2. Click with the left button on a point of the cloud.

Lot Of Points converts the coordinates of the point to latitude and longitude in the WGS 84 system (World Geodetic System 1984) and opens the browser. The viewer of the Spanish Geographic Information System for Agricultural Plots (SIGPAC) opens at the position of the point. The command ends with the click.

If the datum (geodetic reference system) transformation needs to download a transformation grid, Lot Of Points asks you to choose the datum transformation. Errors appear in the status bar.

Press `Esc` to cancel the command before clicking.
