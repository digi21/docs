# Stereoscopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

La sezione «Stereoscopia» permette di scegliere come la finestra principale visualizza le due immagini di una coppia (una coppia è formata da due
immagini dello stesso terreno, una per ciascun occhio).

## Disposizione

Scegli un'opzione in «Disposizione».

| Opzione | Come vengono visualizzate le immagini |
|---|---|
| «Monoscopica» (predefinita) | Una sola immagine in tutta l'area dell'immagine |
| «Divisione orizzontale» | Quella dell'occhio sinistro nella metà sinistra e quella del destro nella metà destra, compresse orizzontalmente a metà |
| «Stereoscopio» | Quella dell'occhio sinistro nella metà sinistra e quella del destro nella metà destra, senza compressione |
| «Divisione verticale» | Quella dell'occhio sinistro nella fascia inferiore e quella del destro nella fascia superiore |
| «Anaglifo» | Entrambe in tutta l'area dell'immagine, ciascuna nei propri canali di colore; si osserva con occhiali anaglifi rossi e ciano |
| «Quad-buffer» | Entrambe in tutta l'area dell'immagine, con tutti i loro colori; la scheda grafica invia ogni immagine al rispettivo occhio su un monitor 3D |

La disposizione viene applicata subito ed è quella usata all'avvio di StereoSat. Mentre la finestra
«[Stereo SBS](../pestana-inicio/vision-estereoscopica.md)» (occhiali side-by-side) è aperta, la finestra
principale mostra una sola immagine.

## Quad-buffer

Con «Quad-buffer», la scheda grafica invia al monitor 3D un'immagine per ciascun occhio, senza comprimerle
né modificarne i colori. Servono una scheda grafica, un driver e un monitor compatibili con la modalità
schermo 3D di Windows, oltre agli occhiali del monitor.

1. Apri le Impostazioni di Windows e vai in «Sistema» > «Schermo».
2. Attiva la modalità schermo 3D (3D display mode). Se l'opzione non compare, la scheda grafica, il driver o
   il monitor non sono compatibili con la modalità schermo 3D di Windows.
3. In StereoSat, scegli «Quad-buffer» in «Disposizione».

Se disattivi la modalità schermo 3D, StereoSat mostra una sola immagine e la sezione «Stereoscopia» indica il
motivo. Quando riattivi la modalità schermo 3D, StereoSat torna allo stereo senza riavviarsi.

## Nord nella metà superiore

Quando forma una coppia, StereoSat ruota le immagini affinché lo spostamento tra le due viste di uno stesso
punto, che produce il rilievo, sia orizzontale sullo schermo. Questa rotazione può lasciare il nord del terreno nella metà inferiore.

Se attivi «Nord nella metà superiore» e il nord si trova in basso, StereoSat ruota entrambe le immagini di 180° e scambia l'immagine vista da ciascun occhio, in modo che il
rilievo rimanga corretto. L'opzione è disattivata per impostazione predefinita. Il comando «Nord nella metà
superiore» (`north_in_upper_half`) la attiva e la disattiva dalla [casella dei
comandi](../cuadro-de-comandos.md).
