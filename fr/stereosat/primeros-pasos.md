# Premiers pas
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Cette page présente les opérations de base : ouvrir un modèle d'exemple, le voir en stéréo, vous y déplacer et
lire la hauteur du terrain. Une paire stéréoscopique, également appelée modèle, se compose de deux images du même
terrain prises depuis des positions différentes.

## Ouvrir le modèle d'exemple

Le modèle d'exemple est sur Internet : vous avez donc besoin d'une connexion.

1. Lancez StereoSat.
2. Cliquez sur le bouton « Ajouter depuis une URL… », avec une icône de nuage, dans le panneau « Couches ». Si le panneau est
   masqué sur le bord gauche, cliquez d'abord sur son onglet « Couches ».
3. Vérifiez que la boîte de dialogue « Ouvrir depuis une URL » contient le lien de l'exemple et que les listes
   « Image gauche » et « Image droite » affichent les images. Si aucune image n'est encore affichée, StereoSat sélectionne
   `WV3_2015-12-18_A.tif` à gauche et `WV3_2015-12-18_B.tif` à droite.
4. Cliquez sur « Ouvrir ».

Le modèle montre San Fernando (Argentine) avec des images WorldView-3, fournies gracieusement par DigitalGlobe et issues du
jeu de données IARPA MVS3DM. Chaque image comporte 8 bandes, dont deux dans le proche infrarouge. StereoSat
télécharge uniquement les parties des images qu'il affiche.

![Boîte de dialogue « Ouvrir depuis une URL » avec le lien du modèle d'exemple et les deux images sélectionnées](../images/stereosat-primeros-pasos-url.png)

Pour ouvrir vos propres images, consultez [Ouvrir des images](abrir-imagenes.md).

## Choisir la disposition stéréoscopique

À l'installation de StereoSat, la disposition est « Monoscopique », qui affiche une seule image.

1. Cliquez sur le bouton « Paramètres » (l'engrenage de la barre de titre).
2. Sélectionnez la section [« Stéréoscopie »](configuracion/estereoscopia.md).
3. Dans « Disposition », choisissez l'option qui correspond à votre équipement. Avec des lunettes anaglyphes rouge et cyan,
   choisissez « Anaglyphe ». Avec un moniteur 3D compatible avec le mode d'affichage 3D de Windows, choisissez
   [« Quad-buffer »](configuracion/estereoscopia.md#quad-buffer).

StereoSat applique immédiatement le changement. Un anaglyphe est une image qui contient les deux vues dans des couleurs
différentes, et les lunettes permettent à chaque œil de voir celle qui lui est destinée.

## Déplacer l'image à la souris

1. Appuyez sur la barre d'espace ou cliquez sur le bouton « Déplacer l'image à la souris » du groupe « Souris ».
2. Déplacez la souris. Le repère central avance sur l'image dans le sens du mouvement de la souris.
3. Tournez la molette pour modifier le zoom. Avec une paire, maintenez la touche Maj enfoncée et tournez la molette pour augmenter ou diminuer
   la hauteur du curseur. Si vous préférez que la molette seule modifie la hauteur, choisissez « Souris XYZ » dans la section
   [« Souris »](configuracion/ratones.md) des paramètres.
4. Appuyez sur la barre d'espace ou sur Échap pour désactiver la capture de la souris.

Tant que vous maintenez Ctrl enfoncée, la souris est temporairement libre.

Sans activer ce mode, vous pouvez aussi faire glisser l'image avec le bouton gauche ou central, tourner la molette
pour modifier le zoom et double-cliquer pour ajuster l'image à la fenêtre.

## Projeter Z

Avec une paire, le curseur est un point du terrain : il a une position horizontale et une hauteur. La hauteur est
correcte lorsque le repère semble posé sur le terrain en relief.

1. Cliquez sur le bouton « Projeter Z » du groupe « Souris ».
2. Déplacez l'image. StereoSat place automatiquement le curseur sur le terrain à la hauteur d'un modèle
   numérique de surface (MNS, une grille de hauteurs) ou, si aucun MNS chargé ne fournit de hauteur à la position du curseur,
   à la hauteur calculée par corrélation des deux images, c'est-à-dire en recherchant les mêmes détails dans les deux images.
3. Lisez la hauteur dans le texte situé dans l'angle inférieur gauche de l'image.

## Modifier le zoom

Utilisez les boutons « Zoom avant », « Zoom arrière », « Zoom étendu » et « Zoom 1x1 » du groupe « Zoom », décrits dans
[Zoom](pestana-inicio/zoom.md).

## Revoir le didacticiel

StereoSat affiche un didacticiel au premier démarrage. Chaque étape vous demande une action, par exemple cliquer sur un bouton,
et passe à la suivante lorsque vous l'effectuez. « Ignorer cette étape » passe à l'étape suivante et « Quitter le didacticiel » le ferme. Si vous le terminez
ou le quittez, StereoSat ne l'affiche plus automatiquement. Pour le revoir, cliquez sur le bouton avec le point d'interrogation, « Afficher le
didacticiel », dans la barre de titre. Vous pouvez aussi exécuter la commande « Afficher le didacticiel » depuis la [boîte de commandes](cuadro-de-comandos.md).
