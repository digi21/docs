# LiDAR classes
<!-- id: codigos-lidar -->
<!-- origen: ea5a7e68b5c5b70cd47e0e16b4ef5e3c4ca4d022 -->

[Magic Surface](/mdtopx/modulo-laser/buscar-puntos/superficie-magica/)

This dialog, opened by the **LiDAR classes...** button of the [Magic Surface](README.md) dialog, shows in a table all the classes the tool writes and the LiDAR class each one is saved with. To change one, click its value and choose another one in the list, which has the LiDAR classes of the application.

![Magic Surface LiDAR classes dialog](../../../../images/clases-lidar-superficie-magica.png)

| Class | Default | What it is |
| --- | --- | --- |
| **Unclassified** | 1 | The points the tool does not classify. |
| **Ground** | 2 | The terrain. |
| **Low**, **medium** and **high vegetation** | 3, 4 and 5 | Vegetation, according to its height above the ground. |
| **Building** | 6 | Roofs. |
| **Noise (points below the ground)** | 7 | Points whose elevation is far below that of their surroundings, caused by a measurement error. |
| **Walls** | 91 | Facades and walls. |
| **Aerial points (high noise)** | 18 | Points recorded with an elevation far above that of their surroundings due to a measurement error or to the beam bouncing off an airborne object. |
| **Other objects** | 80 | Points that could not be identified as vegetation, ground or buildings, for example, street furniture. |
| **Bridge decks** | 17 | The decks of bridges over watercourses and roads and the footbridges, with their parapets and railings. Class 17 represents bridge decks in the LAS point cloud file format. Earlier versions used 250: if you have already used the tool, the dialog keeps that value until you change it. |
| **Carriageway** | 11 | Streets and roads: asphalt and, in the urban area, the streets from facade to facade with their sidewalks. |
| **Vehicles** | 82 | Vehicles on the road or next to it. |
| **Wires** | 14 | The conductors and guard wires of power lines. Their synthetic points use this class plus 32 (46 by default). |
| **Towers** | 15 | The towers and poles of power lines. |
| **Terrace wall** | 96 | The walls that hold up a terrace, with the **Terrace walls** check box selected and in a very dense cloud (see [Terrace walls](README.md#terrace-walls)). |

Earlier versions used 12 (Wall), 13 (Aerial), 90 (Other), 35 (Road) and 103 (Vehicles). For Wall, Aerial, Other, Road and Vehicles, the dialog ignores the codes saved by earlier versions and displays the default codes of the table until you change them.

* **Default values**: puts the default classes in the table. They are not saved until you click **OK**.
* **OK**: saves the classes of the table and returns to the Magic Surface dialog, which shows the new ones next to its check boxes.
* **Help**: opens this page.
* **Exit**: returns without changing anything.

To see what the tool classifies with each class, see [Magic Surface](README.md#what-it-classifies).
