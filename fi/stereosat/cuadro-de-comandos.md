# Komentoruutu
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

Komentoruudusta voi suorittaa minkä tahansa StereoSatin komennon kirjoittamalla sen nimen, myös komennot,
joilla ei ole painiketta. Ruutu avautuu Enter-näppäimellä, joka on sen oletuspikanäppäin.

![Komentoruutu, jossa näkyvät kirjoitettaessa ”zoom” tulevat ehdotukset](../images/stereosat-cuadro-de-comandos.png)

## Komennon suorittaminen

1. Paina Enter. Ruutu näyttää aiemmin suoritetut komennot, viimeisimmän ensin, ja sen nimi on jo
   kirjoitettuna.
2. Kirjoita komennon nimi tai osa nimestä tai otsikosta. Kirjainkoolla tai tarkkeilla ei ole merkitystä.
3. Valitse ehdotus, jos niitä on useita.
4. Paina Enter tai ”Suorita”. Sulje suorittamatta komentoa painamalla Esc tai ”Peruuta”.

Ruutu jää auki ja näyttää viestin kahdessa tapauksessa: ”Yksikään komento ei vastaa hakua ”…”.” ja
”Komentoa ”…” ei voi suorittaa nyt. Tarkista, että sen tarvitsema kuva tai stereokuvapari on avoinna.”.
StereoSat muistaa enintään 50 suoritettua komentoa.

Enter ja muut pikanäppäimet eivät toimi, kun tekstikenttään kirjoitetaan tai valintaikkuna tai valikko on
avoinna. Poikkeuksena on komennon `help` pikanäppäin, josta kerrotaan kohdassa
[Pikanäppäimet](configuracion/atajos.md).

## Komennot

| Nimi | Otsikko | Pikanäppäin | Sivu |
|---|---|---|---|
| `command_box` | ”Komentoruutu” | Enter | Tämä sivu |
| `settings` | ”Asetukset…” | | [Asetukset](configuracion/README.md) |
| `store` | ”Kauppa” | | [Kauppa](tienda.md) |
| `help` | ”Ohje” | F1 | [Ohje F1-näppäimellä](README.md#ohje-f1-näppäimellä) |
| `first_run_tutorial` | ”Näytä opastus” | | [Aloittaminen](primeros-pasos.md) |
| `support_ticket` | ”Luo tukipyyntö” | | [Ongelmasta ilmoittaminen](configuracion/acerca-de.md#ongelmasta-ilmoittaminen) |
| `open_image` | ”Avaa kuva…” | | [Kuvien avaaminen](abrir-imagenes.md) |
| `open_pair` | ”Avaa stereokuvapari…” | | [Kuvien avaaminen](abrir-imagenes.md) |
| `open_image_from_url` | ”Avaa kuva URL-osoitteesta…” | | [Kuvien avaaminen](abrir-imagenes.md) |
| `open_pair_from_url` | ”Avaa stereokuvapari URL-osoitteesta…” | | [Kuvien avaaminen](abrir-imagenes.md) |
| `capture_mouse` | ”Siirrä kuvaa hiirellä” | Välilyönti | [Hiiri](pestana-inicio/raton.md) |
| `project_z` | ”Projisoi Z” | | [Hiiri](pestana-inicio/raton.md) |
| `zoomin` | ”Lähennä” | Page Down | [Zoomaus](pestana-inicio/zoom.md) |
| `zoomout` | ”Loitonna” | Page Up | [Zoomaus](pestana-inicio/zoom.md) |
| `zoome` | ”Näytä koko kuva” | F3 | [Zoomaus](pestana-inicio/zoom.md) |
| `zoom1x1` | ”Zoomaus 1x1” | F4 | [Zoomaus](pestana-inicio/zoom.md) |
| `go_to_origin_point` | ”Siirry alkupisteeseen” | | [Siirry](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | ”Siirry koordinaatteihin” | | [Siirry](pestana-inicio/ir-a.md) |
| `open_google_maps` | ”Google Maps” | | [Kartta](pestana-inicio/mapa.md) |
| `open_google_street_view` | ”Google Street View” | | [Kartta](pestana-inicio/mapa.md) |
| `open_google_earth` | ”Google Earth” | | [Kartta](pestana-inicio/mapa.md) |
| `open_bing_maps` | ”Bing Maps” | | [Kartta](pestana-inicio/mapa.md) |
| `open_openstreetmap` | ”OpenStreetMap” | | [Kartta](pestana-inicio/mapa.md) |
| `open_sigpac` | ”SIGPAC” | | [Kartta](pestana-inicio/mapa.md) |
| `sbs_glasses` | ”SBS-stereo” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | ”Full SBS (ei vaakasuuntaista puristusta)” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | ”Half SBS (vaakaskaalaus 50 %)” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | ”VR-ikkuna” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | ”Keskitä VR-ikkuna uudelleen” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | ”Pohjoinen yläpuoliskossa” | | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | ”Nosta oikeaa kuvaa” | Vaihto + Page Up | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | ”Laske oikeaa kuvaa” | Vaihto + Page Down | [Stereokatselu](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | ”Laske DSM” | | [DSM ja tiheä pistepilvi](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | ”Laske ortokuva” | | [Ortokuva](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | ”RPC-blokkitasoitus” | | [RPC-blokkitasoitus](extensiones/ajuste-en-bloque-de-rpc.md) |

Kolme viimeistä ovat käytettävissä vain, kun niiden [laajennus](extensiones/README.md) on asennettu. Taulukon
pikanäppäimet ovat oletuspikanäppäimiä; niitä voi muuttaa kohdassa
[”Pikanäppäimet”](configuracion/atajos.md). Taulukossa DSM tarkoittaa digitaalista pintamallia, RPC
rationaalisten polynomien kertoimia ja SBS rinnakkaista asettelua.
