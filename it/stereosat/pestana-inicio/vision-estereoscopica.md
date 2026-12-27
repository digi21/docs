# Gruppo «Visione stereoscopica»
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

Il gruppo «Visione stereoscopica», a destra nella scheda «Home», contiene i controlli della marca centrale, degli occhiali
stereoscopici e della finestra di realtà virtuale. La disposizione delle immagini nella finestra principale si sceglie in
[«Stereoscopia»](../configuracion/estereoscopia.md).

## Marca mobile

«Marca mobile» è il segno al centro della vista di ciascun occhio quando è aperta una coppia. Indica la posizione del cursore. Il
pulsante apre un pannello.

1. Scegli in «Forma»: «Croce» (predefinita), «X», «Punto piccolo», «Punto medio» o «Punto grande»
   (cerchi di 3, 5 e 9 pixel di diametro).
2. Scegli il colore in «Colore». Il colore predefinito è il giallo.
3. Premi «Ripristina» per tornare alla croce gialla.

StereoSat salva la forma e il colore.

## Stereo SBS

SBS (side-by-side, fianco a fianco) è il formato degli occhiali e dei monitor 3D che ricevono le due immagini
affiancate. Windows deve rilevare gli occhiali come un secondo monitor.

1. Collega gli occhiali.
2. Premi «Stereo SBS». StereoSat apre sul monitor degli occhiali una finestra a schermo intero con
   l'immagine sinistra nella metà sinistra e quella destra nella metà destra.
3. Premi di nuovo «Stereo SBS» per chiudere la finestra.

Il mouse e la tastiera agiscono sulla finestra principale. La freccia del pulsante apre due voci:

| Voce | Effetto |
|---|---|
| «Full SBS (senza compressione orizzontale)» | L'immagine di ogni occhio occupa metà della larghezza della finestra, senza compressione orizzontale |
| «Half SBS (scala orizzontale al 50%)» | Ogni immagine viene compressa a metà della sua larghezza e gli occhiali la allargano |

Scegli quella impostata negli occhiali. Con Full SBS, la larghezza del monitor deve essere almeno il doppio
dell'altezza; altrimenti StereoSat mostra un avviso. Il monitor si sceglie in
[«Occhiali side-by-side»](../configuracion/gafas-lado-a-lado.md).

| Messaggio | Causa |
|---|---|
| «Windows rileva un solo monitor. …» | Gli occhiali non sono collegati come secondo monitor |
| «Il monitor degli occhiali è stato scollegato …» | Il monitor è stato scollegato oppure la finestra è passata a un altro monitor |

## Finestra VR

Con un visore di realtà virtuale (VR) dotato di un ambiente di esecuzione OpenXR (lo standard di Khronos per
la realtà virtuale), «Finestra VR» mostra la coppia in una finestra piana fissa nella stanza, visibile in
rilievo. Ad esempio, puoi usare un visore Meta Quest collegato al computer con Link.

1. Collega il visore di realtà virtuale e apri il software del produttore. Con un visore Meta Quest, avvia
   Link nel visore.
2. Premi «Finestra VR».
3. Usa StereoSat con il mouse e la tastiera nella finestra principale.
4. Premi di nuovo «Finestra VR» per terminare la sessione di realtà virtuale.

La voce «Ricentra finestra VR» nel menu della freccia del pulsante, abilitata durante la sessione, riposiziona
la finestra davanti alla tua testa. Le dimensioni, la distanza e l'opzione per vedere la stanza
circostante (passthrough) si regolano in [«Realtà virtuale»](../configuracion/realidad-virtual.md). La
finestra di realtà virtuale e quella degli occhiali side-by-side non funzionano contemporaneamente: aprirne una chiude l'altra.

| Messaggio | Cosa fare |
|---|---|
| «Non è disponibile alcun runtime OpenXR. …» | Installa il software del visore e attiva il relativo ambiente di esecuzione OpenXR |
| «Il runtime OpenXR non trova alcun visore. …» | Collega il visore e verifica che il suo software lo rilevi |

## Comandi senza pulsante

Puoi eseguirli dalla [casella dei comandi](../cuadro-de-comandos.md) o con una scorciatoia.

| Comando | Scorciatoia predefinita | Effetto |
|---|---|---|
| «Nord nella metà superiore» | Nessuna | Attiva o disattiva la rotazione di 180° (vedi [«Stereoscopia»](../configuracion/estereoscopia.md)) |
| «Alza immagine destra» | Maiusc + Pag Su | Alza di 1 pixel dello schermo l'immagine dell'occhio destro |
| «Abbassa immagine destra» | Maiusc + Pag Giù | Abbassa di 1 pixel dello schermo l'immagine dell'occhio destro |

Gli ultimi due correggono la parallasse verticale, lo spostamento verticale tra le due immagini che impedisce
di fonderle in rilievo. Richiedono una coppia aperta e si ripetono tenendo premuto il tasto. La correzione non
viene salvata.
