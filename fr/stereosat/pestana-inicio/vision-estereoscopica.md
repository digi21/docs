# Groupe « Vision stéréo »
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

Le groupe « Vision stéréo », à droite de l'onglet « Accueil », regroupe les commandes du repère central, des lunettes
stéréoscopiques et de la fenêtre de réalité virtuelle. La disposition des images dans la fenêtre principale se choisit
dans [« Stéréoscopie »](../configuracion/estereoscopia.md).

## Repère flottant

« Repère flottant » est la marque au centre de la vue de chaque œil lorsqu'une paire est ouverte. Elle
indique la position du curseur. Le bouton ouvre un panneau.

1. Dans « Forme », choisissez « Croix » (par défaut), « Croix en X », « Petit point », « Point moyen » ou
   « Gros point » (cercles de 3, 5 et 9 pixels de diamètre).
2. Choisissez la couleur dans « Couleur ». La couleur par défaut est le jaune.
3. Cliquez sur « Réinitialiser » pour rétablir la croix jaune.

StereoSat enregistre la forme et la couleur.

## Stéréo SBS

SBS (side-by-side, côte à côte) est le format des lunettes et des moniteurs 3D qui reçoivent les deux images
l'une à côté de l'autre. Windows doit détecter les lunettes comme un second moniteur.

1. Branchez les lunettes.
2. Cliquez sur « Stéréo SBS ». StereoSat ouvre sur le moniteur des lunettes une fenêtre en plein écran avec
   l'image gauche dans la moitié gauche et l'image droite dans la moitié droite.
3. Cliquez à nouveau sur « Stéréo SBS » pour fermer la fenêtre.

La souris et le clavier agissent sur la fenêtre principale. La flèche du bouton ouvre deux entrées :

| Entrée | Effet |
|---|---|
| « Full SBS (sans compression horizontale) » | L'image de chaque œil occupe la moitié de la largeur de la fenêtre, sans compression horizontale |
| « Half SBS (échelle horizontale de 50 %) » | Chaque image est comprimée à la moitié de sa largeur et les lunettes l'étirent |

Choisissez celle qui correspond au réglage des lunettes. Avec Full SBS, le moniteur doit être au moins deux
fois plus large que haut ; sinon, StereoSat affiche un avertissement. Le moniteur se choisit dans
[« Lunettes côte à côte »](../configuracion/gafas-lado-a-lado.md).

| Message | Cause |
|---|---|
| « Windows ne détecte qu'un seul moniteur. … » | Les lunettes ne sont pas connectées comme second moniteur |
| « Le moniteur des lunettes a été déconnecté … » | Le moniteur a été déconnecté ou la fenêtre est passée sur un autre moniteur |

## Fenêtre RV

Avec un casque de réalité virtuelle (RV) disposant d'un environnement d'exécution OpenXR (le standard de
Khronos pour la réalité virtuelle), « Fenêtre RV » affiche la paire dans une fenêtre plane fixe dans la pièce,
où elle apparaît en relief. Vous pouvez par exemple utiliser un casque Meta Quest connecté à l'ordinateur avec
Link.

1. Connectez le casque de réalité virtuelle et ouvrez le logiciel de son fabricant. Avec un casque Meta Quest,
   lancez Link dans le casque.
2. Cliquez sur « Fenêtre RV ».
3. Utilisez StereoSat avec la souris et le clavier dans la fenêtre principale.
4. Cliquez à nouveau sur « Fenêtre RV » pour terminer la session de réalité virtuelle.

L'entrée « Recentrer la fenêtre RV » du menu ouvert par la flèche du bouton, disponible pendant la session,
replace la fenêtre devant votre tête. La taille, la distance et l'option permettant de voir la pièce autour
(passthrough) se règlent dans [« Réalité virtuelle »](../configuracion/realidad-virtual.md). La fenêtre de
réalité virtuelle et celle des lunettes côte à côte ne fonctionnent pas en même temps : ouvrir l'une ferme
l'autre.

| Message | Que faire |
|---|---|
| « Aucun runtime OpenXR n'est disponible. … » | Installez le logiciel du casque et activez son environnement d'exécution OpenXR |
| « Le runtime OpenXR ne trouve aucun casque. … » | Connectez le casque et vérifiez que son logiciel le détecte |

## Commandes sans bouton

Exécutez-les depuis la [boîte de commandes](../cuadro-de-comandos.md) ou avec un raccourci.

| Commande | Raccourci par défaut | Effet |
|---|---|---|
| « Nord dans la moitié supérieure » | Aucun | Active ou désactive la rotation de 180° (voir [« Stéréoscopie »](../configuracion/estereoscopia.md)) |
| « Monter l'image droite » | Maj + Page précédente | Déplace l'image de l'œil droit de 1 pixel d'écran vers le haut |
| « Descendre l'image droite » | Maj + Page suivante | Déplace l'image de l'œil droit de 1 pixel d'écran vers le bas |

Les deux dernières corrigent la parallaxe verticale, le décalage vertical entre les deux images qui empêche
de les fusionner en relief. Elles nécessitent une paire ouverte et se répètent lorsque vous maintenez la
touche enfoncée. La correction n'est pas enregistrée.
