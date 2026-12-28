# Aprire immagini
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat apre immagini dal tuo computer e da un contenitore di Azure Blob Storage (un archivio di file nel
cloud di Microsoft). Ogni immagine aperta compare nel [pannello «Livelli»](panel-capas.md).

## Formati

| Formato | Dal tuo computer | Da un indirizzo web (URL) |
|---|---|---|
| TIFF a tessere (suddiviso in blocchi quadrati) | Sì | Sì |
| COG (Cloud Optimized GeoTIFF, un TIFF a tessere con livelli a risoluzione ridotta) | Sì | Sì |
| TIFF a strisce (suddiviso in righe) | Sì, dopo la conversione in COG | No |
| JPEG 2000 (`.jp2`, `.j2k`) | Sì, dopo la conversione in COG | No |
| Prodotto DIMAP (formato di distribuzione di immagini come quelle Pléiades; si apre il file `DIM_*.XML`) con immagini JPEG 2000 | Sì, dopo la conversione in COG | No |

I campioni devono essere numeri interi senza segno a 8 o 16 bit (12 bit con compressione JPEG).

## Coefficienti RPC

Per formare una coppia, entrambe le immagini devono avere i propri coefficienti polinomiali razionali (RPC), il modello
che mette in relazione ogni pixel con un punto del terreno. StereoSat li cerca:

- nell'immagine stessa (tag TIFF 50844);
- nei file della stessa cartella `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` e `DIM_*.xml`.

Se StereoSat non trova gli RPC di un'immagine della coppia, ti chiede di scegliere il file. Se accanto all'immagine è presente un
file `<nombre de la imagen>.digi3d_rpcba`, StereoSat applica agli RPC la correzione che contiene.
Questo file viene scritto dalla [compensazione in blocco degli RPC](extensiones/ajuste-en-bloque-de-rpc.md).

## Aprire file dal tuo computer

1. Premi «Aggiungi immagini…» nel pannello «Livelli».
2. Seleziona uno o più file.
3. Premi «Apri» nella finestra di selezione dei file.

Se al centro della finestra non è ancora visualizzata alcuna immagine:

- Con un file, StereoSat mostra quell'immagine.
- Con due file, StereoSat li mostra come coppia stereoscopica: il primo è l'immagine dell'occhio
  sinistro e il secondo quella dell'occhio destro.
- Con tre o più file, StereoSat mostra la prima immagine e aggiunge le altre all'elenco del pannello «Livelli».

Se è già visualizzata un'immagine o una coppia, StereoSat mantiene la vista corrente e aggiunge le nuove immagini
all'elenco del pannello «Livelli». Per visualizzarle, usa i pulsanti della rispettiva riga (vedi [Pannello «Livelli»](panel-capas.md)).

Il comando «Apri immagine…» della [casella dei comandi](cuadro-de-comandos.md) apre la stessa finestra di selezione dei file
di «Aggiungi immagini…».
Il comando «Apri coppia stereoscopica…» chiede due file, uno dopo l'altro: prima l'immagine sinistra e
poi quella destra.

Un file TIFF locale con una sola banda in virgola mobile a 32 bit viene caricato come
[modello digitale delle superfici](modelos-digitales-de-superficies.md), non come immagine.

## Convertire un TIFF a strisce

StereoSat mostra la finestra di dialogo «Convertire il TIFF in un COG?». Il file originale non viene modificato.

1. Premi «Converti» per creare `<nombre>_cog.tif` nella cartella dell'immagine, oppure «Scegli percorso…» per
   salvarlo in un'altra cartella.
2. Attendi il termine della conversione. StereoSat carica la copia.

## Convertire un JPEG 2000 o un prodotto DIMAP

Quando riapri un'immagine JPEG 2000 o un prodotto DIMAP, StereoSat riutilizza il COG esistente, a meno che i
file originali non siano cambiati.

1. Nella finestra di dialogo «Convertire l'immagine JPEG 2000 in un COG?», controlla il percorso del COG, le dimensioni stimate e lo
   spazio libero necessario.
2. Premi «Converti» o «Scegli percorso…».
3. Segui l'avanzamento in [Attività in background](tareas-en-segundo-plano.md).

Le conversioni vengono eseguite una alla volta. Le parti di un prodotto DIMAP formano un'unica immagine. Nel caso di una
coppia, StereoSat carica entrambe le immagini al termine delle due conversioni. «Converti» è disabilitato
se la destinazione non è valida, e la finestra di dialogo ne indica il motivo (ad esempio, spazio insufficiente sul disco).

## Aprire da un indirizzo web

Il collegamento deve puntare a un contenitore pubblico oppure includere una firma di accesso condiviso (SAS, un'autorizzazione
temporanea inclusa nel collegamento) che consenta di leggere ed elencare i file. Il collegamento può terminare con una cartella del
contenitore.

1. Premi «Aggiungi da URL…» nel pannello «Livelli».
2. Incolla il collegamento in «Collegamento del contenitore».
3. Premi «Mostra immagini». Gli elenchi mostrano i file `.tif` e `.tiff`.
4. Seleziona l'immagine sinistra e quella destra. Per caricare una sola immagine, scegli «(nessuna)» in
   «Immagine destra».
5. Premi «Apri».

Il comando «Apri immagine da URL…» mostra la finestra di dialogo con un elenco di immagini.
Il comando «Apri coppia stereoscopica da URL…» mostra la finestra di dialogo con elenchi separati per le immagini
sinistra e destra. StereoSat non salva la firma SAS nel registro né nelle impostazioni.

## Messaggi di errore

| Messaggio | Cosa fare |
|---|---|
| «La firma di accesso del collegamento è scaduta il … Richiedi un nuovo collegamento.» | Richiedi un nuovo collegamento al proprietario del contenitore |
| «La firma di accesso deve consentire di leggere ed elencare (sp=rl).» | Richiedi un collegamento con autorizzazioni di lettura ed elenco |
| «Il contenitore non contiene immagini .tif o .tiff.» | Controlla la cartella indicata nel collegamento |
| «L'immagine non è a tessere» | Se l'immagine è remota, convertila in COG e caricala nel contenitore |
| «Coefficienti RPC non trovati» | Copia il file RPC accanto all'immagine oppure selezionalo quando StereoSat lo richiede |
| «Le immagini non si sovrappongono» | Scegli due immagini che coprano lo stesso terreno |
| «Le due immagini sono lo stesso file» | Scegli due immagini diverse |
| «Compressione non supportata», «Modello di colore non supportato» o «Formato dei campioni non supportato» | Converti l'immagine in un formato supportato |

Se la firma SAS scade mentre l'immagine è aperta, StereoSat richiede un nuovo collegamento allo stesso contenitore.
