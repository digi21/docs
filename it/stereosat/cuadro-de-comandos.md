# Casella dei comandi
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

La casella dei comandi permette di eseguire qualsiasi comando di StereoSat digitandone il nome, anche se
non ha un pulsante. Si apre con il tasto Invio, la scorciatoia predefinita.

![Casella dei comandi con i suggerimenti che compaiono digitando «zoom»](../images/stereosat-cuadro-de-comandos.png)

## Eseguire un comando

1. Premi Invio. La casella mostra i comandi che hai già eseguito, dal più recente, con il nome di
   quest'ultimo già inserito.
2. Digita il nome del comando, oppure parte del nome o del titolo. Maiuscole e accenti non fanno
   differenza.
3. Se vengono proposti più suggerimenti, selezionane uno.
4. Premi Invio o «Esegui». Per chiudere senza eseguire il comando, premi Esc o «Annulla».

La casella rimane aperta con un messaggio in due casi: «Nessun comando corrisponde a «…».» e «Il comando «…» non
può essere eseguito ora. Verifica che l'immagine o la coppia stereoscopica di cui ha bisogno sia aperta.».
StereoSat ricorda fino a 50 comandi eseguiti.

Invio e le altre scorciatoie non hanno effetto mentre scrivi in una casella di testo o quando è aperta una
finestra di dialogo o un menu. Fa eccezione la scorciatoia del comando `help`, come spiegato in
[Scorciatoie da tastiera](configuracion/atajos.md).

## Comandi

| Nome | Titolo | Scorciatoia | Pagina |
|---|---|---|---|
| `command_box` | «Casella dei comandi» | Invio | Questa pagina |
| `settings` | «Impostazioni…» | | [Impostazioni](configuracion/README.md) |
| `store` | «Negozio» | | [Negozio](tienda.md) |
| `help` | «Guida» | F1 | [Guida con il tasto F1](README.md#aiuto-con-il-tasto-f1) |
| `first_run_tutorial` | «Mostra il tutorial» | | [Primi passi](primeros-pasos.md) |
| `support_ticket` | «Crea un ticket di supporto» | | [Segnalare un problema](configuracion/acerca-de.md#segnalare-un-problema) |
| `open_image` | «Apri immagine…» | | [Aprire immagini](abrir-imagenes.md) |
| `open_pair` | «Apri coppia stereoscopica…» | | [Aprire immagini](abrir-imagenes.md) |
| `open_image_from_url` | «Apri immagine da URL…» | | [Aprire immagini](abrir-imagenes.md) |
| `open_pair_from_url` | «Apri coppia stereoscopica da URL…» | | [Aprire immagini](abrir-imagenes.md) |
| `capture_mouse` | «Sposta immagine con il mouse» | Spazio | [Mouse](pestana-inicio/raton.md) |
| `project_z` | «Proietta Z» | | [Mouse](pestana-inicio/raton.md) |
| `zoomin` | «Zoom avanti» | Pag giù | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | «Zoom indietro» | Pag su | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | «Zoom estensioni» | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | «Zoom 1x1» | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | «Vai all'origine» | | [Vai a](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | «Vai alle coordinate» | | [Vai a](pestana-inicio/ir-a.md) |
| `open_google_maps` | «Google Maps» | | [Mappa](pestana-inicio/mapa.md) |
| `open_google_street_view` | «Google Street View» | | [Mappa](pestana-inicio/mapa.md) |
| `open_google_earth` | «Google Earth» | | [Mappa](pestana-inicio/mapa.md) |
| `open_bing_maps` | «Bing Maps» | | [Mappa](pestana-inicio/mapa.md) |
| `open_openstreetmap` | «OpenStreetMap» | | [Mappa](pestana-inicio/mapa.md) |
| `open_sigpac` | «SIGPAC» | | [Mappa](pestana-inicio/mapa.md) |
| `sbs_glasses` | «Stereo SBS» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | «Full SBS (senza compressione orizzontale)» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | «Half SBS (scala orizzontale al 50%)» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | «Finestra VR» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | «Ricentra finestra VR» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | «Nord nella metà superiore» | | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | «Alza immagine destra» | Maiusc + Pag su | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | «Abbassa immagine destra» | Maiusc + Pag giù | [Visione stereoscopica](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | «Calcola DSM» | | [DSM e nuvola densa](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | «Calcola ortofoto» | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | «Compensazione a blocchi RPC» | | [Compensazione a blocchi RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Gli ultimi tre sono disponibili solo se è installata la relativa [estensione](extensiones/README.md). Le scorciatoie nella tabella
sono quelle predefinite; puoi modificarle in [«Scorciatoie da tastiera»](configuracion/atajos.md). Nella
tabella, DSM indica il modello digitale delle superfici, RPC i coefficienti polinomiali razionali e SBS la
disposizione affiancata.
