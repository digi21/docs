# Attività in background
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Il pannello «Attività in background», sotto l'immagine, mostra le operazioni lunghe che StereoSat esegue
mentre continui a usare il programma:

- la conversione di immagini JPEG 2000 e prodotti DIMAP (formato di distribuzione delle immagini satellitari) in COG
  (Cloud Optimized GeoTIFF);
- il download della griglia del geoide EGM2008 (la differenza tra quote ellissoidiche e quote sul
  geoide);
- i calcoli delle estensioni: DSM (modello digitale delle superfici), nuvola di punti e ortofoto.

![Pannello «Attività in background» con un'attività terminata, una con errore e un'altra in corso](../images/stereosat-tareas.png)

Se non ci sono attività, il pannello mostra «Nessuna attività in background». Il pannello richiama l'attenzione quando inizia
un'attività.

## Elementi di una riga

Ogni attività ha un nome, uno stato, una barra di avanzamento e un pulsante.

| Stato | Significato |
|---|---|
| Testo della fase in corso, ad esempio «Scrittura del COG» | L'attività è ancora in corso |
| «Annullamento…» | Hai premuto il pulsante di annullamento |
| «Attività terminata» | L'attività è terminata correttamente |
| «Annullata» | L'attività è stata annullata |
| «Errore: …» | L'attività non è riuscita; il testo indica il motivo |

## Annullare o rimuovere un'attività

1. Premi il pulsante «Annulla» di un'attività in corso per interromperla. StereoSat elimina i file
   temporanei.
2. Premi il pulsante «Rimuovi» di un'attività terminata per eliminarne la riga.
3. Premi «Rimuovi le attività terminate» per eliminare tutte le righe delle attività non più in corso.

StereoSat non rimuove automaticamente alcuna riga. Una richiesta di annullamento ricevuta mentre l'attività scrive
i file di destinazione può non interrompere la scrittura; in questo caso, l'attività termina e scrive i
file di destinazione.

## Chiudere StereoSat con attività in corso

StereoSat mostra la finestra «Chiudere StereoSat?» con il numero di attività in corso.

1. Premi «Lascia StereoSat aperto» per continuare a lavorare. È l'opzione predefinita.
2. Premi «Annulla le attività e chiudi» per interromperle. StereoSat attende fino a 30 secondi che terminino
   e mostra «Annullamento delle attività in background prima di chiudere StereoSat…».
