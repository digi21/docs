# Forest inventory LiDAR classes
<!-- id: clases-lidar-inventario-forestal -->
<!-- origen: 4cecea745fa3b5670f1d0207749e73e2768bdfc2 -->

[Forest inventory](inventario-forestal.md)

This dialog, opened by the **LiDAR classes...** button of the [Forest inventory](inventario-forestal.md) and Forest report dialogs, shows the LiDAR class of each component. To change one, click its value and choose another one in the list, which has the LiDAR classes of the application.

![Forest inventory LiDAR classes dialog](../../../images/clases-lidar-inventario-forestal.png)

| Element | Default |
| --- | --- |
| Ground (input) | 2 |
| Stem | 93 |
| Crown | 5 |
| Understory | 3 |

**Ground (input)** is the class of the ground points of the cloud; the tool does not change it. **Stem**, **Crown** and **Understory** are the classes that are written. The four must be different from each other. In Forest report, those of the stem and the crown must be those of the cloud.

* **Default values**: puts the default classes in the table. They are not applied until you click **OK**.
* **OK**: returns to the Forest inventory dialog with the classes of the table.
* **Help**: opens this page.
* **Exit**: returns without changing anything.
