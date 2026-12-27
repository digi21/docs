# Réalité virtuelle
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 60665b3851d25e215210bf7b1a94d76c97ac4ae3 -->

La section « Réalité virtuelle » règle la fenêtre affichée par la commande [« Fenêtre
RV »](../pestana-inicio/vision-estereoscopica.md) (RV, réalité virtuelle) dans les lunettes de réalité virtuelle. La
fenêtre est plane et reste fixe dans la pièce.

| Option | Plage | Par défaut | Effet |
|---|---|---|---|
| « Largeur de la fenêtre (m) » | De 0,3 à 3 mètres, bornes incluses | 1 | La largeur de la fenêtre ; sa hauteur vaut 9/16 de sa largeur |
| « Distance (m) » | De 0,5 à 5 mètres, bornes incluses | 1,2 | La distance entre votre tête et le centre de la fenêtre au moment du recentrage |
| « Passthrough » | Activé ou désactivé | Activé | Affiche la pièce autour de la fenêtre |

Le « Passthrough » (voir l'environnement réel à travers les lunettes) fonctionne si les lunettes et leur
environnement d'exécution OpenXR (la norme de Khronos pour la réalité virtuelle) le proposent. Si les
dernières lunettes utilisées ne le proposent pas, la description de l'option l'indique. Les lunettes Meta
Quest connectées avec Link ne permettent pas d'utiliser le passthrough dans StereoSat.

Les modifications s'appliquent aussi à une session en cours. Pour replacer la fenêtre devant votre tête, utilisez
« Recentrer la fenêtre RV ».
