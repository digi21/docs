# Ortofoto
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

L'estensione «Calcola ortofoto» genera un'ortofoto: un'immagine senza gli spostamenti dovuti alla prospettiva e
al rilievo, sovrapponibile a una mappa. Usa una delle due immagini della coppia e le quote di un
modello digitale delle superfici (DSM) oppure una quota costante. Richiede una coppia con coefficienti polinomiali
razionali (RPC) e una [licenza](README.md).

## Calcolare

![Parte superiore della finestra di dialogo «Calcola ortofoto», con l'immagine di origine e la dimensione del pixel](../../images/stereosat-ortofoto.png)

![Parte inferiore della finestra di dialogo «Calcola ortofoto», con la zona, l'interpolazione e le opzioni di output](../../images/stereosat-ortofoto-opciones.png)

1. Apri una coppia e, se vuoi usare un DSM, caricalo nel [pannello «Livelli»](../panel-capas.md).
2. Premi «Calcola ortofoto» nella scheda «Ortofoto», gruppo «Ortorettifica».
3. Regola le opzioni e premi «Calcola».
4. Scegli il nome del GeoTIFF. Viene proposto `<imagen>_orto.tif`.
5. Segui l'avanzamento in [Attività in background](../tareas-en-segundo-plano.md).

| Opzione | Valori | Valore predefinito |
|---|---|---|
| «Immagine di origine» | «Immagine sinistra» o «Immagine destra» | Sinistra |
| «Dimensione del pixel (m)» | Maggiore di 0 | La dimensione a terra di un pixel dell'immagine |
| «Quote» | «DSM del pannello Livelli» o «Quota costante» | «DSM del pannello Livelli» |
| «Quota ellissoidica costante (m)» | Solo con «Quota costante» | La quota del cursore o, se non disponibile, quella di riferimento dell'RPC |
| «Distanza massima di ricerca per riempire i vuoti del DSM (m)» | Da 0 a 100, estremi inclusi; 0 disattiva il riempimento dei vuoti del DSM | 10 |
| «Zona» | «Impronta dell'immagine» (la zona coperta) o «Rettangolo» | Impronta |
| «Est minimo (m)», «Nord minimo (m)», «Est massimo (m)», «Nord massimo (m)» | Solo con «Rettangolo» | Il rettangolo che racchiude l'impronta |
| «Interpolazione» | «Vicino più prossimo», «Bilineare» o «Bicubica» | «Bilineare» |
| «Salva un canale alfa (trasparenza)» | Sì o no | Sì |
| «Scrivi anche un file TIFF World File (.tfw)» | Sì o no | No |
| «Aggiungi l'ortofoto al pannello Livelli» | Sì o no | Sì |

Se sono presenti più DSM, StereoSat usa, per ogni punto di output, il primo dell'elenco che fornisce una quota
in quel punto. Il riempimento dei vuoti stima la
quota delle piccole zone senza dati, come quelle accanto agli alberi.

La finestra di dialogo mostra la dimensione massima stimata senza compressione. Durante il calcolo, il disco deve avere uno spazio libero
pari a quattro volte questa dimensione.

## File generati

- Un GeoTIFF ottimizzato per il cloud (COG, con tasselli e livelli a risoluzione ridotta) con tutte le bande dell'immagine
  e, se lo scegli, un canale alfa. Con il canale alfa, i pixel senza quota o senza immagine sono trasparenti.
- Se lo scegli, un file `.tfw`, un testo di 6 righe con la posizione e la dimensione del pixel.

## Limitazioni

StereoSat non rileva le occlusioni: con un DSM, l'ortofoto può ripetere le facciate su zone del terreno che
non compaiono nell'immagine di origine. Inoltre, non unisce le due immagini in un mosaico.

## Messaggi frequenti

| Messaggio | Cosa fare |
|---|---|
| «Nessun DSM del pannello Livelli fornisce quote. Carica un DSM o scegli una quota costante.» | Carica un DSM che copra la zona |
| «Il rettangolo che racchiude i DSM del pannello Livelli che forniscono quote non si sovrappone all'impronta dell'immagine ….» | Carica un DSM della zona |
| «La dimensione del pixel deve essere un numero maggiore di 0 m.» | Inserisci un numero |
| «Con una dimensione del pixel di … m, l'ortofoto avrebbe più di … pixel per lato. Scegli una dimensione del pixel maggiore o una zona più piccola.» | Aumenta il valore di «Dimensione del pixel (m)» |
| «Il disco di … ha … GB liberi e il calcolo richiede … GB (quattro volte la dimensione non compressa dell'ortofoto).» | Libera spazio o scegli un altro disco |
| «L'ortofoto non può sostituire …. Se l'immagine di destinazione è caricata nel pannello Livelli, rimuovila e riprova.» | Rimuovila dal pannello o usa un altro nome |
