# Preferences, instruments and reference systems
<!-- id: topcal21-web-preferencias -->
<!-- origen: 3861eebc024b1c52a3f23b6e170abf56495bd59b -->

The preferences, the surveying instruments, the reference systems, the code library and the symbol library of each user are stored in the `.topcal21` folder of the file space. "My files" does not show that folder and rejects operations on it. The workspace dialog boxes edit those files: those of preferences, instruments and reference systems are described on this page and those of the sketch, in [Sketches](croquis.md#sketch-preferences). When the website creates the file space of a user, it copies into that folder an initial list of instruments and reference systems and a code library. While the folder does not contain `Simbolos.dat`, the website uses the symbol library that is installed with Topcal21 and writes it to `Simbolos.dat` when the user accepts the "Symbols library" dialog box.

| Data | File in the `.topcal21` folder | Dialog box |
|---|---|---|
| Preferences, sketch preferences and drawing code list | `Preferencias.json` | Edit › Preferences..., Edit › Preferences of sketch... and Edit › Drawing codes list... |
| Surveying instruments | `Instrumentos.dat` | Edit › Topographic instruments... (**Instrum** button) |
| Reference systems | `Sistema de Referencia.dat` | Edit › Reference systems... (**RefSist** button) |
| Sketching code library | `Libreria de Codigos.ini` | Edit › Sketching codes list... (**Sketches** button) |
| Symbol library | `Simbolos.dat` | Edit › Symbols library... (**SimbLib** button) |

## Preferences

**Edit › Preferences...** opens the "Preferences" dialog box, which works like the dialog box of [Topcal21 for Windows](../menus-de-la-aplicacion/menu-editar.md) with these options:

* **Data default folder**: the folder of "My files" that the "New project" dialog box proposes as the location. The initial value is the root of "My files". The folder button opens the folder selector.
* **Automatically load the last project**: with the check box selected, the workspace opens the most recent project in **Recent projects** when you access `https://topcal21.ai` with a signed-in session without choosing a file. The check box is selected by default.
* **Show deleted records**: the check box appears selected and disabled because the website always shows deleted records.
* **Allow duplicate observations**: allows adding observations with the same station and the same target.
* **Setting HTML...**: opens the "Setting HTML output files" dialog box with the background color, the font and the **Bold** check box of listings in HTML (Hypertext Markup Language). The font name accepts letters, digits, spaces, periods, hyphens and underscores, up to 64 characters.
* **Viewer programs...**: disabled button, because the website shows the listings in the browser.
* **Data points shown** and **Data observations shown**: visible columns of each [grid](rejillas-de-puntos-y-de-visuales.md). By default, all columns are visible.
* **Default number of decimal places of the data**, for angular data (4 by default) and linear data (3 by default). The number of angular decimal places and the number of linear decimal places must be integers from 0 to 10, both ends included. New projects and files opened outside a project use these values; a project uses the decimal places of its "Project properties" dialog box.

**OK** saves `Preferencias.json`. If another process modified the file after you opened the dialog box, the website reports it and does not save. If `Preferencias.json` cannot be read, the dialog box does not save and shows an error message. If `Preferencias.json` cannot be read when the website saves the data of a wizard, the website shows a message with the **Reset the preferences** button, which, after a confirmation, replaces the file with the default values and deletes the last data saved by the wizards. With a suspended account, the dialog box does not let you save. **Exit** closes the dialog box without saving. The **Help** button of the dialog box opens, in a new tab, the page of this help that describes the dialog box.

The website does not use a dongle: the dialog box does not have the dongle search options.

## Topographic instruments

The "Topographic instruments" dialog box lists the instruments in `Instrumentos.dat` and shows the features of the chosen instrument: angle accuracy, magnification and level sensitivity of the theodolite, and the accuracy of the distance meter. The **Edit...**, **New...**, **Duplicate...** and **Delete...** buttons work as in [Topcal21 for Windows](../otros-comandos/instrumentos-topograficos/README.md). A double-click on an instrument edits it.

## Reference systems

The "Reference systems" dialog box lists the systems in `Sistema de Referencia.dat` and shows the projection features of the chosen system. The **Edit...**, **New...**, **Duplicate...** and **Delete...** buttons work as in [Topcal21 for Windows](../otros-comandos/sistemas-de-referencia/README.md).

The **From EPSG...** button, between **New...** and **Duplicate...**, creates a reference system from the EPSG catalog. Topcal21 for Windows has the same button; see [Reference systems](../otros-comandos/sistemas-de-referencia/listado-de-sistemas-de-referencia.md). See [EPSG catalog reference systems](sistemas-de-referencia-epsg.md).

## Saving, importing and downloading

In both dialog boxes, changes are saved only when you click **OK**; **Exit** discards the changes. **OK** writes the `.dat` file. If another process modified the file after you opened the dialog box, the website shows a message and does not write.

* **Import from the desktop version…** loads a `.dat` file from the user's computer, for example the `Instrumentos.dat` or `Sistema de Referencia.dat` of Topcal21 for Windows.
* **Download** downloads the saved `.dat` file, to use it in Topcal21 for Windows.
