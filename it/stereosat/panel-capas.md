# Pannello «Livelli»
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

Il pannello «Livelli» contiene le immagini caricate e i [modelli digitali delle
superfici](modelos-digitales-de-superficies.md) (DSM, griglie di quote). Qui scegli quale immagine vede
ciascun occhio.

![Pannello «Livelli» con le immagini sinistra e destra contrassegnate, una terza immagine senza contrassegno e un DSM](../images/stereosat-capas.png)

## Pulsanti

| Pulsante | Azione |
|---|---|
| «Aggiungi immagini…» | Apre file dal tuo computer (vedi [Aprire immagini](abrir-imagenes.md)) |
| «Aggiungi da URL…» (icona di una nuvola) | Apre immagini da un contenitore di Azure Blob Storage |

## Riga di un'immagine

| Elemento | Azione |
|---|---|
| Casella di controllo («Mostra o nascondi l'immagine») | Mostra o nasconde la visualizzazione; l'immagine rimane caricata |
| Nome e dimensioni in pixel | Lasciando fermo il puntatore, mostra il percorso o l'indirizzo web senza la firma di accesso |
| «S» («Immagine dell'occhio sinistro») | Sceglie l'immagine per l'occhio sinistro |
| «D» («Immagine dell'occhio destro») | Sceglie l'immagine per l'occhio destro |
| «×» («Rimuovi immagine») | Rimuove l'immagine dall'elenco delle immagini caricate; non elimina il file |

## Formare una coppia

1. Premi «S» sull'immagine dell'occhio sinistro.
2. Premi «D» sull'immagine dell'occhio destro.

StereoSat mostra la coppia. Ogni contrassegno può essere assegnato al massimo a un'immagine e ogni immagine può avere al massimo un
contrassegno. Con un solo contrassegno, StereoSat mostra solo l'immagine contrassegnata. Se non è possibile formare la coppia (un'immagine
senza coefficienti polinomiali razionali, RPC, oppure due immagini che non si sovrappongono), StereoSat mostra
il motivo e annulla l'ultima assegnazione di «S» o «D» a un'immagine. Se rimuovi dal pannello un'immagine della coppia, StereoSat mostra solo l'altra.

## Menu contestuale di un'immagine

Fai clic con il pulsante destro sulla riga.

| Voce | Azione |
|---|---|
| «Zoom estensioni» | Adatta la vista alla finestra; è abilitata se l'immagine è visualizzata |
| «Mostra solo questa» | Mostra l'immagine senza formare una coppia |
| «Ordine delle bande» | Indica la funzione di ogni banda; compare per le immagini con 2 o più bande |
| «Proprietà…» | Mostra il percorso o l'URL, le dimensioni, i livelli della piramide (copie dell'immagine a risoluzione ridotta), le bande, i bit per campione e l'origine degli RPC |

Un doppio clic sulla riga esegue «Zoom estensioni» se l'immagine è visualizzata; altrimenti, mostra solo quell'immagine.

## Ordine delle bande

Una banda è ciascuno dei canali di un'immagine multispettrale, ad esempio il rosso o il vicino infrarosso.
StereoSat riconosce le bande dai metadati. Se l'immagine non li contiene, presume un ordine: in un'immagine
con 4 bande, blu, verde, rosso e infrarosso. Se i colori non sono corretti, cambia l'ordine:

1. Fai clic con il pulsante destro sull'immagine.
2. Seleziona «Ordine delle bande».
3. Scegli un'opzione.

La prima opzione inizia con «Automatico» e indica l'ordine riconosciuto e la sua origine. Le altre dipendono dal
numero di bande:

| Bande | Opzioni |
|---|---|
| 2 | «Grigio, trasparenza» e «Due bande» |
| 4 | «Rosso, Verde, Blu, Vicino infrarosso 1», «Blu, Verde, Rosso, Vicino infrarosso 1», «Rosso, Verde, Blu, Trasparenza» e «Non identificate» |
| 8 | «WorldView» (seguito dalle relative bande) e «Non identificate» |
| Altro numero, 3 o più | «Non identificate» |

I nomi delle bande usati da StereoSat sono «Blu costiero», «Blu», «Verde», «Giallo», «Rosso», «Bordo del rosso»,
«Vicino infrarosso 1», «Vicino infrarosso 2», «Pancromatica» e «Trasparenza». Una banda di cui non è nota la funzione
si chiama «Banda» seguita dal suo numero. StereoSat memorizza l'opzione per quell'immagine. «Automatico» cancella l'ordine delle bande memorizzato per l'immagine selezionata. Le bande da visualizzare
si scelgono con il pulsante [«Bande»](pestana-inicio/imagen.md).

## Riga di un DSM

I DSM compaiono sotto le immagini, nell'ordine di caricamento. Ogni riga mostra il nome, le dimensioni in
celle, il lato della cella in metri e il pulsante «×» («Rimuovi DSM»). StereoSat non visualizza i DSM.
