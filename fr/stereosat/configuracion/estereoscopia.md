# Stéréoscopie
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

La section « Stéréoscopie » permet de choisir comment la fenêtre principale affiche les deux images d'une
paire (une paire comprend deux images du même terrain, une pour chaque œil).

## Disposition

Choisissez une option dans « Disposition ».

| Option | Affichage des images |
|---|---|
| « Monoscopique » (par défaut) | Une seule image dans toute la zone d'affichage |
| « Division horizontale » | Celle de l'œil gauche dans la moitié gauche et celle de l'œil droit dans la moitié droite, comprimées horizontalement de moitié |
| « Stéréoscope » | Celle de l'œil gauche dans la moitié gauche et celle de l'œil droit dans la moitié droite, sans compression |
| « Division verticale » | Celle de l'œil gauche dans la partie inférieure et celle de l'œil droit dans la partie supérieure |
| « Anaglyphe » | Les deux dans toute la zone d'affichage, chacune dans ses canaux de couleur ; à regarder avec des lunettes anaglyphes rouge et cyan |
| « Quad-buffer » | Les deux dans toute la zone d'affichage, avec toutes leurs couleurs ; la carte graphique transmet chaque image à l'œil correspondant sur un moniteur 3D |

La disposition s'applique immédiatement et sera utilisée au démarrage de StereoSat. Tant que la fenêtre
[« Stéréo SBS »](../pestana-inicio/vision-estereoscopica.md) (lunettes côte à côte) est ouverte, la fenêtre
principale affiche une seule image.

## Quad-buffer

Avec « Quad-buffer », la carte graphique envoie au moniteur 3D une image pour chaque œil, sans comprimer
les images ni modifier leurs couleurs. Il vous faut une carte graphique, un pilote et un moniteur
compatibles avec le mode d'affichage 3D de Windows, ainsi que les lunettes du moniteur.

1. Ouvrez les Paramètres de Windows et allez dans « Système » > « Affichage ».
2. Activez le mode d'affichage 3D (3D display mode). Si l'option est absente, la carte graphique, le pilote ou
   le moniteur n'est pas compatible avec le mode d'affichage 3D de Windows.
3. Dans StereoSat, choisissez « Quad-buffer » dans « Disposition ».

Si vous désactivez le mode d'affichage 3D, StereoSat affiche une seule image et la section « Stéréoscopie » en
indique la raison. Quand vous réactivez le mode d'affichage 3D, StereoSat revient à la stéréo sans redémarrer.

## Nord dans la moitié supérieure

Lors de la formation d'une paire, StereoSat fait pivoter les images pour que le décalage entre les deux vues
d'un même point, qui produit le relief, soit horizontal à l'écran. Cette rotation peut placer le nord du
terrain dans la moitié inférieure.

Si vous activez « Nord dans la moitié supérieure » et que le nord se trouve en bas, StereoSat fait pivoter
les deux images de 180° et les intervertit entre les deux yeux pour que le relief reste correct. L'option
est désactivée par défaut. La commande « Nord dans la moitié supérieure » (`north_in_upper_half`) l'active
ou la désactive depuis la [boîte de commandes](../cuadro-de-comandos.md).
