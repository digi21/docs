# Raccourcis clavier
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

La section « Raccourcis clavier » attribue des touches aux commandes. Un raccourci peut être une combinaison, comme
Ctrl+K, ou deux combinaisons successives, comme Ctrl+K puis Ctrl+L. Les raccourcis par défaut figurent dans le tableau
de la [boîte de commandes](../cuadro-de-comandos.md).

![Section « Raccourcis clavier » avec les champs permettant d'attribuer une combinaison et le tableau des commandes](../../images/stereosat-atajos.png)

Le tableau affiche « Commande », « Nom de la commande », « Raccourci », « Par défaut » et « Remarque ». La remarque indique si le raccourci
par défaut ne s'applique pas parce qu'il entre en conflit avec un autre raccourci. « Rechercher par commande, nom ou touches »
filtre le tableau.

## Attribuer un raccourci

1. Cliquez dans la case « Combinaison » et appuyez sur les touches. Pour un raccourci en deux étapes, saisissez ensuite
   la seconde combinaison.
2. Choisissez la commande dans « Commande ».
3. Cliquez sur « Attribuer ».
4. Si les touches sont déjà attribuées à une autre commande, confirmez dans « Remplacer le raccourci ? » avec « Remplacer ».

Le bouton « Effacer la combinaison » vide la case.

## Boutons de chaque ligne

| Bouton | Action |
|---|---|
| « Sélectionner cette commande pour saisir un raccourci » | Place la commande dans le champ « Commande » |
| « Supprimer ce raccourci » | Retire ce raccourci à la commande |
| « Rétablir le raccourci par défaut de cette commande » | Restaure le raccourci par défaut |

Les modifications s'appliquent sans redémarrer StereoSat.

## Touches spéciales

- F1 est le raccourci par défaut de la commande `help`, qui ouvre l'aide. Vous pouvez attribuer un autre raccourci à la commande `help` ou supprimer le raccourci de cette commande.
- Échap sans Ctrl ni Alt ne peut pas être la seconde étape d'un raccourci, car cette touche annule l'attente de la seconde étape.
- La première étape d'un raccourci en deux étapes ne peut pas être aussi un raccourci en une étape.
- Sans Ctrl ni Alt, certaines touches servent à parcourir le ruban au clavier. Si vous les attribuez, le
  ruban ne les reçoit plus.

Les raccourcis sont inactifs lorsque vous saisissez du texte dans une zone de texte ou qu'une boîte de dialogue ou un menu est ouvert. Le raccourci de
`help` reste actif dans ces cas s'il s'agit d'une touche de fonction (F1 à F24) ou d'une combinaison avec Ctrl ou Alt qui ne
sert pas à modifier du texte. Les combinaisons utilisées pour modifier du texte, comme Ctrl+C, sont exclues.
