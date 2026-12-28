# Gruppo «Vai a»
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

Il gruppo «Vai a» della scheda «Home» porta il cursore, il punto del terreno indicato dalla marca centrale, in una
posizione. Entrambi i pulsanti richiedono una coppia aperta e non hanno una scorciatoia predefinita. La scala e la rotazione della
vista non cambiano.

## Vai all'origine

«Vai all'origine» posiziona il cursore nel punto di origine del modello: la longitudine, la latitudine e la quota di
riferimento dei coefficienti polinomiali razionali (RPC, il modello matematico dell'immagine) dell'immagine
sinistra.

## Vai alle coordinate

![Finestra di dialogo «Vai alle coordinate» con i tre sistemi di coordinate e un file di punti aperto](../../images/stereosat-ir-a-coordenadas.png)

1. Premi «Vai alle coordinate».
2. Scegli un'opzione in «Sistema di coordinate».
3. Inserisci le coordinate nella casella di testo, intitolata «X Y [Z]» oppure, per le coordinate geografiche,
   «Longitudine Latitudine [h]». La casella si apre con la posizione attuale del cursore.
4. Premi «OK».

| Sistema | Cosa inserire |
|---|---|
| «Proiettate (UTM) + quota ellissoidica» | X (est), Y (nord) e Z in metri. UTM significa Universale Trasversa di Mercatore |
| «Proiettate (UTM) + quota EGM2008» | X e Y in metri, e Z in metri sul geoide EGM2008, il modello gravitazionale terrestre del 2008 |
| «Geografiche WGS 84 + quota ellissoidica» | Longitudine e latitudine in gradi decimali nel sistema geodetico mondiale del 1984 (WGS 84), e quota in metri |

La quota ellissoidica si misura rispetto all'ellissoide WGS 84. L'opzione EGM2008 è disabilitata se non hai
scaricato la griglia del geoide in [«Geoide»](../configuracion/geoide.md).

Inserisci 2 o 3 numeri separati da spazi, virgole, punti e virgola o tabulazioni. Usa il punto come
separatore decimale, perché la virgola separa i numeri. Senza il terzo numero, il cursore mantiene la quota
attuale. Se «Proietta Z» è attivo e la destinazione include una quota, il cursore assume quella quota.

Se le coordinate non sono valide o il punto si trova fuori da una delle immagini, la finestra rimane aperta e
mostra il motivo in rosso, ad esempio «Il punto … si trova fuori da almeno una delle due immagini della
coppia.» oppure «Sono previsti 2 o 3 numeri (X Y Z); trovati: …».

StereoSat ricorda l'ultimo sistema scelto.

## Scegliere un punto da un file

1. Premi «Apri file di punti…» nella finestra.
2. Seleziona un file di testo.
3. Fai clic su un punto dell'elenco, che mostra «Nome», X, Y, Z e «Descrizione». Le sue coordinate vengono riportate
   nella casella di testo.
4. Verifica che «Sistema di coordinate» corrisponda a quello del file. StereoSat non converte le coordinate.
5. Premi «OK».

Il file contiene un punto per riga, con nome, X, Y, Z e una descrizione facoltativa, separati da
spazi, tabulazioni, virgole, punti e virgola o dal segno di uguale. Usa il punto decimale. StereoSat ignora
la prima riga se è un'intestazione e mostra i numeri delle righe non valide. Esempio:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
