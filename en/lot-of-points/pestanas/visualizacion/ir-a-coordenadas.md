# Go to coordinates
<!-- id: lop.view.go-to-coordinates -->
<!-- origen: 0e9e5bf4dcbd48c2aa9f9bc2bfe1386bbbbdefea -->

**Go to coordinates** moves the camera to look at the point at given coordinates of the document and marks that point with a cross. The button is in the **Camera** group of the [Visualization tab](README.md) and needs an open cloud.

## Usage

1. Click **Go to coordinates**.
2. Type the coordinates `X Y` or `X Y Z`, separated by spaces, tabs, line breaks, commas or semicolons. Use the period as the decimal separator.
3. Click **OK**.

If you omit `Z`, Lot Of Points uses the `Z` of a reference point of the first cloud or, if there is no reference point, the middle `Z` of the document. The camera stays at the distance set in **Distance to the selected point at which the camera is to be positioned** (10 cloud units by default).

The command stays active while the cross is visible. The status bar shows the coordinates of the point and the message "Press Esc to remove the cross." Press `Esc` to remove the cross and finish. The **Cancel** button of the dialog ends the command.

If the text does not contain 2 or 3 numbers, the dialog shows "Expected 2 or 3 numbers (X Y Z) and found" followed by the count of numbers in the text.

## Point files

The **Open points file...** button loads a `.txt` or `.csv` text file with one point per line, with the format `name x y z [description]`. The separators are space, tab, comma, semicolon and the equals sign. Select a row to copy the coordinates of the point to the box. Lot Of Points remembers the file between runs and reads it again.
