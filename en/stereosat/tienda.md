# Store
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

The “Store” panel installs [extensions](extensiones/README.md) from
stereosat.xyz that add features to StereoSat. By default, the panel is hidden at the right edge of the window. Open it using its “Store” tab or
the `store` command in the [command box](cuadro-de-comandos.md). It requires an Internet connection.

![“Store” panel with the list of extensions and the details page for one of them](../images/stereosat-tienda.png)

## The list and the details page

The list separates “Installed” and “Available” extensions. Selecting an extension opens its details page, with
“Details”, “Instructions”, and “What's new” tabs.

| Control | Action |
|---|---|
| “Search extensions” | Filters the list |
| “Find with an access code” | Shows a hidden extension using the code of 20 letters and digits, or the link, sent to you by its developer |
| “Refresh the catalog” | Downloads the list again |
| “Cancel the current operation” | Stops the download or installation |
| “Close details” | Returns to the list |
| “View the page on stereosat.xyz” | Opens the page in your browser |

## Install an extension

1. Select the extension.
2. Click “Install”.
3. Confirm in the “Install …” dialog. The extension runs code on your computer with the same permissions as
   StereoSat; Digi21 reviews each version before publishing it.
4. Close StereoSat and reopen it. Extensions load at startup.

Extensions are installed in `%LOCALAPPDATA%\StereoSat\extensions`.

## License and demo

A paid extension requires a license for its module to be activated on this computer
(see [“Licenses”](configuracion/licencias.md)). Some offer a free demo for a set number
of days.

1. Select the extension.
2. Click “Request a demo”.
3. If the “This computer is not activated” dialog appears, continue: StereoSat opens the registration page in your
   browser and shows the code in the “Licenses” section. Approve the registration. StereoSat requests the
   demo again.
4. If the extension is not installed, install it. Restart StereoSat.

Each account and each computer can have only one demo per module.

If you run a command from a paid extension without a license for that extension, StereoSat shows “License required” with the “Open the
Store” button.

## Update and uninstall

StereoSat checks for new versions and shows a notice over the image with the “Open the Store” button.
To update, click “Install version …” and restart StereoSat. To remove an extension, click
“Uninstall”.

Install beta (test) versions using “Install beta version …”. Click “Return to stable version …”
to replace the extension's installed beta version with its stable version.

## Common messages

| Message | What to do |
|---|---|
| “The store catalog or the withdrawn versions list could not be downloaded from stereosat.xyz.” | Check your connection and click “Refresh the catalog” |
| “Requires StereoSat … or later” | Click “Update StereoSat in the Microsoft Store” |
| “The downloaded package does not match the signed manifest; it has not been installed.” | Install the extension again |
| “Version … was released after your license's support ended (…)” | Renew support or purchase a new license |
| “License activated. Restart StereoSat to load the extension.” | Restart StereoSat |
