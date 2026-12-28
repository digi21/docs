# Befehlsfeld
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

Im Befehlsfeld können Sie jeden Befehl von StereoSat ausführen, indem Sie seinen Namen eingeben, auch
Befehle ohne Schaltfläche. Sie öffnen es mit der Eingabetaste, der standardmäßig zugewiesenen Tastenkombination.

![Befehlsfeld mit den Vorschlägen, die bei der Eingabe von „zoom“ erscheinen](../images/stereosat-cuadro-de-comandos.png)

## Einen Befehl ausführen

1. Drücken Sie die Eingabetaste. Das Befehlsfeld zeigt die bisher ausgeführten Befehle an, den zuletzt
   ausgeführten zuerst. Dessen Name ist bereits eingetragen.
2. Geben Sie den Namen des Befehls oder einen Teil des Namens oder Titels ein. Groß- und Kleinschreibung
   sowie Akzente spielen keine Rolle.
3. Wählen Sie einen Vorschlag aus, wenn mehrere angezeigt werden.
4. Drücken Sie die Eingabetaste oder klicken Sie auf „Ausführen“. Zum Schließen ohne Ausführung drücken Sie Esc oder klicken auf „Abbrechen“.

In zwei Fällen bleibt das Befehlsfeld mit einer Meldung geöffnet: „Kein Befehl entspricht ‚…‘.“ und „Der Befehl ‚…‘ kann jetzt nicht ausgeführt werden. Prüfen Sie, ob das benötigte Bild oder Stereopaar geöffnet ist.“
StereoSat merkt sich bis zu 50 ausgeführte Befehle.

Die Eingabetaste und die anderen Tastenkombinationen sind nicht aktiv, während Sie in ein Textfeld schreiben
oder ein Dialogfeld oder Menü geöffnet ist. Eine Ausnahme ist die Tastenkombination für den Befehl `help`,
wie unter [Tastenkombinationen](configuracion/atajos.md) beschrieben.

## Befehle

| Name | Titel | Tastenkombination | Seite |
|---|---|---|---|
| `command_box` | „Befehlsfeld“ | Eingabetaste | Diese Seite |
| `settings` | „Einstellungen…“ | | [Einstellungen](configuracion/README.md) |
| `store` | „Store“ | | [Store](tienda.md) |
| `help` | „Hilfe“ | F1 | [Hilfe mit der Taste F1](README.md#hilfe-mit-der-taste-f1) |
| `first_run_tutorial` | „Tutorial anzeigen“ | | [Erste Schritte](primeros-pasos.md) |
| `support_ticket` | „Support-Ticket erstellen“ | | [Ein Problem melden](configuracion/acerca-de.md#ein-problem-melden) |
| `open_image` | „Bild öffnen…“ | | [Bilder öffnen](abrir-imagenes.md) |
| `open_pair` | „Stereopaar öffnen…“ | | [Bilder öffnen](abrir-imagenes.md) |
| `open_image_from_url` | „Bild von URL öffnen…“ | | [Bilder öffnen](abrir-imagenes.md) |
| `open_pair_from_url` | „Stereopaar von URL öffnen…“ | | [Bilder öffnen](abrir-imagenes.md) |
| `capture_mouse` | „Bild mit Maus verschieben“ | Leertaste | [Maus](pestana-inicio/raton.md) |
| `project_z` | „Z projizieren“ | | [Maus](pestana-inicio/raton.md) |
| `zoomin` | „Vergrößern“ | Bild ab | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | „Verkleinern“ | Bild auf | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | „Zoom auf Ausdehnung“ | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | „Zoom 1x1“ | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | „Zum Ursprung“ | | [Gehe zu](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | „Zu Koordinaten“ | | [Gehe zu](pestana-inicio/ir-a.md) |
| `open_google_maps` | „Google Maps“ | | [Karte](pestana-inicio/mapa.md) |
| `open_google_street_view` | „Google Street View“ | | [Karte](pestana-inicio/mapa.md) |
| `open_google_earth` | „Google Earth“ | | [Karte](pestana-inicio/mapa.md) |
| `open_bing_maps` | „Bing Maps“ | | [Karte](pestana-inicio/mapa.md) |
| `open_openstreetmap` | „OpenStreetMap“ | | [Karte](pestana-inicio/mapa.md) |
| `open_sigpac` | „SIGPAC“ | | [Karte](pestana-inicio/mapa.md) |
| `sbs_glasses` | „SBS-Stereo“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | „Full SBS (ohne horizontale Stauchung)“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | „Half SBS (horizontale Skalierung 50 %)“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | „VR-Fenster“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | „VR-Fenster zentrieren“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | „Norden in oberer Hälfte“ | | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | „Rechtes Bild anheben“ | Umschalt + Bild auf | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | „Rechtes Bild absenken“ | Umschalt + Bild ab | [Stereobetrachtung](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | „DOM berechnen“ | | [DOM und dichte Punktwolke](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | „Orthofoto berechnen“ | | [Orthofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | „RPC-Blockausgleichung“ | | [RPC-Blockausgleichung](extensiones/ajuste-en-bloque-de-rpc.md) |

Die letzten drei Befehle sind nur verfügbar, wenn die zugehörige [Erweiterung](extensiones/README.md) installiert ist.
Die Tastenkombinationen in der Tabelle sind die Standardbelegungen; Sie können sie unter
[„Tastenkombinationen“](configuracion/atajos.md) ändern. In der Tabelle steht DOM für digitales Oberflächenmodell,
RPC für rationale Polynomkoeffizienten und SBS für die Anordnung nebeneinander.
