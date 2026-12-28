# Kommandoruta
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

I kommandorutan kan du köra alla kommandon i StereoSat genom att skriva deras namn, även de som saknar
knapp. Den öppnas med Enter, som är dess standardkortkommando.

![Kommandorutan med förslagen som visas när du skriver ”zoom”](../images/stereosat-cuadro-de-comandos.png)

## Köra ett kommando

1. Tryck på Enter. Rutan visar de kommandon du har kört tidigare, det senaste först, med dess
   namn redan ifyllt.
2. Skriv kommandots namn, eller en del av namnet eller titeln. Sökningen skiljer inte mellan stora och små
   bokstäver och bortser från accenter.
3. Välj ett förslag om det finns flera.
4. Tryck på Enter eller ”Kör”. Stäng utan att köra genom att trycka på Esc eller ”Avbryt”.

Rutan förblir öppen med ett meddelande i två fall: ”Inget kommando matchar ”…”.” och ”Kommandot ”…” kan
inte köras nu. Kontrollera att bilden eller stereoparet som kommandot behöver är öppet.”.
StereoSat kommer ihåg upp till 50 körda kommandon.

Enter och övriga kortkommandon fungerar inte medan du skriver i en textruta eller när en dialogruta eller meny
är öppen. Undantaget är kortkommandot för `help`, som förklaras under [Kortkommandon](configuracion/atajos.md).

## Kommandon

| Namn | Titel | Kortkommando | Sida |
|---|---|---|---|
| `command_box` | ”Kommandoruta” | Enter | Den här sidan |
| `settings` | ”Inställningar…” | | [Inställningar](configuracion/README.md) |
| `store` | ”Butik” | | [Butik](tienda.md) |
| `help` | ”Hjälp” | F1 | [Hjälp med F1-tangenten](README.md#hjälp-med-tangenten-f1) |
| `first_run_tutorial` | ”Visa Kom igång” | | [Kom igång](primeros-pasos.md) |
| `support_ticket` | ”Skapa supportärende” | | [Rapportera ett problem](configuracion/acerca-de.md#rapportera-ett-problem) |
| `open_image` | ”Öppna bild…” | | [Öppna bilder](abrir-imagenes.md) |
| `open_pair` | ”Öppna stereopar…” | | [Öppna bilder](abrir-imagenes.md) |
| `open_image_from_url` | ”Öppna bild från URL…” | | [Öppna bilder](abrir-imagenes.md) |
| `open_pair_from_url` | ”Öppna stereopar från URL…” | | [Öppna bilder](abrir-imagenes.md) |
| `capture_mouse` | ”Flytta bilden med musen” | Blanksteg | [Mus](pestana-inicio/raton.md) |
| `project_z` | ”Projicera Z” | | [Mus](pestana-inicio/raton.md) |
| `zoomin` | ”Zooma in” | Page Down | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | ”Zooma ut” | Page Up | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | ”Visa hela bilden” | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | ”Zoom 1x1” | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | ”Gå till startpunkten” | | [Gå till](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | ”Gå till koordinater” | | [Gå till](pestana-inicio/ir-a.md) |
| `open_google_maps` | ”Google Maps” | | [Karta](pestana-inicio/mapa.md) |
| `open_google_street_view` | ”Google Street View” | | [Karta](pestana-inicio/mapa.md) |
| `open_google_earth` | ”Google Earth” | | [Karta](pestana-inicio/mapa.md) |
| `open_bing_maps` | ”Bing Maps” | | [Karta](pestana-inicio/mapa.md) |
| `open_openstreetmap` | ”OpenStreetMap” | | [Karta](pestana-inicio/mapa.md) |
| `open_sigpac` | ”SIGPAC” | | [Karta](pestana-inicio/mapa.md) |
| `sbs_glasses` | ”SBS-stereo” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | ”Full SBS (ingen horisontell komprimering)” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | ”Half SBS (50 % horisontell skala)” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | ”VR-fönster” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | ”Centrera VR-fönstret igen” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | ”Norr i övre halvan” | | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | ”Flytta höger bild uppåt” | Skift + Page Up | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | ”Flytta höger bild nedåt” | Skift + Page Down | [Stereoskopisk visning](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | ”Beräkna DSM” | | [DSM och tätt punktmoln](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | ”Beräkna ortofoto” | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | ”Blockutjämning av RPC” | | [Blockutjämning av RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

De tre sista finns bara när respektive [tillägg](extensiones/README.md) är installerat. Kortkommandona i tabellen
är standardkortkommandon; du kan ändra dem under [”Kortkommandon”](configuracion/atajos.md). I
tabellen står DSM för digital ytmodell, RPC för rationella polynomkoefficienter och SBS för
layouten sida vid sida.
