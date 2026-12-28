# Cuadro de comandos
<!-- id: stereosat.command-box -->

El cuadro de comandos ejecuta cualquier comando de StereoSat escribiendo su nombre, incluidos los que no
tienen botón. Se abre con la tecla Intro, que es su atajo por defecto.

![Cuadro de comandos con las sugerencias que aparecen al escribir «zoom»](../images/stereosat-cuadro-de-comandos.png)

## Ejecutar un comando

1. Pulsa Intro. El cuadro muestra los comandos que has ejecutado antes, el más reciente primero, con ese
   nombre ya escrito.
2. Escribe el nombre del comando, o parte del nombre o del título. No importan las mayúsculas ni los
   acentos.
3. Selecciona una sugerencia si hay varias.
4. Pulsa Intro o «Ejecutar». Para cerrar sin ejecutar, pulsa Esc o «Cancelar».

El cuadro sigue abierto con un mensaje en dos casos: «Ningún comando coincide con «…».» y «El comando «…» no
se puede ejecutar ahora. Comprueba que la imagen o el par estereoscópico que necesita estén abiertos.».
StereoSat recuerda hasta 50 comandos ejecutados.

Intro y los demás atajos no actúan mientras escribes en una caja de texto o hay un cuadro o un menú
abierto. La excepción es el atajo del comando `help`, explicada en [Atajos de teclado](configuracion/atajos.md).

## Comandos

| Nombre | Título | Atajo | Página |
|---|---|---|---|
| `command_box` | «Cuadro de comandos» | Intro | Esta página |
| `settings` | «Configuración…» | | [Configuración](configuracion/README.md) |
| `store` | «Tienda» | | [Tienda](tienda.md) |
| `help` | «Ayuda» | F1 | [Ayuda con la tecla F1](README.md#ayuda-con-la-tecla-f1) |
| `first_run_tutorial` | «Ver el tutorial» | | [Primeros pasos](primeros-pasos.md) |
| `support_ticket` | «Crear un ticket de soporte técnico» | | [Informar de un problema](configuracion/acerca-de.md#informar-de-un-problema) |
| `open_image` | «Abrir imagen…» | | [Abrir imágenes](abrir-imagenes.md) |
| `open_pair` | «Abrir par estereoscópico…» | | [Abrir imágenes](abrir-imagenes.md) |
| `open_image_from_url` | «Abrir imagen desde una URL…» | | [Abrir imágenes](abrir-imagenes.md) |
| `open_pair_from_url` | «Abrir un par desde una URL…» | | [Abrir imágenes](abrir-imagenes.md) |
| `capture_mouse` | «Mover la imagen con el ratón» | Espacio | [Ratón](pestana-inicio/raton.md) |
| `project_z` | «Proyectar Z» | | [Ratón](pestana-inicio/raton.md) |
| `zoomin` | «Ampliar» | Av Pág | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | «Reducir» | Re Pág | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | «Zoom extendido» | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | «Zoom 1x1» | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | «Ir a origen» | | [Ir a](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | «Ir a coordenadas» | | [Ir a](pestana-inicio/ir-a.md) |
| `open_google_maps` | «Google Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_street_view` | «Google Street View» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_earth` | «Google Earth» | | [Mapa](pestana-inicio/mapa.md) |
| `open_bing_maps` | «Bing Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_openstreetmap` | «OpenStreetMap» | | [Mapa](pestana-inicio/mapa.md) |
| `open_sigpac` | «SIGPAC» | | [Mapa](pestana-inicio/mapa.md) |
| `sbs_glasses` | «Estéreo SBS» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | «Full SBS (sin compresión horizontal)» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | «Half SBS (escala horizontal del 50 %)» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | «Ventana de RV» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | «Recentrar la ventana de RV» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | «Norte en la mitad superior» | | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | «Subir la imagen derecha» | Mayús + Re Pág | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | «Bajar la imagen derecha» | Mayús + Av Pág | [Visión estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | «Calcular MDS» | | [MDS y nube densa](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | «Calcular ortofoto» | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | «Ajuste en bloque de RPC» | | [Ajuste en bloque de RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Los tres últimos existen solo con su [extensión](extensiones/README.md) instalada. Los atajos de la tabla
son los atajos por defecto; puedes cambiarlos en [«Atajos de teclado»](configuracion/atajos.md). En la
tabla, MDS es el modelo digital de superficies, RPC son los coeficientes polinómicos racionales y SBS es la
disposición lado a lado.
