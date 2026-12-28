# Quadre d'ordres
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

El quadre d'ordres permet executar qualsevol ordre de StereoSat escrivint-ne el nom, incloses les que no
tenen botó. S'obre amb la tecla Retorn, que és la seva drecera per defecte.

![Quadre d'ordres amb els suggeriments que apareixen en escriure «zoom»](../images/stereosat-cuadro-de-comandos.png)

## Executar una ordre

1. Prem Retorn. El quadre mostra les ordres que has executat abans, amb la més recent primer i amb aquest
   nom ja escrit.
2. Escriu el nom de l'ordre, o una part del nom o del títol. No es tenen en compte les majúscules ni els
   accents.
3. Selecciona un suggeriment si n'hi ha més d'un.
4. Prem Retorn o «Executa». Per tancar sense executar, prem Esc o «Cancel·la».

El quadre continua obert amb un missatge en dos casos: «Cap ordre coincideix amb «…».» i «L'ordre «…» no
es pot executar ara. Comprova que la imatge o el parell estereoscòpic que necessita estiguin oberts.».
StereoSat recorda fins a 50 ordres executades.

Retorn i les altres dreceres no tenen efecte mentre escrius en un camp de text o hi ha un quadre o un menú
obert. L'excepció és la drecera de l'ordre `help`, explicada a [Dreceres de teclat](configuracion/atajos.md).

## Ordres

| Nom | Títol | Drecera | Pàgina |
|---|---|---|---|
| `command_box` | «Quadre d'ordres» | Retorn | Aquesta pàgina |
| `settings` | «Configuració…» | | [Configuració](configuracion/README.md) |
| `store` | «Botiga» | | [Botiga](tienda.md) |
| `help` | «Ajuda» | F1 | [Ajuda amb la tecla F1](README.md#ajuda-amb-la-tecla-f1) |
| `first_run_tutorial` | «Mostra el tutorial» | | [Primers passos](primeros-pasos.md) |
| `support_ticket` | «Crea un ticket de suport» | | [Informar d'un problema](configuracion/acerca-de.md#informar-dun-problema) |
| `open_image` | «Obre imatge…» | | [Obrir imatges](abrir-imagenes.md) |
| `open_pair` | «Obre parell estereoscòpic…» | | [Obrir imatges](abrir-imagenes.md) |
| `open_image_from_url` | «Obre imatge des d'un URL…» | | [Obrir imatges](abrir-imagenes.md) |
| `open_pair_from_url` | «Obre parell des d'un URL…» | | [Obrir imatges](abrir-imagenes.md) |
| `capture_mouse` | «Mou la imatge amb el ratolí» | Espai | [Ratolí](pestana-inicio/raton.md) |
| `project_z` | «Projecta Z» | | [Ratolí](pestana-inicio/raton.md) |
| `zoomin` | «Amplia» | Av Pàg | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | «Redueix» | Re Pàg | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | «Zoom extensió» | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | «Zoom 1x1» | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | «Vés a l'origen» | | [Vés a](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | «Vés a coordenades» | | [Vés a](pestana-inicio/ir-a.md) |
| `open_google_maps` | «Google Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_street_view` | «Google Street View» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_earth` | «Google Earth» | | [Mapa](pestana-inicio/mapa.md) |
| `open_bing_maps` | «Bing Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_openstreetmap` | «OpenStreetMap» | | [Mapa](pestana-inicio/mapa.md) |
| `open_sigpac` | «SIGPAC» | | [Mapa](pestana-inicio/mapa.md) |
| `sbs_glasses` | «Estèreo SBS» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | «Full SBS (sense compressió horitzontal)» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | «Half SBS (escala horitzontal del 50 %)» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | «Finestra d'RV» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | «Recentra la finestra d'RV» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | «Nord a la meitat superior» | | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | «Apuja la imatge dreta» | Maj + Re Pàg | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | «Abaixa la imatge dreta» | Maj + Av Pàg | [Visió estereoscòpica](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | «Calcula MDS» | | [MDS i núvol dens](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | «Calcula ortofoto» | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | «Ajust en bloc d'RPC» | | [Ajust en bloc d'RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Les tres últimes només estan disponibles amb la seva [extensió](extensiones/README.md) instal·lada. Les dreceres de la taula
són les dreceres per defecte; pots canviar-les a [«Dreceres de teclat»](configuracion/atajos.md). A la
taula, MDS és el model digital de superfícies, RPC són els coeficients polinòmics racionals i SBS és la
disposició costat a costat.
