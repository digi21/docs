# Project properties
<!-- id: propiedades-de-proyecto -->
<!-- origen: 3f5aa0a85e4756d378c1bf69a60be3e0624ee20c -->

This dialog box shows the properties of the current project, among them:

![Project properties](../../../images/topcal21-propiedades-de-proyecto-formulas.png)

* **Project name**
* **Job name**
* **Folder** where it is stored
* **Number of files** of points, observations and sketches it contains
* **Number of elements**, such as the number of points, observations, stations and target points.
* **Maxima and minima** of all the coordinates contained in the point files of the project.
* **Number of decimal data**: There are two fields to set the number of decimals to display for the data in the different computations and lists generated with this project. The data are divided into *angular* and *linear* (coordinates and distances).
* **Geodetic calculation formulas**: Drop-down list with the options **Not chosen**, **Topcal21 formulas** and **EPSG formulas (crskit)**. The list shows the choice saved in the project. If the user chooses another option and clicks **OK**, Topcal21 saves the choice in the project, which keeps unsaved changes, and the computations of the project that depend on the choice use those formulas. If the user chooses **Not chosen** and clicks **OK**, Topcal21 deletes the choice from the project and the first computation that depends on it shows the [Geodetic calculation formulas](../../otros-comandos/formulas-de-calculo-geodesico.md) dialog box.

Click the **OK** button to save the changes of the project. Click the **Exit** button to close the dialog box.
