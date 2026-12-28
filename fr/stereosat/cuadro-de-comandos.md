# Boîte de commandes
<!-- id: stereosat.command-box -->
<!-- origen: 81a5c114baea6cc2f7e51b6a88c3b1e6c5eb7193 -->

La boîte de commandes permet d'exécuter n'importe quelle commande de StereoSat en saisissant son nom, y compris celles qui
n'ont pas de bouton. Elle s'ouvre avec la touche Entrée, son raccourci par défaut.

![Boîte de commandes avec les suggestions qui apparaissent lors de la saisie de « zoom »](../images/stereosat-cuadro-de-comandos.png)

## Exécuter une commande

1. Appuyez sur Entrée. La boîte affiche les commandes que vous avez déjà exécutées, de la plus récente à la plus ancienne,
   avec le nom de la plus récente déjà saisi.
2. Saisissez le nom de la commande, ou une partie de son nom ou de son titre. Les majuscules et les
   accents n'ont pas d'importance.
3. Sélectionnez une suggestion s'il y en a plusieurs.
4. Appuyez sur Entrée ou sur « Exécuter ». Pour fermer sans exécuter de commande, appuyez sur Échap ou sur « Annuler ».

La boîte reste ouverte avec un message dans deux cas : « Aucune commande ne correspond à « … ». » et « La commande « … » ne
peut pas s'exécuter maintenant. Vérifiez que l'image ou la paire stéréoscopique dont elle a besoin est ouverte. ».
StereoSat mémorise jusqu'à 50 commandes exécutées.

Entrée et les autres raccourcis sont inactifs lorsque vous saisissez du texte dans un champ ou qu'une boîte de dialogue ou un menu
est ouvert. Le raccourci de la commande `help` fait exception, comme expliqué dans [Raccourcis clavier](configuracion/atajos.md).

## Commandes

| Nom | Titre | Raccourci | Page |
|---|---|---|---|
| `command_box` | « Boîte de commandes » | Entrée | Cette page |
| `settings` | « Paramètres… » | | [Paramètres](configuracion/README.md) |
| `store` | « Boutique » | | [Boutique](tienda.md) |
| `help` | « Aide » | F1 | [Aide avec la touche F1](README.md#aide-avec-la-touche-f1) |
| `first_run_tutorial` | « Afficher le didacticiel » | | [Premiers pas](primeros-pasos.md) |
| `support_ticket` | « Créer un ticket de support » | | [Signaler un problème](configuracion/acerca-de.md#signaler-un-problème) |
| `open_image` | « Ouvrir une image… » | | [Ouvrir des images](abrir-imagenes.md) |
| `open_pair` | « Ouvrir une paire stéréoscopique… » | | [Ouvrir des images](abrir-imagenes.md) |
| `open_image_from_url` | « Ouvrir une image depuis une URL… » | | [Ouvrir des images](abrir-imagenes.md) |
| `open_pair_from_url` | « Ouvrir une paire depuis une URL… » | | [Ouvrir des images](abrir-imagenes.md) |
| `capture_mouse` | « Déplacer l'image à la souris » | Espace | [Souris](pestana-inicio/raton.md) |
| `project_z` | « Projeter Z » | | [Souris](pestana-inicio/raton.md) |
| `zoomin` | « Zoom avant » | Page suiv. | [Zoom](pestana-inicio/zoom.md) |
| `zoomout` | « Zoom arrière » | Page préc. | [Zoom](pestana-inicio/zoom.md) |
| `zoome` | « Zoom étendu » | F3 | [Zoom](pestana-inicio/zoom.md) |
| `zoom1x1` | « Zoom 1x1 » | F4 | [Zoom](pestana-inicio/zoom.md) |
| `go_to_origin_point` | « Aller à l'origine » | | [Aller à](pestana-inicio/ir-a.md) |
| `go_to_coordinates` | « Aller aux coordonnées » | | [Aller à](pestana-inicio/ir-a.md) |
| `open_google_maps` | « Google Maps » | | [Carte](pestana-inicio/mapa.md) |
| `open_google_street_view` | « Google Street View » | | [Carte](pestana-inicio/mapa.md) |
| `open_google_earth` | « Google Earth » | | [Carte](pestana-inicio/mapa.md) |
| `open_bing_maps` | « Bing Maps » | | [Carte](pestana-inicio/mapa.md) |
| `open_openstreetmap` | « OpenStreetMap » | | [Carte](pestana-inicio/mapa.md) |
| `open_sigpac` | « SIGPAC » | | [Carte](pestana-inicio/mapa.md) |
| `sbs_glasses` | « Stéréo SBS » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.full-sbs` | « Full SBS (sans compression horizontale) » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `stereosat.view.side-by-side-glasses.half-sbs` | « Half SBS (échelle horizontale de 50 %) » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `vr_window` | « Fenêtre RV » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `recenter_vr_window` | « Recentrer la fenêtre RV » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `north_in_upper_half` | « Nord dans la moitié supérieure » | | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `raise_right_image` | « Monter l'image droite » | Maj + Page préc. | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `lower_right_image` | « Descendre l'image droite » | Maj + Page suiv. | [Vision stéréo](pestana-inicio/vision-estereoscopica.md) |
| `compute_dsm` | « Calculer le MNS » | | [MNS et nuage dense](extensiones/mds-y-nube-densa.md) |
| `compute_orthophoto` | « Calculer l'orthophoto » | | [Orthophoto](extensiones/ortofoto.md) |
| `rpc_bundle_adjustment` | « Compensation en bloc des RPC » | | [Compensation en bloc des RPC](extensiones/ajuste-en-bloque-de-rpc.md) |

Les trois dernières commandes ne sont disponibles que si leur [extension](extensiones/README.md) est installée. Les raccourcis du tableau
sont les raccourcis par défaut ; vous pouvez les modifier dans [« Raccourcis clavier »](configuracion/atajos.md). Dans le
tableau, MNS désigne le modèle numérique de surface, RPC les coefficients polynomiaux rationnels et SBS la
disposition côte à côte.
