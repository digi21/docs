# Panneau « Couches »
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

Le panneau « Couches » contient les images chargées et les [modèles numériques de
surface](modelos-digitales-de-superficies.md) (MNS, grilles de hauteurs). Il permet de choisir l'image que voit
chaque œil.

![Panneau « Couches » avec les images gauche et droite marquées, une troisième image non marquée et un MNS](../images/stereosat-capas.png)

## Boutons

| Bouton | Action |
|---|---|
| « Ajouter des images… » | Ouvre des fichiers de votre ordinateur (voir [Ouvrir des images](abrir-imagenes.md)) |
| « Ajouter depuis une URL… » (icône de nuage) | Ouvre des images d'un conteneur Azure Blob Storage |

## Ligne d'une image

| Élément | Action |
|---|---|
| Case à cocher (« Afficher ou masquer l'image ») | Affiche ou masque l'image ; elle reste chargée |
| Nom et dimensions en pixels | Lorsque vous laissez le pointeur dessus, affiche le chemin ou l'adresse web sans la signature d'accès |
| « G » (« Image de l'œil gauche ») | Sélectionne l'image pour l'œil gauche |
| « D » (« Image de l'œil droit ») | Sélectionne l'image pour l'œil droit |
| « × » (« Retirer l'image ») | Retire l'image de la liste des images chargées ; ne supprime pas le fichier |

## Former une paire

1. Cliquez sur « G » pour l'image de l'œil gauche.
2. Cliquez sur « D » pour l'image de l'œil droit.

StereoSat affiche la paire. Chaque marque ne peut être attribuée qu'à une seule image, et chaque image ne peut avoir qu'une seule
marque. Avec une seule marque, StereoSat affiche uniquement l'image marquée. Si la paire ne peut pas être formée (une
image sans coefficients polynomiaux rationnels, RPC, ou deux images qui ne se chevauchent pas), StereoSat indique
la raison et annule la dernière attribution de « G » ou de « D » à une image. Si vous retirez du panneau une image de la paire, StereoSat affiche uniquement l'autre.

## Menu contextuel d'une image

Faites un clic droit sur la ligne.

| Entrée | Action |
|---|---|
| « Zoom étendu » | Ajuste la vue à la fenêtre ; cette entrée est activée si l'image est affichée |
| « Afficher seule » | Affiche l'image sans former de paire |
| « Ordre des bandes » | Indique à quoi correspond chaque bande ; cette entrée apparaît pour les images de 2 bandes ou plus |
| « Propriétés… » | Affiche le chemin ou l'URL, les dimensions, les niveaux de la pyramide (copies réduites de l'image), les bandes, le nombre de bits par échantillon et l'origine des RPC |

Un double-clic sur la ligne exécute « Zoom étendu » si l'image est affichée ; sinon, il l'affiche seule.

## Ordre des bandes

Une bande est l'un des canaux d'une image multispectrale, par exemple le rouge ou le proche infrarouge.
StereoSat reconnaît les bandes grâce aux métadonnées. Si l'image n'en contient pas, il suppose un ordre : pour une image
de 4 bandes, bleu, vert, rouge et infrarouge. Si les couleurs sont incorrectes, modifiez l'ordre :

1. Faites un clic droit sur l'image.
2. Sélectionnez « Ordre des bandes ».
3. Choisissez une option.

La première option commence par « Automatique » et indique l'ordre reconnu et son origine. Les autres dépendent du
nombre de bandes :

| Bandes | Options |
|---|---|
| 2 | « Niveaux de gris, transparence » et « Deux bandes » |
| 4 | « Rouge, Vert, Bleu, Proche infrarouge 1 », « Bleu, Vert, Rouge, Proche infrarouge 1 », « Rouge, Vert, Bleu, Transparence » et « Non identifiées » |
| 8 | « WorldView » (suivi de ses bandes) et « Non identifiées » |
| Autre nombre, 3 ou plus | « Non identifiées » |

Les noms de bande utilisés par StereoSat sont « Bleu côtier », « Bleu », « Vert », « Jaune », « Rouge », « Bord du rouge »,
« Proche infrarouge 1 », « Proche infrarouge 2 », « Panchromatique » et « Transparence ». Une bande dont la fonction est
inconnue est appelée « Bande » suivie de son numéro. StereoSat mémorise l'option pour cette image. « Automatique » efface l'ordre des bandes mémorisé pour l'image sélectionnée. Les bandes visibles à
l'écran se choisissent avec le bouton [« Bandes »](pestana-inicio/imagen.md).

## Ligne d'un MNS

Les MNS apparaissent sous les images, dans l'ordre de chargement. Chaque ligne affiche le nom, les dimensions en
cellules, le côté de la cellule en mètres et le bouton « × » (« Retirer le MNS »). StereoSat n'affiche pas les MNS.
