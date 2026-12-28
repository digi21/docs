# Compensazione a blocchi RPC
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

L'estensione «Compensazione a blocchi RPC» corregge i coefficienti polinomiali razionali (RPC, il modello che
collega ogni pixel a un punto del terreno) delle due immagini della coppia per farle coincidere con punti
noti. Usa punti di appoggio (con coordinate note) e punti di legame (lo stesso dettaglio misurato nelle due
immagini, senza coordinate note del terreno). Richiede una coppia di immagini locali con RPC e una [licenza](README.md).

![Pannello «Compensazione a blocchi RPC» con i punti misurati e la tabella dei residui](../../images/stereosat-ajuste-rpc.png)

## Preparare il file di punti

Un punto per riga: nome, X, Y, Z e, se vuoi, una descrizione. I campi sono separati da spazi,
tabulazioni, virgole, punti e virgola o dal segno uguale, e i numeri usano il punto decimale. I file possono essere
`.txt`, `.csv` o `.xyz`, in UTF-8 o Windows-1252. Non possono esserci due punti con lo stesso nome.

## Eseguire la compensazione

1. Apri una coppia e premi «Compensazione a blocchi RPC» nella scheda «Compensazione», gruppo «Orientamento». Il pannello si
   apre a destra.
2. Scegli «Sistema di coordinate del file»: «Proiettate (UTM) + quota ellissoidica», «Proiettate (UTM) +
   quota EGM2008» o «Geografiche WGS 84 + quota ellissoidica». UTM è la proiezione Universale Trasversa di
   Mercatore, WGS 84 è il sistema geodetico mondiale del 1984 ed EGM2008 è il geoide del modello gravitazionale del 2008,
   che richiede la [griglia](../configuracion/geoide.md).
3. Premi «Apri file di punti…», sotto «File di punti», e seleziona il file.
4. Attiva [«Sposta immagine con il mouse»](../pestana-inicio/raton.md) (barra spaziatrice).
5. Seleziona un punto, premi «Misura», porta il riferimento sul dettaglio in pianta e in quota, quindi premi il
   pulsante sinistro.
6. Ripeti con gli altri punti. Per un punto di legame, premi «Aggiungi punto di legame» e misuralo.
7. Controlla i residui.
8. Premi «Applica» e conferma in «Sostituire le correzioni dell'RPC».

## Pulsanti e opzioni del pannello

| Controllo | Azione |
|---|---|
| «Misura» | Misura il punto selezionato |
| «Aggiungi punto di legame» | Misura un nuovo punto di legame |
| «Rimuovi misura» | Elimina la misura; se è un punto di legame, elimina il punto |
| «Salta» | Seleziona il punto di appoggio successivo senza misurare |
| «Residuo max. immagine» | Va al punto con l'errore maggiore in pixel in una delle immagini |
| «Residuo max. a terra» | Va al punto di appoggio con l'errore maggiore in metri |
| «Salva report…» | Salva un report di testo (nome proposto: `informe-ajuste-en-bloque-de-rpc.txt`) |
| «Applica» | Scrive le correzioni, mostra di nuovo la coppia e termina il comando |
| «Seleziona automaticamente il punto di appoggio successivo e richiedine la misura» | Attiva per impostazione predefinita |

La tabella mostra il «Nome», il «Tipo» («Appoggio» o «Legame»), se è «Misurato», la posizione in pixel in ogni
immagine («Riga S (px)», «Col. S (px)», «Riga D (px)» e «Col. D (px)»; S indica la sinistra e D la destra) e le
coordinate «E (m)», «N (m)» e «h (m)» (est, nord e quota ellissoidica). «Residui» riassume la media, il massimo e l'RMS (radice della media dei quadrati).

## Quali parametri vengono compensati

| Punti misurati | Compensazione |
|---|---|
| Solo punti di legame, meno di 3 | L'immagine sinistra non viene compensata; quella destra viene solo traslata |
| Un punto di appoggio e almeno un punto di legame | Solo la traslazione (A0, B0) di ogni immagine |
| Solo punti di legame, 3 o più, oppure altri casi | Tutti i parametri |

## File generati

«Applica» scrive `<nombre de la imagen>.digi3d_rpcba` accanto a ogni immagine. StereoSat lo legge ogni volta che
apre l'immagine. Per rimuovere la correzione, elimina i due file. La sessione di misure viene salvata e
ripristinata quando apri la stessa coppia.

## Messaggi frequenti

| Messaggio | Cosa fare |
|---|---|
| «La compensazione richiede immagini locali: un'immagine della coppia è remota.» | Scarica le immagini e aprile dal tuo computer |
| «Impossibile leggere il file di punti …: …» | Correggi il file, ad esempio i nomi duplicati |
| «… righe del file di punti non sono punti di appoggio (ogni punto richiede nome, X, Y e Z) e sono state ignorate.» | Controlla queste righe |
| «Nessun risultato: il calcolo non è arrivato a convergenza.» | Controlla le misure e il sistema di coordinate |
| «Non c'è un risultato valido da applicare.» | Misura punti fino a ottenere un risultato |
| «… punti di appoggio non possono essere convertiti nel sistema di coordinate della coppia (latitudine o longitudine fuori intervallo, oppure conversione non disponibile) e non vengono usati: …» | Controlla il sistema scelto |
