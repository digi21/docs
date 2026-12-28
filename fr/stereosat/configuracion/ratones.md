# Souris
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

La section « Souris » attribue une fonction à chaque souris ou trackball (souris à boule) connecté. Un second
périphérique peut contrôler la hauteur du curseur, le point du terrain correspondant au repère central, tandis que le
périphérique principal déplace l'image. Avec une seule souris, la fonction « Souris XYZ » modifie la hauteur avec la molette. La
fonction s'applique lorsque [« Déplacer l'image à la souris »](../pestana-inicio/raton.md) est activé ; la
molette d'une souris XYZ modifie aussi la hauteur lorsque ce mode est désactivé.

## Attribuer une fonction

1. Choisissez le périphérique dans « Souris ».
2. Choisissez sa fonction dans « Fonction ».

| Fonction | Action du périphérique |
|---|---|
| « Souris XY : déplace le curseur » (par défaut) | Déplace l'image ; la molette modifie le zoom |
| « Souris XYZ : déplace le curseur et la molette modifie sa hauteur » | Déplace l'image ; la molette fait monter et descendre le curseur |
| « Souris Z : le mouvement horizontal modifie la hauteur du curseur » | Son mouvement horizontal fait monter et descendre le curseur |
| « Souris Z : le mouvement vertical modifie la hauteur du curseur » | Son mouvement vertical fait monter et descendre le curseur |

Une souris Z ne déplace pas l'image. Un périphérique non connecté apparaît avec la mention « (non connectée) ».

## Modifier le zoom avec une souris XYZ

Lorsque vous choisissez « Souris XYZ », un message sous « Fonction » rappelle que la molette ne modifie plus le zoom. Pour
le modifier :

- Cliquez sur « Zoom avant » ou « Zoom arrière » dans le groupe [« Zoom »](../pestana-inicio/zoom.md).
- Appuyez sur Page suivante pour un zoom avant ou sur Page précédente pour un zoom arrière. Vous pouvez modifier ces touches dans
  [« Raccourcis clavier »](atajos.md) ; le message affiche les touches attribuées.
- Maintenez la touche Maj enfoncée et tournez la molette.

## Pas de hauteur par impulsion

« Pas de hauteur par impulsion » est disponible pour une souris Z. Ce réglage indique la variation de hauteur à chaque
impulsion du capteur de la souris (l'unité de mouvement envoyée par le périphérique), exprimée en pas. Un pas correspond à la
variation de hauteur d'un cran de la molette. La valeur peut aller de -100 à 100, bornes incluses ; la valeur par défaut est 1.
Une valeur négative inverse le sens.

## Molette

| Situation | Molette | Maj + molette |
|---|---|---|
| Souris XY, avec une paire | Zoom | Hauteur du curseur |
| Souris XYZ ou souris Z, avec une paire | Hauteur du curseur | Zoom |
| Sans paire | Zoom | Zoom |

Lorsque la souris n'est pas capturée, StereoSat ne distingue pas quelle souris actionne la molette : si l'une des souris connectées est
une souris XYZ, la molette de n'importe laquelle modifie la hauteur.

Le facteur « Vitesse en Z » des [« Réglages de vitesse »](../pestana-inicio/raton.md) multiplie la variation de
hauteur.

## Afficher le message de capture de la souris

« Afficher le message de capture de la souris », activé par défaut, affiche sur l'image comment mettre fin à la
capture et comment libérer temporairement la souris avec Ctrl.
