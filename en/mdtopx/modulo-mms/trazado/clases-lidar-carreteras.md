# Road classification LiDAR classes
<!-- id: clases-lidar-carreteras -->
<!-- origen: f151089397cf2f669deef62b06433f99cb5dfe32 -->

[Road classification](clasificacion-de-carreteras.md)

This dialog, opened by the **LiDAR classes...** button of the [Road classification](clasificacion-de-carreteras.md) and Road vector dialogs, shows the LiDAR class each element is saved with. To change one, click its value and choose another one in the list, which has the LiDAR classes of the application.

![Road classification LiDAR classes dialog](../../../images/clases-lidar-carreteras.png)

| Group | Element | Default |
| --- | --- | --- |
| Surface | Carriageway | 11 |
| Surface | Hard shoulder | 69 |
| Surface | Linear road markings | 67 |
| Surface | Area road markings | 68 |
| Surface | Ditch | 71 |
| Surface | Slope | 72 |
| Surface | Other asphalt | 66 |
| Surface | Median | 70 |
| Surface | Other ground | 2 |
| Surface | Inferred carriageway (synthetic points) | 11 |
| Above the platform | Vehicles | 82 |
| Above the platform | Overpass or tunnel | 19 |
| Above the platform | Signs and gantries | 84 |
| Above the platform | Safety barriers (W-beam) | 83 |
| Above the platform | Walls (New Jersey, parapets) | 91 |
| Above the platform | Street lights | 81 |
| Above the platform | Signs | 85 |
| Above the platform | Bollards | 87 |
| Above the platform | Delineator posts | 86 |
| Above the platform | Overhead cables | 92 |
| Others | Low vegetation | 3 |
| Others | Unclassified | 1 |
| Others | Noise (below the ground) | 7 |

By default, those of the MDTopX class catalogue. In Road vector, the classes say which points of the cloud are each element: they must be those of the cloud.

* **Default values**: puts the default classes in the table. They are not applied until you click **OK**.
* **OK**: returns to the Road classification dialog with the classes of the table.
* **Help**: opens this page.
* **Exit**: returns without changing anything.
