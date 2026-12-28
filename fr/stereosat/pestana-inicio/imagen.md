# Groupe « Image »
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

Le groupe « Image » de l'onglet « Accueil » modifie l'affichage des images. Il ne modifie pas les fichiers.
Ses deux boutons sont déroulants : un clic ouvre un panneau de réglages.

## Réglages de l'image

![Panneau déroulant « Réglages de l'image » avec la luminosité, le contraste et le gamma](../../images/stereosat-ajustes-de-imagen.png)

| Réglage | Effet |
|---|---|
| « Luminosité (%) » | Éclaircit ou assombrit ; de -100 à 100, bornes incluses |
| « Contraste (%) » | Augmente ou réduit la différence entre les tons clairs et foncés ; de -100 à 100 |
| « Gamma » | Éclaircit ou assombrit les tons moyens ; de 0,1 à 10 |
| « Négatif » | Inverse les couleurs |
| « Niveaux de gris » | Affiche l'image en noir et blanc |
| « Réinitialiser » | Supprime tous les réglages |

Les réglages s'appliquent aux deux images et ne sont pas enregistrés : StereoSat démarre sans réglages.

## Bandes

Une bande est un canal d'une image multispectrale. « Bandes » permet de choisir les bandes affichées en
rouge, vert et bleu à l'écran.

![Panneau déroulant « Bandes » avec l'option « Fausses couleurs infrarouge » sélectionnée](../../images/stereosat-bandas.png)

| Option | Affiche | Condition requise |
|---|---|---|
| « Couleurs naturelles » | Les couleurs perçues par l'œil (option initiale) | Aucune |
| « Fausses couleurs infrarouge » | La végétation dans des tons rouges | 3 bandes ou plus, dont le proche infrarouge, le rouge et le vert |
| « Eau et littoral » | Les détails de l'eau et du littoral | 3 bandes ou plus, dont le vert, le bleu et le bleu côtier |
| « Une bande en niveaux de gris » | La bande choisie dans la liste | 2 bandes ou plus |
| « Personnalisée » | Les trois bandes choisies pour le rouge, le vert et le bleu | 3 bandes ou plus |
| « Réinitialiser » | Rétablit « Couleurs naturelles » | |

Les bandes de transparence ne sont pas comptées. Les options non prises en charge par l'image sont
désactivées. Avec une paire, les deux images doivent posséder les bandes choisies. Le panneau indique
l'origine de l'ordre des bandes :

- « Ordre des bandes lu dans les métadonnées de l'image. »
- « Ordre des bandes choisi dans le panneau « Couches ». »
- « Ordre des bandes supposé. Pour le modifier, cliquez avec le bouton droit sur l'image dans « Couches ». »
  Voir [Ordre des bandes](../panel-capas.md).

Une image rouge, vert et bleu ne possède ni infrarouge ni bleu côtier : « Fausses couleurs infrarouge » et
« Eau et littoral » sont donc désactivées. Le modèle d'exemple de [Premiers pas](../primeros-pasos.md)
possède 8 bandes et prend en charge toutes les options.

Pour afficher d'autres bandes :

1. Cliquez sur « Bandes ».
2. Sélectionnez une option.
3. Dans « Une bande en niveaux de gris » ou « Personnalisée », choisissez les bandes dans les listes.

Avec la disposition « Anaglyphe », si les trois canaux n'affichent pas la même bande, chaque œil reçoit une
bande différente et le relief est mal perçu. Le panneau vous en avertit ; cliquez sur « Afficher en niveaux
de gris » pour activer « Niveaux de gris ».

Le choix est conservé jusqu'à la fermeture de StereoSat. Pour les images de 16 bits, StereoSat ajuste
automatiquement le contraste de chaque bande.
