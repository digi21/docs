# Example 9: MDTopX from the command line
<!-- id: ejemplo9 -->
<!-- origen: 02cdfa8fd616250a5b3935db1e83bea3211a20e8 -->

[Examples](/mdtopx/ejemplos/)

This example is opened from the help button **?**, option **Examples**. In the examples dialog box, the **Open initial data** button opens the files in the *datos* folder and **Open expected results**, those in the *resultados* folder.

* Category: Automation.
* Level: Intermediate.
* Duration: 5 minutes.

## Objective

Calculate the contouring of a tacheometric survey without opening the interface, with a single command: MDTopX triangulates the points, contours the model inside a boundary, saves the contouring and exits. This is how repetitive calculations are automated, for example from a *.bat* file or from a program that processes many files.

## Initial files

In the *datos* folder:

* *Radia.pts*: the points of the tacheometric survey in TopCal format (the same ones as in [example 1](ejemplo1.md)).
* *limite.DXF*: the boundary of the area to be contoured.
* *MDTopX.ini*: the triangulation and contouring settings.
* *Curvar.bat*: the command that launches the calculation.

## Process

1. Open the folder of the example with the **Open folder** button and go into the *datos* folder.
2. Open *MDTopX.ini* with Notepad. The `[Triangulacion]` section configures the triangulation (without `Codigo1`, it uses all the codes) and the `[Curvado]` section, the contouring: fine contours every metre and index contours every 5 metres, labelled and clipped by *limite.DXF*. A key that does not appear takes the value last used in the tool dialog box. See [Triangulation and contouring](../desde-linea-de-comando/linea-de-comando-triangulacion-y-curvado.md).
3. Open *Curvar.bat* with Notepad to see the command:

   ```bash
   MDTopX.exe Radia.pts /TRICUR "Curvado de Radia.dxf"
   ```

   The input file comes first; `/TRICUR` means triangulate and contour, and what follows it is the output file. The extension chooses the format: DXF, DGN or BIN.
4. Double-click *Curvar.bat*. MDTopX runs with its window minimized, shows the progress, saves the contouring in the *datos* folder and exits. If MDTopX is not installed in the usual folder, run `Curvar.bat "C:\path\to\MDTopX.exe"` from a command window.
5. Open *Curvado de Radia.dxf* in MDTopX with the **Open** button and compare it with the expected result. Also look at *MDTopX.LOG*: it records every step of the calculation and the errors, if there are any.
6. Try changing `Finas = 0.5` in *MDTopX.ini* and running *Curvar.bat* again: the contouring comes out denser.

See [From the command line](../desde-linea-de-comando/README.md) for the rest of the commands and the exit codes of the process.

## Expected results

In the *resultados* folder:

* *Curvado de Radia.dxf*: the fine and index contours, labelled, inside the boundary.

In addition, the *datos* folder now contains *MDTopX.LOG*, with the log of the calculation (reading the points, triangulation, contouring and writing the DXF).
