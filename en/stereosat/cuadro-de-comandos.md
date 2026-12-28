# Command box
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

The command box lets you run any StereoSat command by typing its name, including commands that have no
button. Press Enter to open it; this is its default shortcut.

![Command box with the suggestions shown when typing “zoom”](../images/stereosat-cuadro-de-comandos.png)

## Run a command

1. Press Enter. The box shows commands you have run before, with the most recent first and its
   name already entered.
2. Type the command name, or part of its name or title. Case and
   accents do not matter.
3. Select a suggestion if there is more than one.
4. Press Enter or “Run”. To close without running a command, press Esc or “Cancel”.

The box stays open with a message in two cases: “No command matches ‘…’.” and “The command ‘…’
cannot run now. Check that the image or stereo pair it needs is open.”
StereoSat remembers up to 50 commands you have run.

Enter and other shortcuts do not work while you are typing in a text box or while a dialog or menu
is open. The exception is the shortcut for the `help` command, explained in [Keyboard shortcuts](configuracion/atajos.md).

## Commands

| Name | Title | Shortcut | Page |
|---|---|---|---|
| `command_box` | “Command box” | Enter | This page |
| `settings` | “Settings…” | | [Settings](configuracion/README.md) |
| `store` | “Store” | | [Store](tienda.md) |
| `help` | “Help” | F1 | [Help with the F1 key](README.md#help-with-the-f1-key) |
| `first_run_tutorial` | “Show the tutorial” | | [Getting started](primeros-pasos.md) |
| `support_ticket` | “Create support ticket” | | [Report a problem](configuracion/acerca-de.md#report-a-problem) |
| `open_image` | “Open image…” | | [Open images](abrir-imagenes.md) |
| `open_pair` | “Open stereo pair…” | | [Open images](abrir-imagenes.md) |
| `open_image_from_url` | “Open image from URL…” | | [Open images](abrir-imagenes.md) |
| `open_pair_from_url` | “Open stereo pair from URL…” | | [Open images](abrir-imagenes.md) |
| `capture_mouse` | “Move image with mouse” | Space | [Mouse](pestana-inicio/raton.md) |
| `project_z` | “Project Z” | | [Mouse](pestana-inicio/raton.md) |
| `zoomin` | “Zoom in” | Page Down | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | “Zoom out” | Page Up | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | “Zoom extents” | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | “Zoom 1x1” | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | “Go to origin” | | [Go to](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | “Go to coordinates” | | [Go to](pestana-inicio/ir-a.md) |
| `open_google_maps` | “Google Maps” | | [Map](pestana-inicio/mapa.md) |
| `open_google_street_view` | “Google Street View” | | [Map](pestana-inicio/mapa.md) |
| `open_google_earth` | “Google Earth” | | [Map](pestana-inicio/mapa.md) |
| `open_bing_maps` | “Bing Maps” | | [Map](pestana-inicio/mapa.md) |
| `open_openstreetmap` | “OpenStreetMap” | | [Map](pestana-inicio/mapa.md) |
| `open_sigpac` | “SIGPAC” | | [Map](pestana-inicio/mapa.md) |
| `sbs_glasses` | “SBS Stereo” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | “Full SBS (no horizontal compression)” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | “Half SBS (50% horizontal scale)” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | “VR window” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | “Recenter VR window” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | “North in upper half” | | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | “Raise right image” | Shift + Page Up | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | “Lower right image” | Shift + Page Down | [Stereo viewing](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | “Compute DSM” | | [DSM and dense point cloud](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | “Compute orthophoto” | | [Orthophoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | “RPC block adjustment” | | [RPC block adjustment](extensiones/ajuste-en-bloque-de-rpc.md) |

The last three commands are available only when their [extension](extensiones/README.md) is installed. The shortcuts in the table
are the defaults; you can change them in [“Keyboard shortcuts”](configuracion/atajos.md). In the
table, DSM stands for digital surface model, RPC stands for rational polynomial coefficients, and SBS means
side-by-side layout.
