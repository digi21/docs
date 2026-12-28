# Coordonnées
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

La section « Coordonnées » permet de choisir les coordonnées du curseur que StereoSat affiche en bas à
gauche de l'image. Le curseur est le point du terrain indiqué par le repère central. Les coordonnées ne
s'affichent que lorsqu'une paire est ouverte.

![Coordonnées UTM et hauteur ellipsoïdale du curseur sur l'image](../../images/stereosat-coordenadas.jpg)

## Coordonnées horizontales

1. Choisissez une option dans « Coordonnées horizontales ».

| Option | Affiche |
|---|---|
| « Aucune » | Rien |
| « Géographiques (WGS 84) » | La longitude et la latitude en degrés avec 7 décimales, dans le système géodésique mondial de 1984 |
| « UTM » (par défaut) | Les coordonnées est et nord en mètres avec 3 décimales et le nom du système de la projection transverse universelle de Mercator |
| « Pixel du niveau 0 » | La ligne et la colonne dans chaque image à pleine résolution, avec 1 décimale |

## Hauteur

1. Choisissez une option dans « Hauteur ».

| Option | Affiche |
|---|---|
| « Aucune » | Rien |
| « Ellipsoïdale » (par défaut) | La hauteur en mètres au-dessus de l'ellipsoïde WGS 84, avec 3 décimales |
| « Orthométrique (EGM2008) » | La hauteur en mètres au-dessus du géoïde EGM2008 (modèle gravitationnel terrestre de 2008), avec 3 décimales |

La hauteur orthométrique nécessite la grille du [géoïde](geoide.md). Sans elle, StereoSat affiche « Grille
EGM2008 non téléchargée (voir Paramètres… → Géoïde) ».

Lorsque [« Projeter Z »](../pestana-inicio/raton.md) est activé, la hauteur est suivie de « (MNS) » si elle
provient d'un modèle numérique de surface ou de « (corrélation) » si StereoSat la calcule en comparant les
deux images. Une valeur qui ne peut pas être calculée s'affiche sous la forme « — ».
