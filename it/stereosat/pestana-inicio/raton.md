# Gruppo «Mouse»
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

Il gruppo «Mouse» della scheda «Home» controlla lo spostamento dell'immagine e la quota del cursore. Il cursore è
il punto del terreno indicato dalla marca fissa al centro dell'area dell'immagine.

## Spostare l'immagine con il mouse

Questa modalità cattura il mouse: il puntatore scompare e il movimento del mouse sposta l'immagine. La
scelta rapida da tastiera è la barra spaziatrice.

1. Premi «Sposta immagine con il mouse» o la barra spaziatrice.
2. Muovi il mouse. La marca avanza sull'immagine nella direzione del mouse.
3. Premi la barra spaziatrice o Esc per disattivare la cattura del mouse.

| Azione con il mouse catturato | Risultato |
|---|---|
| Ruotare la rotellina | Cambia lo zoom; con una coppia e un mouse XYZ, la quota del cursore |
| Maiusc + rotellina, con una coppia | Cambia la quota del cursore; con un mouse XYZ, lo zoom |
| Tenere premuto Ctrl | Libera temporaneamente il mouse |
| Pulsante sinistro, mentre un'estensione richiede un punto | Misura il punto nella posizione del cursore |

Mentre la modalità è attiva, StereoSat mostra sull'immagine il messaggio «Cattura del mouse attivata.
Premi … o Esc per disattivare la cattura del mouse. Tieni premuto Ctrl per liberare temporaneamente
il mouse.», con la scelta rapida al posto dei puntini di sospensione. Puoi nascondere il messaggio nella
sezione [«Mouse»](../configuracion/ratones.md). In questa sezione puoi anche scegliere di cambiare la
quota con la rotellina («Mouse XYZ») oppure assegnare questa funzione a un secondo mouse o a una trackball.

Senza catturare il mouse, puoi trascinare l'immagine con il pulsante sinistro o centrale, cambiare lo zoom con la
rotellina, cambiare la quota con Maiusc + rotellina (con una coppia) e adattare la vista con un doppio clic. Con un mouse
XYZ e una coppia, la rotellina cambia la quota e Maiusc + rotellina cambia lo zoom.

## Regolazioni velocità

Il pulsante «Regolazioni velocità» apre due cursori di regolazione, ciascuno con un fattore da 0,1 a 10, estremi inclusi.
Il fattore 1 non modifica la velocità.

| Controllo | Moltiplica |
|---|---|
| «Velocità XY» | Lo spostamento dell'immagine con il mouse catturato |
| «Velocità Z» | La variazione della quota del cursore con la rotellina, i mouse Z e Maiusc + rotellina |

1. Sposta il cursore di regolazione sul fattore desiderato. Il pannello mostra il valore, ad esempio ×1,00.
2. Premi «Ripristina» per riportare entrambi i fattori a 1.

StereoSat salva entrambi i fattori. Non modificano il trascinamento con il puntatore, lo zoom né i comandi.

## Proiettare Z

«Proietta Z» è un pulsante di attivazione. È abilitato quando è aperta una coppia ed è disattivato a ogni
avvio di StereoSat. Non ha una scelta rapida predefinita.

1. Premi «Proietta Z».
2. Sposta l'immagine. La quota del cursore viene aggiornata a ogni posizione.

StereoSat usa la quota del primo modello digitale delle superfici (DSM, una griglia di quote) caricato che
dispone di una quota in quella posizione. Se nessuno ne dispone, calcola la quota per correlazione, cioè cercando gli
stessi dettagli nelle due immagini. La quota mostrata sull'immagine termina con «(DSM)» o «(correlazione)».

- Dove un DSM o la correlazione forniscono la quota, la rotellina e i mouse Z non la modificano.
- Dove non è possibile calcolarla, il cursore mantiene la quota precedente.
- La quota ottenuta per correlazione può essere approssimativa fino al termine del calcolo del punto.
- Un DSM con quote EGM2008 (riferite al geoide del modello gravitazionale del 2008) richiede la griglia del
  geoide (vedi [«Geoide»](../configuracion/geoide.md)).
