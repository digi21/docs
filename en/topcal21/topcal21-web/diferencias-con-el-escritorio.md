# Differences from Topcal21 for Windows
<!-- id: topcal21-web-diferencias -->
<!-- origen: 402736b3be7e70aa09400845b87f1f6944620fad -->

## Commands and buttons that are not available

The only menu entry that the website does not run is **Drawing › Add parallel...**. **Drawing › Add parallel...** appears disabled, and its tooltip shows "Not available on the website".

These functions are available only in part:

| Menu or dialog box | What is not available |
|---|---|
| File › New... | The **Points** and **Observations** types of the "New file" dialog box appear disabled. The **Project** and **Sketch** types are available. |
| File › Export... | The command exports sketches and is disabled when another document is active. The DGN type appears disabled. The website does not export point files or observation files. |
| Edit › Drawing codes list... | The **Load Digi.Tab** and **Load XML** buttons. |
| Edit › Symbols library... | The **Load from DGN...** button. |
| Computations › Profiles | Drawing file types other than DIGI. |
| Computations › Area computations | The **Adjust...** button and the inclusion of the plot in a sketch. |

The website also does not include the Print, Print preview, Printer setup, Open containing folder, Update and Calculator commands of Windows. To print a listing, use the **Print** button of the listing viewer.

The **Rotate** button of the Palette toolbar is disabled, as in Topcal21 for Windows. The help texts of the **Move W** and **Delete** buttons of that toolbar mention the middle mouse button and the **Shift** key for adding entities to the selection; neither Topcal21 for Windows nor the website runs those actions.

The pages of [Topcal21 for Windows](../README.md) explain these functions. To use them, open the project files with Topcal21 for Windows, which reads the same files.

## Functions that change

### Files and projects

* **File › New...** opens the "New file" dialog box. The website creates projects and, when a project is open, sketches. **File › New...** does not create standalone point files, observation files or sketch files.
* Files are chosen among the files uploaded to [My files](mis-archivos.md); the website does not read files from the computer disk, except the files you drag to the "New project" and "Project properties" dialog boxes, the `.dat` files of **Import from the desktop version…** and the files of the code lists and libraries that you load with **Load...**.
* Each file can be up to 20 MiB and each account can occupy up to 200 MiB.
* The website does not import DIGI (BIN or ASCII), DXF or DGN files. See [Importing field files](importar-archivos-de-campo.md).
* **Add file...** adds one file per command; Topcal21 for Windows lets you choose several files in the same command.
* Instruments and reference systems are saved when you click **OK** in their dialog box; Topcal21 for Windows writes them when the program closes.
* The website does not use a dongle. The computations that in Windows require the key (for example, **Least squares 3D** and **Change height using grid**) and the writing of listings are available to any active account.

### Grids

* The grid always shows deleted records.
* When pasting text from Microsoft Excel, the website separates cells only by tabs and keeps empty cells. Topcal21 for Windows also separates by commas and discards empty cells, so it shifts the following cells.
* Pasting a single cell with several rows selected writes the value only in the selected rows, even if they are not contiguous. Topcal21 for Windows writes it in all the rows between the first and the last selected row.
* If a cell of a pasted block is rejected (for example, a point with a number that already exists), the website skips the rest of the cells of that row and continues with the following rows. Topcal21 for Windows writes only the first cell of each following row.
* A click on a column header sorts by that column. With hidden columns, Topcal21 for Windows interprets the position of the clicked column as the position in the fixed order of all the fields (for points: number, X, Y, Z, orientation, name and code), so it can sort by another field.
* The website trims the text of the Name and Code columns to 29 bytes when the cell edit ends; Topcal21 for Windows trims it when the file is saved.

### Sketches

* The **Drawing** and **Palette** toolbars have a fixed position below the work area. In Topcal21 for Windows you can dock and move them.
* The status bar shows the instructions of the active tool. Topcal21 for Windows generates the instructions of the active tool but does not display those instructions.
* While the **Space bar** or **Ctrl** keys are held down, which temporarily activate the move and zoom tools, the website changes the cursor, but the toolbar, the menu and the status bar keep showing the selected tool. Topcal21 for Windows also changes the tool mark and the status text.
* The **Undo** history of a sketch keeps 200 steps. Topcal21 for Windows keeps 10 complete copies of the sketch.
* The sketch preferences, code list and library dialog boxes save the changes in the `.topcal21` folder when you click **OK**. The **Load...** buttons read a file from the user's computer and the **Save...** buttons download a file to the computer.
* **File › Export...** writes the file to the sketch folder in "My files" and asks for confirmation before replacing a file that already exists. The command is canceled if it takes more than 60 seconds.
* The website rejects an export scale smaller than 1; Topcal21 for Windows does not check the scale.

