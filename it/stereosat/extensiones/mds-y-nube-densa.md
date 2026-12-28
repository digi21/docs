# DSM e nuvola densa
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

L'estensione «Calcola DSM» calcola le quote della zona coperta dalle due immagini della coppia. Cerca nelle
due immagini gli stessi dettagli (correlazione densa) e salva il risultato come modello digitale delle superfici (DSM,
una griglia con la quota del terreno e di ciò che si trova sopra di esso), come nuvola di punti LAS (formato di
scambio per nuvole di punti) o in entrambi i formati. Richiede una coppia con coefficienti polinomiali razionali (RPC) e
una [licenza](README.md). Le quote sono ellissoidiche, come quelle degli RPC.

## Calcolare

![Finestra di dialogo «Calcola DSM» con il lato della cella, i file di output e la stima del numero di punti](../../images/stereosat-mds.png)

1. Apri una coppia.
2. Premi «Calcola DSM» nella scheda «DSM», gruppo «Correlazione densa».
3. Regola le opzioni e premi «Calcola».
4. Scegli dove salvare ogni file.
5. Segui l'avanzamento in [Attività in background](../tareas-en-segundo-plano.md).

| Opzione | Effetto | Valore predefinito |
|---|---|---|
| «Lato della cella (m)» | Il lato di ogni cella del DSM. Un lato più piccolo offre più dettagli e richiede più tempo | La dimensione a terra di un pixel dell'immagine sinistra |
| «Salva il DSM come GeoTIFF» | Scrive un GeoTIFF (TIFF con georeferenziazione) | Attiva |
| «Carica il DSM al termine del calcolo» | Aggiunge il DSM al pannello «Livelli» | Attiva; solo con il GeoTIFF |
| «Salva una nuvola di punti LAS con il colore dell'immagine sinistra» | Scrive la nuvola di punti | Disattiva |

Se attivi il salvataggio della nuvola di punti LAS, la finestra di dialogo indica il numero massimo di punti e la dimensione stimata
del file LAS.

## File generati

| File | Nome proposto | Contenuto |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Quote in metri memorizzate in virgola mobile a 32 bit, nel sistema di coordinate della coppia; -32767 indica una cella senza quota |
| LAS 1.2 | Il nome del GeoTIFF con `.las`, oppure `<imagen izquierda>_nube.las` | Un punto al centro di ogni cella con quota, con il colore dell'immagine sinistra |

L'annullamento elimina i file temporanei e conserva i file di destinazione già esistenti.

## Zone senza quota

Una cella rimane senza quota se le due immagini non consentono di individuare lo stesso dettaglio: superfici uniformi,
acqua, ombre o zone nascoste. I pixel con tutte le bande al valore massimo, come il bordo bianco di
un'immagine, sono considerati senza dati.

## Messaggi frequenti

| Messaggio | Cosa fare |
|---|---|
| «Il lato della cella deve essere un numero maggiore di 0 m.» | Inserisci un numero |
| «Scegli almeno un output: il GeoTIFF o la nuvola di punti LAS.» | Attiva una casella di salvataggio |
| «Il GeoTIFF e il file LAS non possono essere lo stesso file. Scegli un percorso diverso per ciascun file.» | Scegli due percorsi |
| «Con un lato della cella di … m, il DSM avrebbe più di … celle per lato. Scegli un lato della cella maggiore.» | Aumenta il lato della cella |
| «Con questo lato della cella, la griglia ha … celle, più dei … punti consentiti da un file LAS 1.2. Scegli un lato della cella maggiore.» | Aumenta «Lato della cella (m)» o deseleziona «Salva una nuvola di punti LAS con il colore dell'immagine sinistra» |
| «Impossibile aprire il GeoTIFF in scrittura esclusiva. Se il DSM è caricato nel pannello Livelli, rimuovilo dal pannello e calcolalo di nuovo. Dettaglio: …» | Rimuovi il DSM dal pannello |
| «Impossibile leggere l'immagine …: …» | Verifica che l'immagine sia ancora accessibile |
| «Gli intervalli di quote degli RPC delle due immagini (HEIGHT_OFF ± HEIGHT_SCALE) non si sovrappongono o non sono validi.» | Verifica che ogni RPC corrisponda alla propria immagine |
