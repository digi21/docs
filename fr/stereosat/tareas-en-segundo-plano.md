# Tâches en arrière-plan
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Le panneau « Tâches en arrière-plan », sous l'image, affiche les travaux longs que StereoSat exécute pendant
que vous continuez à utiliser le programme :

- la conversion des images JPEG 2000 et des produits DIMAP (format de livraison d'images satellite) en COG
  (Cloud Optimized GeoTIFF) ;
- le téléchargement de la grille du géoïde EGM2008 (la différence entre les hauteurs ellipsoïdales et les
  hauteurs au-dessus du géoïde) ;
- les calculs des extensions : MNS (modèle numérique de surface), nuage de points et orthophoto.

![Panneau « Tâches en arrière-plan » avec une tâche terminée, une en erreur et une autre en cours](../images/stereosat-tareas.png)

Sans tâche, le panneau affiche « Aucune tâche en arrière-plan ». Le panneau attire votre attention
lorsqu'une tâche démarre.

## Éléments d'une ligne

Chaque tâche possède un nom, un état, une barre de progression et un bouton.

| État | Signification |
|---|---|
| Texte de la phase en cours, par exemple « Écriture du COG » | La tâche est toujours en cours |
| « Annulation… » | Vous avez cliqué sur le bouton d'annulation |
| « Tâche terminée » | La tâche s'est terminée sans erreur |
| « Annulée » | La tâche a été annulée |
| « Erreur : … » | La tâche a échoué ; le texte indique la raison |

## Annuler ou retirer une tâche

1. Cliquez sur le bouton « Annuler » d'une tâche en cours pour l'arrêter. StereoSat supprime les fichiers
   temporaires.
2. Cliquez sur le bouton « Retirer » d'une tâche terminée pour supprimer sa ligne.
3. Cliquez sur « Retirer les tâches terminées » pour supprimer toutes les lignes des tâches qui ne sont
   plus en cours.

StereoSat ne retire aucune ligne automatiquement. Une demande d'annulation reçue pendant que la tâche écrit
les fichiers de destination peut ne pas interrompre l'écriture ; dans ce cas, la tâche se termine et écrit les
fichiers de destination.

## Fermer StereoSat avec des tâches en cours

StereoSat affiche la boîte de dialogue « Fermer StereoSat ? » avec le nombre de tâches en cours.

1. Cliquez sur « Ne pas fermer StereoSat » pour continuer à travailler. C'est l'option par défaut.
2. Cliquez sur « Annuler les tâches et fermer » pour les arrêter. StereoSat attend jusqu'à 30 secondes
   qu'elles se terminent et affiche « Annulation des tâches en arrière-plan avant la fermeture de StereoSat… ».
