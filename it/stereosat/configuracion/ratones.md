# Mouse
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

La sezione «Mouse» assegna una funzione a ogni mouse o trackball (dispositivo a sfera) collegato. Un secondo
dispositivo può controllare la quota del cursore, il punto sul terreno indicato dal riferimento centrale, mentre quello
principale sposta l'immagine. Con un solo mouse, la funzione «Mouse XYZ» cambia la quota con la rotellina. La
funzione si applica quando è attivo [«Sposta immagine con il mouse»](../pestana-inicio/raton.md); la
rotellina di un mouse XYZ cambia la quota anche senza attivare questa modalità.

## Assegnare una funzione

1. Scegli il dispositivo in «Mouse».
2. Scegli la sua funzione in «Funzione».

| Funzione | Cosa fa il dispositivo |
|---|---|
| «Mouse XY: muove il cursore» (predefinita) | Sposta l'immagine; la rotellina cambia lo zoom |
| «Mouse XYZ: muove il cursore e la rotellina ne cambia la quota» | Sposta l'immagine; la rotellina alza e abbassa il cursore |
| «Mouse Z: il movimento orizzontale cambia la quota del cursore» | Il movimento orizzontale alza e abbassa il cursore |
| «Mouse Z: il movimento verticale cambia la quota del cursore» | Il movimento verticale alza e abbassa il cursore |

Un mouse Z non sposta l'immagine. Un dispositivo non collegato appare come «(non collegato)».

## Cambiare lo zoom con un mouse XYZ

Quando scegli «Mouse XYZ», un avviso sotto «Funzione» ricorda che la rotellina non cambia più lo zoom. Per
cambiarlo:

- Premi «Zoom avanti» o «Zoom indietro» nel gruppo [«Zoom»](../pestana-inicio/zoom.md).
- Premi Pag Giù per ingrandire o Pag Su per ridurre. Puoi cambiare questi tasti in
  [«Scorciatoie da tastiera»](atajos.md); l'avviso mostra quelli assegnati.
- Tieni premuto Maiusc e gira la rotellina.

## Passi di quota per conteggio

«Passi di quota per conteggio» è abilitato per un mouse Z. Indica di quanto cambia la quota a ogni
conteggio del sensore del mouse (l'unità di movimento inviata dal dispositivo), in passi. Un passo è la
variazione di quota corrispondente a uno scatto della rotellina. Accetta valori da -100 a 100, estremi inclusi; il valore predefinito è 1.
Un valore negativo inverte il senso.

## Rotellina

| Situazione | Rotellina | Maiusc + rotellina |
|---|---|---|
| Mouse XY, con una coppia | Zoom | Quota del cursore |
| Mouse XYZ o mouse Z, con una coppia | Quota del cursore | Zoom |
| Senza una coppia | Zoom | Zoom |

Quando il mouse non è catturato, StereoSat non distingue quale mouse stia facendo girare la rotellina: se uno dei mouse collegati è
un mouse XYZ, la rotellina di qualsiasi mouse cambia la quota.

Il fattore «Velocità Z» in [«Regolazioni velocità»](../pestana-inicio/raton.md) moltiplica la variazione di
quota.

## Mostrare il messaggio di cattura del mouse

«Mostra il messaggio di cattura del mouse», attivo per impostazione predefinita, mostra sull'immagine come terminare la
cattura e come liberare temporaneamente il mouse con Ctrl.
