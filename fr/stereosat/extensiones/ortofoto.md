# Orthophoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

L'extension « Calculer l'orthophoto » génère une orthophoto : une image sans les décalages dus à la perspective et
au relief, qui peut se superposer à une carte. Elle utilise l'une des deux images de la paire et les hauteurs d'un
modèle numérique de surface (MNS) ou une hauteur constante. Elle nécessite une paire avec des coefficients polynomiaux
rationnels (RPC) et une [licence](README.md).

## Calculer

![Partie supérieure de la boîte de dialogue « Calculer l'orthophoto », avec l'image source et la taille du pixel](../../images/stereosat-ortofoto.png)

![Partie inférieure de la boîte de dialogue « Calculer l'orthophoto », avec la zone, l'interpolation et les options de sortie](../../images/stereosat-ortofoto-opciones.png)

1. Ouvrez une paire et, si vous souhaitez utiliser un MNS, chargez-le dans le [panneau « Couches »](../panel-capas.md).
2. Cliquez sur « Calculer l'orthophoto » dans l'onglet « Orthophoto », groupe « Orthorectification ».
3. Réglez les options et cliquez sur « Calculer ».
4. Choisissez le nom du GeoTIFF. Le nom proposé est `<imagen>_orto.tif`.
5. Suivez la progression dans [Tâches en arrière-plan](../tareas-en-segundo-plano.md).

| Option | Valeurs | Par défaut |
|---|---|---|
| « Image source » | « Image gauche » ou « Image droite » | Gauche |
| « Taille du pixel (m) » | Supérieure à 0 | La taille au sol d'un pixel de l'image |
| « Hauteurs » | « MNS du panneau « Couches » » ou « Hauteur constante » | « MNS du panneau « Couches » » |
| « Hauteur ellipsoïdale constante (m) » | Uniquement avec « Hauteur constante » | La hauteur du curseur ou, s'il n'en a pas, la hauteur de référence du RPC |
| « Distance de recherche maximale pour combler les trous du MNS (m) » | De 0 à 100, bornes incluses ; 0 désactive le comblement des trous du MNS | 10 |
| « Zone » | « Emprise de l'image » (la zone couverte) ou « Rectangle » | Emprise |
| « Est minimal (m) », « Nord minimal (m) », « Est maximal (m) », « Nord maximal (m) » | Uniquement avec « Rectangle » | Le rectangle englobant l'emprise |
| « Interpolation » | « Plus proche voisin », « Bilinéaire » ou « Bicubique » | « Bilinéaire » |
| « Enregistrer un canal alpha (de transparence) » | Oui ou non | Oui |
| « Écrire aussi un fichier world TIFF (.tfw) » | Oui ou non | Non |
| « Ajouter l'orthophoto au panneau « Couches » » | Oui ou non | Oui |

S'il y a plusieurs MNS, StereoSat utilise, pour chaque point de sortie, le premier de la liste qui fournit une hauteur
en ce point. Le comblement des trous estime la
hauteur des petites zones sans donnée, comme celles situées à côté des arbres.

La boîte de dialogue affiche la taille maximale estimée sans compression. Le disque doit disposer de quatre fois cette taille
en espace libre pendant le calcul.

## Fichiers créés

- Un GeoTIFF optimisé pour le cloud (COG, avec des tuiles et des niveaux de résolution réduite), contenant toutes les bandes de l'image
  et, si vous le choisissez, un canal alpha. Avec le canal alpha, les pixels sans hauteur ou sans image sont transparents.
- Si vous le choisissez, un fichier `.tfw`, un texte de 6 lignes indiquant la position et la taille du pixel.

## Limitations

StereoSat ne détecte pas les occlusions : avec un MNS, l'orthophoto peut répéter des façades sur des zones du terrain
qui n'apparaissent pas dans l'image source. Il n'assemble pas non plus les deux images en mosaïque.

## Messages fréquents

| Message | Que faire |
|---|---|
| « Aucun MNS du panneau « Couches » ne fournit de hauteurs. Chargez un MNS ou choisissez une hauteur constante. » | Chargez un MNS couvrant la zone |
| « Le rectangle englobant les MNS du panneau « Couches » qui fournissent des hauteurs ne chevauche pas l'emprise de l'image …. » | Chargez un MNS de la zone |
| « La taille du pixel doit être un nombre supérieur à 0 m. » | Saisissez un nombre |
| « Avec une taille de pixel de … m, l'orthophoto aurait plus de … pixels par côté. Choisissez une taille de pixel plus grande ou une zone plus petite. » | Augmentez la valeur de « Taille du pixel (m) » |
| « Le disque de … dispose de … GB libres, et le calcul nécessite … GB (quatre fois la taille non compressée de l'orthophoto). » | Libérez de l'espace ou choisissez un autre disque |
| « L'orthophoto ne peut pas remplacer …. Si l'image de destination est chargée dans le panneau Couches, retirez-la et réessayez. » | Retirez-la du panneau ou utilisez un autre nom |
