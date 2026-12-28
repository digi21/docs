# Primi passi
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Questa pagina descrive le operazioni di base: aprire un modello di esempio, visualizzarlo in stereo, spostarti al suo interno e
leggere la quota del terreno. Una coppia stereoscopica, detta anche modello, è costituita da due immagini dello stesso
terreno riprese da posizioni diverse.

## Aprire il modello di esempio

Il modello di esempio si trova su Internet, quindi è necessaria una connessione.

1. Avvia StereoSat.
2. Premi il pulsante «Aggiungi da URL…», con l'icona di una nuvola, nel pannello «Livelli». Se il pannello è
   nascosto sul bordo sinistro, premi prima la sua scheda «Livelli».
3. Verifica che nella finestra di dialogo «Apri da URL» sia presente il collegamento dell'esempio e che gli elenchi
   «Immagine sinistra» e «Immagine destra» mostrino le immagini. Se non è ancora visualizzata alcuna immagine, StereoSat seleziona
   `WV3_2015-12-18_A.tif` a sinistra e `WV3_2015-12-18_B.tif` a destra.
4. Premi «Apri».

Il modello mostra San Fernando (Argentina) con immagini WorldView-3, per gentile concessione di DigitalGlobe, dal
set di dati IARPA MVS3DM. Ogni immagine ha 8 bande, di cui due nel vicino infrarosso. StereoSat
scarica solo le parti delle immagini che visualizza.

![Finestra di dialogo «Apri da URL» con il collegamento al modello di esempio e le due immagini selezionate](../images/stereosat-primeros-pasos-url.png)

Per aprire le tue immagini, consulta [Aprire immagini](abrir-imagenes.md).

## Scegliere la disposizione stereoscopica

Dopo l'installazione di StereoSat, la disposizione è «Monoscopica», che mostra una sola immagine.

1. Premi il pulsante «Impostazioni» (l'ingranaggio nella barra del titolo).
2. Seleziona la sezione [«Stereoscopia»](configuracion/estereoscopia.md).
3. In «Disposizione», scegli l'opzione adatta alla tua attrezzatura. Se usi occhiali anaglifici rossi e ciano,
   scegli «Anaglifo». Con un monitor 3D compatibile con la modalità schermo 3D di Windows, scegli
   [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

StereoSat applica subito la modifica. L'anaglifo è un'immagine che contiene le due viste in colori
diversi, e gli occhiali fanno arrivare a ciascun occhio la vista corrispondente.

## Spostare l'immagine con il mouse

1. Premi la barra spaziatrice oppure il pulsante «Sposta immagine con il mouse» nel gruppo «Mouse».
2. Muovi il mouse. La marca al centro avanza sull'immagine nella direzione del mouse.
3. Ruota la rotellina per cambiare lo zoom. Con una coppia, tieni premuto Maiusc e ruota la rotellina per aumentare o diminuire
   la quota del cursore. Se preferisci cambiare la quota con la sola rotellina, scegli «Mouse XYZ» nella sezione
   [«Mouse»](configuracion/ratones.md) delle impostazioni.
4. Premi la barra spaziatrice o Esc per disattivare la cattura del mouse.

Mentre tieni premuto Ctrl, il mouse viene temporaneamente liberato.

Anche senza attivare questa modalità, puoi trascinare l'immagine con il pulsante sinistro o centrale, ruotare la rotellina
per cambiare lo zoom e fare doppio clic per adattare l'immagine alla finestra.

## Proiettare Z

Con una coppia, il cursore è un punto del terreno: ha una posizione orizzontale e una quota. La quota è
corretta quando la marca appare appoggiata sul terreno in rilievo.

1. Premi il pulsante «Proietta Z» nel gruppo «Mouse».
2. Sposta l'immagine. StereoSat posiziona automaticamente il cursore sul terreno usando la quota di un modello
   digitale delle superfici (DSM, una griglia di quote) oppure, se nessun DSM caricato fornisce una quota nella posizione
   del cursore, la quota calcolata per correlazione delle due immagini, cioè cercando gli stessi dettagli in entrambe.
3. Leggi la quota nel testo nell'angolo inferiore sinistro dell'immagine.

## Cambiare lo zoom

Usa i pulsanti «Zoom avanti», «Zoom indietro», «Zoom estensioni» e «Zoom 1x1» del gruppo «Zoom», descritti in
[Zoom](pestana-inicio/zoom.md).

## Rivedere il tutorial

StereoSat mostra un tutorial al primo avvio. Ogni passaggio ti chiede di eseguire un'azione, ad esempio premere un pulsante,
e prosegue quando la esegui. «Salta questo passaggio» passa al successivo e «Esci dal tutorial» lo chiude. Se lo completi
o lo chiudi, StereoSat non lo mostra più automaticamente. Per rivederlo, premi il pulsante con il punto interrogativo, «Mostra il
tutorial», nella barra del titolo. Puoi anche eseguire il comando «Mostra il tutorial» dalla [casella dei comandi](cuadro-de-comandos.md).
