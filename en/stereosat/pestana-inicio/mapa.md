# “Map” group
<!-- id: stereosat.group.map -->
<!-- origen: 1bea05fa605ddd84f372492ece28132c4330187f -->

The “Map” group on the “Home” tab opens a map in your default browser, centered on the cursor's position,
the ground point at the central mark. It helps you identify the place you are viewing. It requires an
open pair and an Internet connection.

The “Google Maps” button is a split button: the main part opens Google Maps, and the arrow opens a menu
with the other entries. None has a default keyboard shortcut.

| Entry | Opens |
|---|---|
| “Google Maps” | Google's map |
| “Google Street View” | Google's street-level photographs |
| “Google Earth” | Google's three-dimensional globe |
| “Bing Maps” | Microsoft's aerial view |
| “OpenStreetMap” | The collaborative OpenStreetMap map |
| “SIGPAC” | The viewer for the Spanish Ministry of Agriculture's Agricultural Parcel Geographic Information System |

1. Place the cursor over the location.
2. Click “Google Maps”, or click the arrow and then the entry you want.

StereoSat sends the map the latitude and longitude in the World Geodetic System 1984 (WGS 84), with 6
decimal places.

If the map cannot be opened, StereoSat shows the reason over the image:

- “The map was not opened: the stereoscopic cursor has no position.”
- “The map was not opened: the position of the cursor could not be converted to WGS 84 coordinates.”
- “The map was not opened: Windows could not open the address in the default browser.” Check that
  Windows has a default browser.