### Computations

* The website runs each computation on the server. Except for the 2D and 3D least squares adjustments and the levelling network adjustment, a computation that does not finish in 60 seconds is interrupted, and the website allows at most 2 simultaneous computations per server instance. The adjustment of the 2D and 3D least squares dialog boxes and of the levelling network adjustment waits in a queue and is interrupted 30 minutes after it starts computing. Topcal21 for Windows does not limit the time.
* The website rejects the inputs of the computations that exceed the website size limits (for example, the profiles; see [Computations](calculos.md#profiles)). Topcal21 for Windows does not limit the size.
* The website shows the listings in a viewer inside the page, not in an external viewer program. The viewer does not load the images that an HTML data sheets listing references.
* The results dialog box of **Area computation** does not include the plot in a sketch, and the **Adjust...** button is disabled.
* In the cases where Topcal21 for Windows terminates the program or does not finish a computation (for example, a number of profiles per row equal to 0 in "Graphic presentation...", or an interval less than or equal to 0 with "Every ... m" in the profile table), the website shows a message and does not generate the result.
* When you enter an invalid number in a dialog box, the website shows "Please enter a number." or "Please enter an integer.", with the title "Error".

### Geodetic formulas and EPSG reference systems

* The website computes some results with two sets of formulas: those of Topcal21, which are those of Topcal21 for Windows, and those of EPSG, which crskit applies, the coordinate reference system library of Digi21. The user chooses the formulas in the "Geodetic calculation formulas" dialog box, which Topcal21 for Windows does not have because it always computes with the Topcal21 formulas. See [Geodetic calculation formulas](formulas-de-calculo-geodesico.md).
* With a 1-parallel Lambert reference system and a scale factor other than 1, the website always computes with the EPSG formulas, even if the job has the Topcal21 formulas chosen, because the conversion to geographic coordinates of the Topcal21 formulas does not apply the scale factor. Topcal21 for Windows computes with the Topcal21 formulas. The difference between the two results grows with the distance to the origin of the projection: with the EPSG:3200 system (FD58 / Iraq zone), measured with the crskit 0.10.0 database, it is about 1.2 m per kilometer (607 m at 500 km). With a scale factor equal to 1, the website asks you to choose the formulas because the distance reductions of the two sets of formulas differ. See [Geodetic calculation formulas](formulas-de-calculo-geodesico.md).
* The **From EPSG...** button of the "Reference systems" dialog box creates a reference system from the EPSG catalog. Topcal21 for Windows has neither that button nor the "EPSG catalog" dialog box. If no Topcal21 projection type is equivalent to the system in the catalog, the website saves the system with the "EPSG" projection type, which Topcal21 for Windows does not know: it shows it as "None" and applies no projection. When Topcal21 for Windows saves a file, it does not keep the EPSG codes that the website saves. See [EPSG catalog reference systems](sistemas-de-referencia-epsg.md).
* The KML export of a sketch writes the longitude and the latitude in WGS 84 when the source datum is WGS 84 or the transformation to WGS 84 succeeds. If the datum of the reference system of a point cloud is known and different from WGS 84, the website transforms the coordinates of that cloud with crskit; if the datum is unknown, the website assumes it is equivalent to WGS 84; if no operation transforms a known datum, the website keeps the coordinates in the source datum. Topcal21 for Windows interprets X and Y of all the points as UTM coordinates of zone 30 north with the WGS 84 ellipsoid, with any reference system, and does not transform the datum. With a point cloud without a projection, the website also interprets X and Y as UTM coordinates of zone 30 north with the WGS 84 ellipsoid, and, when the website applies no datum transformation, the KML exports of the website and of Topcal21 for Windows have the same coordinates; with a point cloud with a projection, the coordinates of the two KML files differ, unless the system is UTM zone 30 north with the WGS 84 ellipsoid and without a datum transformation. See [Exporting a sketch](croquis.md#exporting-a-sketch).

## Corrections to format reading and writing

Topcal21 web corrects 34 format reading and writing defects that the published version of Topcal21 for Windows keeps. The following lists indicate, for each format, what the website does and what Topcal21 for Windows does. A file that Topcal21 for Windows reads incorrectly can give a different result on the website. See the [release notes](../novedades-version/README.md) of Topcal21 for Windows to find out whether a later version corrects these behaviors.

### Importing observations

* **SDR (`.sdr`).**
  * The website looks up the number of the alphanumeric target with the target column. Topcal21 for Windows assigns the station number to the target: the observation keeps the same station and target, and disappears when the file is compacted.
  * The MC observation replaces the last observation of the field book with that station and that target, wherever it is. Topcal21 for Windows replaces it only if that observation is the last one of the field book; otherwise it adds a new observation.
  * With distances in feet in the file, the website converts the distance and the instrument and target heights to the linear unit of the field book. Topcal21 for Windows leaves the distance unconverted with a field book in meters and converts it to meters with a field book in feet.
  * In a UTF-16 file with a byte order mark, the website reads the angular and distance units from the columns of the header. Topcal21 for Windows reads those units from the columns before the ones that contain them and interprets the units incorrectly.
* **Kern.** The website keeps the station and the instrument height of the station record for the following observation records. Topcal21 for Windows assigns station 0 to those observation records, and compacting the file removes them. In a UTF-16 file with a byte order mark, the website imports the station of the first record; Topcal21 for Windows omits that station.
* **Leica GSI.**
  * The website applies the horizontal angle, the distance and the station computed with the coordinates (words 81 to 86) to all the observations of the file. Topcal21 for Windows applies those values only to the observations before the first word 21.
  * The website saves each reading with its unit: a reading in gradians after a sexagesimal reading is saved in gradians. Topcal21 for Windows saves that gradian reading as sexagesimal.
  * The website converts each reading, the horizontal angle and the vertical angle, from the unit of that angle to the unit of the field book. Topcal21 for Windows converts the vertical angle only if the horizontal angle is also in another unit: if the horizontal angle is already in the unit of the field book, it leaves the vertical angle unconverted to the unit of the field book.
  * The website uses words 72 to 79, without sign or leading zeros and separated by a space, as the code of the observation. Topcal21 for Windows does not include those words in the code.
  * The website imports files with lines ending in "\n" that contain "\r". With those files, Topcal21 for Windows does not finish reading or finishes with an error.
  * In a UTF-16 file with a byte order mark, the website parses the first line as 16-position GSI. Topcal21 for Windows parses that line as 8-position GSI and discards its record or imports it with wrong values.
* **GeoDat and Psion GeoDat.** The website skips the lines that consist only of separators. Topcal21 for Windows can fail when reading those lines.
* **Pentax, Psion and Psion Tacor.** In a UTF-16 file with a byte order mark, the website imports the first station record. Topcal21 for Windows omits that record.
* **TopCal DOS (`.obs`).** With a negative record count, the website rejects the file with a message and imports nothing. Topcal21 for Windows terminates with an error that it does not catch.
* **Add file.** With an observation file in a different angular unit than the field book, the "Mixing observations" dialog box shows the readings converted to the unit of the field book. Topcal21 for Windows shows the numeric values of the readings as stored in the file, without converting them to the unit of the field book.
* **Canceled import or import without a result.** If the user cancels "Mixing observations", the website does not change the file. Importing observations into an existing document is a single **Undo** step. When "Mixing observations" is canceled, Topcal21 for Windows restores the field book to the state after the last station added during the import and not to the state before the import. If reading the file does not finish correctly, the website shows a message that indicates that no record was imported; Topcal21 for Windows can show a count of imported records without a valid value.

### Importing points

* **All formats.** The website keeps the deleted points that the document already had before importing. Topcal21 for Windows removes them when importing.
* **TopCal DOS (`.pto`, `.pts`).** With a negative record count, the website rejects the file with a message. Topcal21 for Windows terminates with an error that it does not catch. The website reads the point name in 30 bytes; Topcal21 for Windows can read uninitialized bytes after those 30 bytes.
* **Leica GSI.**
  * The website removes the last character of each word only if it is a space. Topcal21 for Windows always removes the last character, and in the last word of a line without a trailing space it removes the last digit.
  * Word 86 (elevation) with units 6 or 8 is assigned to the Z of the point. Topcal21 for Windows assigns that value to X.
  * Word 90 is written as a code with the value rounded to an integer. Topcal21 for Windows writes an incorrect value (for example, 12 is written as "0").
  * In a UTF-16 file with a byte order mark, the website parses the first line as 16-position GSI. Topcal21 for Windows parses that line as 8-position GSI.
* **SDR (`.sdr`).** In a UTF-16 file with a byte order mark, the website reads the coordinate order from the correct column. Topcal21 for Windows reads that order from the previous column and can swap X and Y.
* **Leica HDS PTS (`.pts`).** The website ignores empty lines and rejects a block with a negative point count. Topcal21 for Windows takes the count from the previous line and reads outside the data of the block.

### Text files of the wizards and libraries

* **UTF-16 files with the character 0xFFFF (hexadecimal) at the start of a line.** The website stops reading at that line, keeps the data of the previous lines and shows a warning with the file name and the number of that line. In "From file..." of the cross sections, the website also keeps the profile in progress if it has more than 1 point. Topcal21 for Windows ends the reading with an error that it does not catch.
* **Files of less than 2 bytes or that do not exist.** The website shows the file open error and reads nothing. This affects field import (except TopCal DOS), **Transformations › Geographic coordinates...**, **Change height using grid**, **Levelling**, **Compensation levelling network least squares**, the baselines file of **Least squares 3D**, the template of **Generate data information**, "From file..." of the cross sections and the loading of the code library. Topcal21 for Windows opens the file as ANSI text.
* **Empty lines.** The website ignores the empty lines of the sketching code library, of the drawing code list, of the height grid and of the cross sections file. Topcal21 for Windows repeats the values of the previous line.

### Grids and profiles

* **NTV2 grid.** The website rejects an incomplete file (general header, header of a subgrid or truncated nodes) or one with a negative number of subgrids or nodes, and shows the grid reading error. Topcal21 for Windows reads a truncated file without an error and leaves the missing data at 0; with a negative number it terminates the program.
* **Height grid.** For each row, the website reads as many lines of 8 values as result from dividing the number of columns by 8 and rounding up, and rejects a header with an invalid number of rows or columns. Topcal21 for Windows rounds that quotient down and does not read the last columns of each row when the number of columns is not a multiple of 8: those columns are 0.
* **Cross sections, "From file...".**
  * The comma separates fields only if the line has no spaces or tabs (not counting leading and trailing ones). In the other lines, the comma is the decimal separator: "2 3,5 11" gives the distance 3.5 and the elevation 11. Topcal21 for Windows always takes the comma as a field separator: that line gives the distance 3 and the elevation 5, and discards the 11.
  * A profile whose "P" line has no name is called "Perfil". In Topcal21 for Windows, that profile has an empty name.

### Levelling

* **ASCII height difference file.** The website skips lines without words. For each line without words, Topcal21 for Windows adds a height difference with station 0, target 0, height difference 0 and distance 0. The website also reads the file in UTF-16 format; Topcal21 for Windows opens a UTF-16 file for writing only and fails when reading it.
* **Leica GSI levelling.** In a UTF-16 file with a byte order mark, the website reads the first levelling run. Topcal21 for Windows omits the backsight reading of that run.

### Pseudo-decimal sexagesimal angles

* The website correctly converts negative angles whose decimal part ends in zeros between the pseudo-decimal sexagesimal unit and the sexagesimal unit: -4.0000 is -4°00'00". Topcal21 for Windows reads -4.0000 as -4.6778° (-4°40'40"). This affects, for example, the file of "Geographic coordinates transformation".
* With a value of 2,147,483,648 degrees or more, the website computes the degrees without converting them to a 32-bit integer; with an infinite value, it returns the value unconverted. Topcal21 for Windows converts those values to the integer -2,147,483,648 before computing the degrees.

## Numeric results

The computation engine of Topcal21 web is a port to C# of the Topcal21 for Windows engine. The port keeps the order of the operations, the constants and the convergence criteria.

The Topcal21 web server runs Linux, whereas Topcal21 for Windows uses the Windows C library. With the same data, an intermediate result can differ from the one Windows computes in the last digit of its binary representation. Listings with the usual decimal places (for example, 3 linear and 4 angular decimal places) do not show that difference.

The computations that use crskit, for example those of the EPSG formulas, those of the EPSG catalog reference systems and the KML export, are not a port of the Windows engine. The "Geodetic formulas and EPSG reference systems" section of this page describes how they differ from Topcal21 for Windows.

## What to do about an unavailable function

If a missing function is necessary for a job, use Topcal21 for Windows with the same files. To tell us about a function you miss, create a [technical support ticket](soporte-tecnico.md).
