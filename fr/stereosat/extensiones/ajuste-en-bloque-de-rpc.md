# Compensation en bloc des RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

L'extension « Compensation en bloc des RPC » corrige les coefficients polynomiaux rationnels (RPC, le modèle qui
relie chaque pixel à un point du terrain) des deux images de la paire pour les faire coïncider avec des points
connus. Elle utilise des points d'appui (de coordonnées connues) et des points de liaison (le même détail mesuré dans les deux
images, sans coordonnées terrain connues). Elle nécessite une paire d'images locales avec des RPC et une [licence](README.md).

![Panneau « Compensation en bloc des RPC » avec les points mesurés et le tableau des résidus](../../images/stereosat-ajuste-rpc.png)

## Préparer le fichier de points

Un point par ligne : nom, X, Y, Z et, si vous le souhaitez, une description. Les champs sont séparés par des espaces,
des tabulations, des virgules, des points-virgules ou le signe égal, et les nombres utilisent le point décimal. Les fichiers peuvent être au format
`.txt`, `.csv` ou `.xyz`, en UTF-8 ou Windows-1252. Deux points ne peuvent pas porter le même nom.

## Effectuer la compensation

1. Ouvrez une paire et cliquez sur « Compensation en bloc des RPC » dans l'onglet « Compensation », groupe « Orientation ». Le panneau
   s'ouvre à droite.
2. Choisissez le « Système de coordonnées du fichier » : « Projetées (UTM) + hauteur ellipsoïdale », « Projetées (UTM) +
   altitude EGM2008 » ou « Géographiques WGS 84 + hauteur ellipsoïdale ». UTM est la projection universelle transverse de
   Mercator, WGS 84 le système géodésique mondial de 1984 et EGM2008 le géoïde du modèle gravitationnel de 2008,
   qui nécessite la [grille](../configuracion/geoide.md).
3. Cliquez sur « Ouvrir un fichier de points… », sous « Fichier de points », et sélectionnez le fichier.
4. Activez [« Déplacer l'image à la souris »](../pestana-inicio/raton.md) (barre d'espace).
5. Sélectionnez un point, cliquez sur « Mesurer », placez le repère sur le détail en planimétrie et en hauteur, puis cliquez avec le
   bouton gauche.
6. Répétez l'opération pour les autres points. Pour un point de liaison, cliquez sur « Ajouter un point de liaison » et mesurez-le.
7. Vérifiez les résidus.
8. Cliquez sur « Appliquer » et confirmez dans « Remplacer les corrections des RPC ».

## Boutons et options du panneau

| Contrôle | Action |
|---|---|
| « Mesurer » | Mesure le point sélectionné |
| « Ajouter un point de liaison » | Mesure un nouveau point de liaison |
| « Retirer la mesure » | Efface la mesure ; s'il s'agit d'un point de liaison, le point est supprimé |
| « Passer » | Sélectionne le point d'appui suivant sans mesurer |
| « Plus grand résidu image » | Va au point présentant la plus grande erreur en pixels dans l'une des images |
| « Plus grand résidu terrain » | Va au point d'appui présentant la plus grande erreur en mètres |
| « Enregistrer le rapport… » | Enregistre un rapport texte (`informe-ajuste-en-bloque-de-rpc.txt` proposé) |
| « Appliquer » | Écrit les corrections, affiche à nouveau la paire et termine la commande |
| « Sélectionner automatiquement le point d'appui suivant et demander sa mesure » | Activée par défaut |

Le tableau affiche le « Nom », le « Type » (« Appui » ou « Liaison »), si le point est « Mesuré », la position en pixels dans chaque
image (« Ligne G (px) », « Col. G (px) », « Ligne D (px) » et « Col. D (px) » ; G désigne la gauche et D la droite) et les
coordonnées « E (m) », « N (m) » et « h (m) » (est, nord et hauteur ellipsoïdale). « Résidus » résume la moyenne, le maximum et le RMS (racine de la moyenne des carrés).

## Paramètres compensés

| Points mesurés | Compensation |
|---|---|
| Uniquement des points de liaison, moins de 3 | L'image gauche n'est pas compensée ; l'image droite est seulement décalée |
| Un point d'appui et au moins un point de liaison | Uniquement le décalage (A0, B0) de chaque image |
| Uniquement des points de liaison, 3 ou plus, ou autres cas | Tous les paramètres |

## Fichiers créés

« Appliquer » écrit `<nombre de la imagen>.digi3d_rpcba` à côté de chaque image. StereoSat lit ce fichier chaque fois qu'il
ouvre l'image. Pour retirer la correction, supprimez les deux fichiers. La session de mesures est enregistrée et
récupérée à l'ouverture de la même paire.

## Messages fréquents

| Message | Que faire |
|---|---|
| « La compensation nécessite des images locales : une image de la paire est distante. » | Téléchargez les images et ouvrez-les depuis votre ordinateur |
| « Impossible de lire le fichier de points … : … » | Corrigez le fichier, par exemple les noms en double |
| « … lignes du fichier de points ne sont pas des points d'appui (chaque point nécessite un nom, X, Y et Z) et ont été ignorées. » | Vérifiez ces lignes |
| « Aucun résultat : le calcul n'a pas convergé. » | Vérifiez les mesures et le système de coordonnées |
| « Il n'y a pas de résultat valide à appliquer. » | Mesurez des points jusqu'à obtenir un résultat |
| « … points d'appui ne peuvent pas être convertis dans le système de coordonnées de la paire (latitude ou longitude hors plage, ou conversion indisponible) et ne sont pas utilisés : … » | Vérifiez le système choisi |
