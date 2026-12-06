# Example 10: Automating MDTopX with a Python script
<!-- id: ejemplo10 -->
<!-- origen: 80c96a517cb06796024ff5b01735e55fa88292b5 -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the points in the *datos* folder and **Open expected results**, the result in the *resultados* folder.

* Category: Automation.
* Level: Advanced.
* Duration: 10 minutes.

## Objective

Run inside MDTopX a Python script that opens some points, triangulates them and calculates the elevation of a list of points on the digital terrain model. The same scheme can be used to chain tools and to process many files without repeating the steps by hand.

## Initial files

In the *datos* folder:

* *Radia.pts*: the points of the tacheometric survey in TopCal format (the same ones as in [example 1](ejemplo1.md)).
* *puntos.csv*: the points whose elevation is wanted (`nombre;x;y`), for example those of a setting-out. One of them falls outside the model on purpose.
* *cotas_sobre_mdt.py*: the Python script.

## Process

1. Open the folder of the example with the **Open folder** button and open *cotas_sobre_mdt.py* with Notepad to read the script. It uses the `mdtopx` module of the scripts window:
   * `mdtopx.ask_file` asks for *Radia.pts*.
   * `mdtopx.open_view` opens it in a window.
   * `triangulate` triangulates it.
   * `mdtopx.current_view` returns the window of the triangulation.
   * `dtm.project` calculates the elevation of all the points on its model; it returns `None` for those that fall outside.
2. Show the scripts window: **Home** tab, **Window** group, **Python Script** check box. If the window was already visible, the check box hides it: select it again.
3. In the **Python Script** window, click the **Load Python script** button and choose *cotas_sobre_mdt.py*, from the *datos* folder of your copy of the example (in *Documents\MDTopX\Ejemplos\Ejemplo10*).
4. Click **Runs Python script**. The script asks you for *Radia.pts*: choose it in the same *datos* folder. The points and their triangulation are opened, and a message says how many points have an elevation and how many fall outside the model.
5. Open *puntos con cota.csv* (in the *datos* folder) with Notepad or a spreadsheet and compare it with the expected result.
6. Try adding points to *puntos.csv* and running the script again.

## Expected results

In the *resultados* folder:

* *puntos con cota.csv*: the 10 points of the alignment with their elevation (between 917.8 and 929.8 m) and the point FUERA marked as "fuera del modelo".

In MDTopX, a window with the points of *Radia.pts* and another with its triangulation remain open.
