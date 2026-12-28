# Caixa de comandos
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

A caixa de comandos permite executar qualquer comando do StereoSat escrevendo o seu nome, incluindo os que não
têm botão. Abre-se com a tecla Enter, que é o seu atalho predefinido.

![Caixa de comandos com as sugestões que aparecem ao escrever «zoom»](../images/stereosat-cuadro-de-comandos.png)

## Executar um comando

1. Prima Enter. A caixa mostra os comandos que já executou, com o mais recente em primeiro lugar e com esse
   nome já preenchido.
2. Escreva o nome do comando, ou parte do nome ou do título. As maiúsculas e os
   acentos não fazem diferença.
3. Selecione uma sugestão se houver várias.
4. Prima Enter ou «Executar». Para fechar sem executar, prima Esc ou «Cancelar».

A caixa mantém-se aberta com uma mensagem em dois casos: «Nenhum comando corresponde a “…” .» e «Não é possível executar agora o comando “…” . Verifique se a imagem ou o par estereoscópico de que necessita estão abertos.».
O StereoSat guarda até 50 comandos executados.

A tecla Enter e os restantes atalhos não funcionam enquanto escreve numa caixa de texto ou quando há uma caixa de diálogo ou um menu
aberto. A exceção é o atalho do comando `help`, explicada em [Atalhos de teclado](configuracion/atajos.md).

## Comandos

| Nome | Título | Atalho | Página |
|---|---|---|---|
| `command_box` | «Caixa de comandos» | Enter | Esta página |
| `settings` | «Configuração…» | | [Configuração](configuracion/README.md) |
| `store` | «Loja» | | [Loja](tienda.md) |
| `help` | «Ajuda» | F1 | [Ajuda com a tecla F1](README.md#ajuda-com-a-tecla-f1) |
| `first_run_tutorial` | «Ver o tutorial» | | [Primeiros passos](primeros-pasos.md) |
| `support_ticket` | «Criar um ticket de suporte» | | [Comunicar um problema](configuracion/acerca-de.md#comunicar-um-problema) |
| `open_image` | «Abrir imagem…» | | [Abrir imagens](abrir-imagenes.md) |
| `open_pair` | «Abrir par estereoscópico…» | | [Abrir imagens](abrir-imagenes.md) |
| `open_image_from_url` | «Abrir imagem a partir de um URL…» | | [Abrir imagens](abrir-imagenes.md) |
| `open_pair_from_url` | «Abrir par estereoscópico a partir de um URL…» | | [Abrir imagens](abrir-imagenes.md) |
| `capture_mouse` | «Mover a imagem com o rato» | Espaço | [Rato](pestana-inicio/raton.md) |
| `project_z` | «Projetar Z» | | [Rato](pestana-inicio/raton.md) |
| `zoomin` | «Ampliar» | Page Down | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | «Reduzir» | Page Up | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | «Zoom à extensão» | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | «Zoom 1x1» | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | «Ir para a origem» | | [Ir para](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | «Ir para coordenadas» | | [Ir para](pestana-inicio/ir-a.md) |
| `open_google_maps` | «Google Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_street_view` | «Google Street View» | | [Mapa](pestana-inicio/mapa.md) |
| `open_google_earth` | «Google Earth» | | [Mapa](pestana-inicio/mapa.md) |
| `open_bing_maps` | «Bing Maps» | | [Mapa](pestana-inicio/mapa.md) |
| `open_openstreetmap` | «OpenStreetMap» | | [Mapa](pestana-inicio/mapa.md) |
| `open_sigpac` | «SIGPAC» | | [Mapa](pestana-inicio/mapa.md) |
| `sbs_glasses` | «Estéreo SBS» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | «Full SBS (sem compressão horizontal)» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | «Half SBS (escala horizontal de 50 %)» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | «Janela de RV» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | «Recentrar a janela de RV» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | «Norte na metade superior» | | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | «Subir a imagem direita» | Shift + Page Up | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | «Descer a imagem direita» | Shift + Page Down | [Visão estereoscópica](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | «Calcular MDS» | | [MDS e nuvem densa](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | «Calcular ortofoto» | | [Ortofoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | «Ajuste em bloco de RPC» | | [Ajuste em bloco de RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Os três últimos só existem com a respetiva [extensão](extensiones/README.md) instalada. Os atalhos da tabela
são os atalhos predefinidos; pode alterá-los em [«Atalhos de teclado»](configuracion/atajos.md). Na
tabela, MDS é o modelo digital de superfícies, RPC são os coeficientes polinomiais racionais e SBS é a
disposição lado a lado.
