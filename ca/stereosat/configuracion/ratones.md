# Ratolins
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

La secció «Ratolins» assigna una funció a cada ratolí o trackball (ratolí de bola) connectat. Un segon
dispositiu pot controlar l'alçada del cursor, el punt del terreny de la marca central, mentre el
principal mou la imatge. Amb un sol ratolí, la funció «Ratolí XYZ» canvia l'alçada amb la roda. La
funció s'aplica mentre està activat [«Mou la imatge amb el ratolí»](../pestana-inicio/raton.md); la
roda d'un ratolí XYZ també canvia l'alçada sense activar aquest mode.

## Assignar una funció

1. Tria el dispositiu a «Ratolí».
2. Tria'n la funció a «Funció».

| Funció | Què fa el dispositiu |
|---|---|
| «Ratolí XY: mou el cursor» (per defecte) | Desplaça la imatge; la roda canvia el zoom |
| «Ratolí XYZ: mou el cursor i la roda en canvia l'alçada» | Desplaça la imatge; la roda apuja i abaixa el cursor |
| «Ratolí de Z: el moviment horitzontal canvia l'alçada del cursor» | El moviment horitzontal apuja i abaixa el cursor |
| «Ratolí de Z: el moviment vertical canvia l'alçada del cursor» | El moviment vertical apuja i abaixa el cursor |

Un ratolí de Z no desplaça la imatge. Un dispositiu que no està connectat apareix com a «(no connectat)».

## Canviar el zoom amb un ratolí XYZ

En triar «Ratolí XYZ», un avís sota «Funció» recorda que la roda ja no canvia el zoom. Per
canviar-lo:

- Prem «Amplia» o «Redueix» al grup [«Zoom»](../pestana-inicio/zoom.md).
- Prem Av Pàg per ampliar o Re Pàg per reduir. Pots canviar aquestes tecles a
  [«Dreceres de teclat»](atajos.md); l'avís mostra les que hi ha assignades.
- Mantén premuda Maj i gira la roda.

## Passos d'alçada per recompte

«Passos d'alçada per recompte» està habilitat per a un ratolí de Z. Indica quant canvia l'alçada amb cada
recompte del sensor del ratolí (la unitat de moviment que envia el dispositiu), en passos. Un pas és el
canvi d'alçada d'una osca de la roda. Admet de -100 a 100, tots dos inclosos; el valor per defecte és 1.
Un valor negatiu inverteix el sentit.

## Roda

| Situació | Roda | Maj + roda |
|---|---|---|
| Ratolí XY, amb un parell | Zoom | Alçada del cursor |
| Ratolí XYZ o ratolí de Z, amb un parell | Alçada del cursor | Zoom |
| Sense cap parell | Zoom | Zoom |

Sense capturar el ratolí, StereoSat no distingeix quin ratolí fa girar la roda: si un dels ratolins connectats és
un ratolí XYZ, la roda de qualsevol d'ells canvia l'alçada.

El factor «Velocitat en Z» d'[«Ajustos de velocitat»](../pestana-inicio/raton.md) multiplica el canvi
d'alçada.

## Mostrar el missatge de captura del ratolí

«Mostra el missatge de captura del ratolí», activat per defecte, mostra sobre la imatge com acabar la
captura i com alliberar el ratolí temporalment amb Ctrl.
