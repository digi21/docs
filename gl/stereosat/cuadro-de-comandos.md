# Cadro de comandos
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

O cadro de comandos permite executar calquera comando de StereoSat escribindo o seu nome, incluídos os que non
teñen botón. Ábrese coa tecla Intro, que é o seu atallo por defecto.

![Cadro de comandos coas suxestións que aparecen ao escribir «zoom»](../images/stereosat-cuadro-de-comandos.png)

## Executar un comando

1. Preme Intro. O cadro mostra os comandos que executaches antes, co máis recente primeiro e co seu
   nome xa escrito.
2. Escribe o nome do comando, ou parte do nome ou do título. Non importan as maiúsculas nin os
   acentos.
3. Selecciona unha suxestión se hai varias.
4. Preme Intro ou «Executar». Para pechar sen executar, preme Esc ou «Cancelar».

O cadro segue aberto cunha mensaxe en dous casos: «Ningún comando coincide con «…».» e «O comando «…» non
se pode executar agora. Comproba que estea aberta a imaxe ou a parella estereoscópica que necesita.».
StereoSat lembra ata 50 comandos executados.

Intro e os demais atallos non actúan mentres escribes nunha caixa de texto ou hai un cadro ou un menú
aberto. A excepción é o atallo do comando `help`, explicada en [Atallos de teclado](configuracion/atajos.md).

## Comandos

| Nome | Título | Atallo | Páxina |
|---|---|---|---|
| `command_box` | «Cadro de comandos» | Intro | Esta páxina |
| `settings` | «Configuración…» | | [Configuración](configuracion/README.md) |
| `store` | «Tenda» | | [Tenda](tienda.md) |
| `help` | «Axuda» | F1 | [Axuda coa tecla F1](README.md#axuda-coa-tecla-f1) |
| `first_run_tutorial` | «Ver o titorial» | | [Primeiros pasos](primeros-pasos.md) |
| `support_ticket` | «Crear un ticket de soporte» | | [Informar dun problema](configuracion/acerca-de.md#informar-dun-problema) |
| `open_image` | «Abrir imaxe…» | | [Abrir imaxes](abrir-imagenes.md) |
| `open_pair` | «Abrir parella estereoscópica…» | | [Abrir imaxes](abrir-imagenes.md) |
| `open_image_from_url` | «Abrir imaxe desde un URL…» | | [Abrir imaxes](abrir-imagenes.md) |
| `open_pair_from_url` | «Abrir parella desde un URL…» | | [Abrir imaxes](abrir-imagenes.md) |
| `capture_mouse` | «Mover a imaxe co rato» | Espazo | [Rato](pestana-inicio/raton.md) |
| `project_z` | «Proxectar Z» | | [Rato](pestana-inicio/raton.md) |
| `zoomin` | «Ampliar» | Av Páx | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | «Reducir» | Re Páx | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | «Zoom extensión» | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | «Zoom 1x1» | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | «Ir á orixe» | | [Ir a](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | «Ir a coordenadas» | | [Ir a](pestana-inicio/ir-a.md) |
| `open_google_maps` | «Google Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_street_view` | «Google Street View» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_earth` | «Google Earth» | | [Mapa](pestana-inicio/mapa.md) |
| `open_bing_maps` | «Bing Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_openstreetmap` | «OpenStreetMap» | | [Mapa](pestana-inicio/mapa.md) |
| `open_sigpac` | «SIGPAC» | | [Mapa](pestana-inicio/mapa.md) |
| `sbs_glasses` | «Estéreo SBS» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | «Full SBS (sen compresión horizontal)» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | «Half SBS (escala horizontal do 50 %)» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | «Xanela de RV» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | «Recentrar a xanela de RV» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | «Norte na metade superior» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | «Subir a imaxe dereita» | Maiús + Re Páx | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | «Baixar a imaxe dereita» | Maiús + Av Páx | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | «Calcular MDS» | | [MDS e nube densa](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | «Calcular ortofoto» | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | «Axuste en bloque de RPC» | | [Axuste en bloque de RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Os tres últimos só existen coa súa [extensión](extensiones/README.md) instalada. Os atallos da táboa
son os atallos por defecto; podes cambialos en [«Atallos de teclado»](configuracion/atajos.md). Na
táboa, MDS é o modelo dixital de superficies, RPC son os coeficientes polinómicos racionais e SBS é a
disposición lado a lado.
