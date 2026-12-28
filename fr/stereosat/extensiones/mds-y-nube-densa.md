# MNS et nuage dense
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

L'extension « Calculer le MNS » calcule les hauteurs de la zone couverte par les deux images de la paire. Elle recherche dans les
deux images les mêmes détails (corrélation dense) et enregistre le résultat sous forme de modèle numérique de surface (MNS,
une grille contenant la hauteur du terrain et de ce qui se trouve dessus), de nuage de points LAS (format
d'échange de nuages de points), ou des deux. Elle nécessite une paire avec des coefficients polynomiaux rationnels (RPC) et
une [licence](README.md). Les hauteurs sont ellipsoïdales, comme celles des RPC.

## Calculer

![Boîte de dialogue « Calculer le MNS » avec le côté de cellule, les fichiers de sortie et l'estimation du nombre de points](../../images/stereosat-mds.png)

1. Ouvrez une paire.
2. Cliquez sur « Calculer le MNS » dans l'onglet « MNS », groupe « Corrélation dense ».
3. Réglez les options et cliquez sur « Calculer ».
4. Choisissez où enregistrer chaque fichier.
5. Suivez la progression dans [Tâches en arrière-plan](../tareas-en-segundo-plano.md).

| Option | Effet | Par défaut |
|---|---|---|
| « Côté de cellule (m) » | Le côté de chaque cellule du MNS. Un côté plus petit donne plus de détails et demande plus de temps | La taille au sol d'un pixel de l'image gauche |
| « Enregistrer le MNS en GeoTIFF » | Écrit un GeoTIFF (TIFF géoréférencé) | Activée |
| « Charger le MNS à la fin du calcul » | Ajoute le MNS au panneau « Couches » | Activée ; uniquement avec le GeoTIFF |
| « Enregistrer un nuage de points LAS avec la couleur de l'image gauche » | Écrit le nuage de points | Désactivée |

Si vous activez la sortie en nuage de points LAS, la boîte de dialogue indique le nombre maximal de points et la taille estimée
du fichier LAS.

## Fichiers créés

| Fichier | Nom proposé | Contenu |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Hauteurs en mètres stockées en virgule flottante sur 32 bits, dans le système de coordonnées de la paire ; -32767 indique une cellule sans hauteur |
| LAS 1.2 | Le nom du GeoTIFF avec `.las`, ou `<imagen izquierda>_nube.las` | Un point au centre de chaque cellule ayant une hauteur, avec la couleur de l'image gauche |

L'annulation supprime les fichiers temporaires et conserve les fichiers de destination qui existaient déjà.

## Zones sans hauteur

Une cellule reste sans hauteur si les deux images ne permettent pas de retrouver le même détail : surfaces uniformes,
eau, ombres ou zones masquées. Les pixels dont toutes les bandes sont à la valeur maximale, comme la bordure blanche d'une
image, sont considérés comme sans donnée.

## Messages fréquents

| Message | Que faire |
|---|---|
| « Le côté de cellule doit être un nombre supérieur à 0 m. » | Saisissez un nombre |
| « Choisissez au moins une sortie : le GeoTIFF ou le nuage de points LAS. » | Cochez une option d'enregistrement |
| « Le GeoTIFF et le fichier LAS ne peuvent pas être le même fichier. Choisissez un chemin différent pour chaque fichier. » | Choisissez deux chemins |
| « Avec un côté de cellule de … m, le MNS aurait plus de … cellules par côté. Choisissez un côté de cellule plus grand. » | Augmentez le côté de cellule |
| « Avec ce côté de cellule, la grille contient … cellules, soit plus que les … points autorisés dans un fichier LAS 1.2. Choisissez un côté de cellule plus grand. » | Augmentez « Côté de cellule (m) » ou décochez « Enregistrer un nuage de points LAS avec la couleur de l'image gauche » |
| « Impossible d'ouvrir le GeoTIFF en écriture exclusive. Si le MNS est chargé dans le panneau « Couches », retirez-le du panneau et relancez le calcul. Détail : … » | Retirez le MNS du panneau |
| « Impossible de lire l'image … : … » | Vérifiez que l'image est toujours accessible |
| « Les intervalles de hauteurs des RPC des deux images (HEIGHT_OFF ± HEIGHT_SCALE) ne se chevauchent pas ou ne sont pas valides. » | Vérifiez que chaque RPC correspond à son image |
