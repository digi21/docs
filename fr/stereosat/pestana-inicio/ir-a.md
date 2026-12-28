# Groupe « Aller à »
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

Le groupe « Aller à » de l'onglet « Accueil » déplace le curseur, le point du terrain indiqué par le repère
central, vers une position. Les deux boutons nécessitent une paire ouverte et n'ont pas de raccourci par
défaut. L'échelle et la rotation de la vue ne changent pas.

## Aller à l'origine

« Aller à l'origine » place le curseur au point d'origine du modèle : la longitude, la latitude et la hauteur
de référence des coefficients polynomiaux rationnels (RPC, le modèle mathématique de l'image) de l'image
gauche.

## Aller aux coordonnées

![Boîte de dialogue « Aller aux coordonnées » avec les trois systèmes de coordonnées et un fichier de points ouvert](../../images/stereosat-ir-a-coordenadas.png)

1. Cliquez sur « Aller aux coordonnées ».
2. Choisissez une option dans « Système de coordonnées ».
3. Saisissez les coordonnées dans le champ intitulé « X Y [Z] » ou, pour les coordonnées géographiques,
   « Longitude Latitude [h] ». À l'ouverture, le champ contient la position actuelle du curseur.
4. Cliquez sur « OK ».

| Système | Coordonnées à saisir |
|---|---|
| « Projetées (UTM) + hauteur ellipsoïdale » | X (est), Y (nord) et Z en mètres. UTM signifie projection transverse universelle de Mercator |
| « Projetées (UTM) + altitude EGM2008 » | X et Y en mètres, et Z en mètres au-dessus du géoïde EGM2008, le modèle gravitationnel terrestre de 2008 |
| « Géographiques WGS 84 + hauteur ellipsoïdale » | Longitude et latitude en degrés décimaux dans le système géodésique mondial de 1984 (WGS 84), et hauteur en mètres |

La hauteur ellipsoïdale est mesurée au-dessus de l'ellipsoïde WGS 84. L'option EGM2008 est désactivée si vous
n'avez pas téléchargé la grille du géoïde dans [« Géoïde »](../configuracion/geoide.md).

Saisissez 2 ou 3 nombres séparés par des espaces, des virgules, des points-virgules ou des tabulations.
Utilisez le point comme séparateur décimal, car la virgule sépare les nombres. Sans troisième nombre, le
curseur conserve sa hauteur actuelle. Si « Projeter Z » est activé et que la destination comprend une
hauteur, le curseur prend cette hauteur.

Si les coordonnées ne sont pas valides ou si le point se trouve en dehors de l'une des images, la boîte de
dialogue reste ouverte et affiche la raison en rouge, par exemple « Le point … se trouve en dehors d'au
moins une des deux images de la paire. » ou « 2 ou 3 nombres (X Y Z) étaient attendus ; nombres trouvés : … ».

StereoSat mémorise le dernier système choisi.

## Choisir un point dans un fichier

1. Cliquez sur « Ouvrir un fichier de points… » dans la boîte de dialogue.
2. Sélectionnez un fichier texte.
3. Cliquez sur un point dans la liste, qui affiche « Nom », X, Y, Z et « Description ». Ses coordonnées sont
   reportées dans le champ de texte.
4. Vérifiez que le « Système de coordonnées » est celui du fichier. StereoSat ne convertit pas les coordonnées.
5. Cliquez sur « OK ».

Le fichier contient un point par ligne, avec le nom, X, Y, Z et une description facultative, séparés par des
espaces, des tabulations, des virgules, des points-virgules ou le signe égal. Utilisez le point décimal.
StereoSat ignore une première ligne d'en-tête et affiche les numéros des lignes non valides. Exemple :

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
