# Groupe « Souris »
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

Le groupe « Souris » de l'onglet « Accueil » contrôle le déplacement de l'image et la hauteur du curseur. Le curseur est
le point du terrain indiqué par le repère fixe au centre de la zone de l'image.

## Déplacer l'image à la souris

Ce mode capture la souris : le pointeur disparaît et le mouvement de la souris déplace l'image. Son
raccourci clavier est la barre d'espace.

1. Cliquez sur « Déplacer l'image à la souris » ou appuyez sur la barre d'espace.
2. Déplacez la souris. Le repère avance sur l'image dans le sens du mouvement de la souris.
3. Appuyez sur la barre d'espace ou sur Échap pour désactiver la capture de la souris.

| Action lorsque la souris est capturée | Résultat |
|---|---|
| Tourner la molette | Modifie le zoom ; avec une paire et une souris XYZ, modifie la hauteur du curseur |
| Maj + molette, avec une paire | Modifie la hauteur du curseur ; avec une souris XYZ, modifie le zoom |
| Maintenir Ctrl enfoncée | Libère temporairement la souris |
| Bouton gauche, lorsqu'une extension demande un point | Mesure le point à la position du curseur |

Lorsque ce mode est activé, StereoSat affiche sur l'image le message « Capture de la souris activée.
Appuyez sur … ou sur Échap pour désactiver la capture de la souris. Maintenez Ctrl enfoncée pour libérer temporairement la
souris. », avec le raccourci à la place des points de suspension. Vous pouvez masquer ce message dans la
section [« Souris »](../configuracion/ratones.md). Cette section permet aussi de choisir que la molette modifie la
hauteur (« Souris XYZ ») ou d'attribuer cette fonction à une seconde souris ou à un trackball.

Sans capturer la souris, vous pouvez faire glisser l'image avec le bouton gauche ou central, modifier le zoom avec la
molette, modifier la hauteur avec Maj + molette (avec une paire) et ajuster la vue par un double-clic. Avec une souris
XYZ et une paire, la molette modifie la hauteur et Maj + molette, le zoom.

## Réglages de vitesse

Le bouton « Réglages de vitesse » ouvre deux curseurs de réglage, chacun avec un facteur compris entre 0,1 et 10, bornes incluses.
Le facteur 1 ne modifie pas la vitesse.

| Réglage | Multiplie |
|---|---|
| « Vitesse en XY » | Le déplacement de l'image lorsque la souris est capturée |
| « Vitesse en Z » | La variation de la hauteur du curseur avec la molette, les souris affectées à Z et Maj + molette |

1. Déplacez le curseur de réglage jusqu'au facteur souhaité. Le panneau affiche la valeur, par exemple ×1,00.
2. Cliquez sur « Réinitialiser » pour ramener les deux facteurs à 1.

StereoSat enregistre les deux facteurs. Ils ne modifient ni le glissement avec le pointeur, ni le zoom, ni les commandes.

## Projeter Z

« Projeter Z » est un bouton à bascule. Il est disponible lorsqu'une paire est ouverte et sa fonction est désactivée à chaque
démarrage de StereoSat. Il n'a pas de raccourci par défaut.

1. Cliquez sur « Projeter Z ».
2. Déplacez l'image. La hauteur du curseur est mise à jour à chaque position.

StereoSat utilise la hauteur du premier modèle numérique de surface (MNS, une grille de hauteurs) chargé qui
en fournit une à cette position. Si aucun n'en fournit, il calcule la hauteur par corrélation, c'est-à-dire en recherchant les
mêmes détails dans les deux images. La hauteur affichée sur l'image se termine par « (MNS) » ou « (corrélation) ».

- Là où un MNS ou la corrélation fournit une hauteur, la molette et les souris affectées à Z ne la modifient pas.
- Là où elle ne peut pas être calculée, le curseur conserve sa hauteur précédente.
- La hauteur obtenue par corrélation peut être approximative jusqu'à la fin du calcul du point.
- Un MNS à altitudes EGM2008 (référencées au géoïde du modèle gravitationnel de 2008) nécessite la grille du
  géoïde (voir [« Géoïde »](../configuracion/geoide.md)).
