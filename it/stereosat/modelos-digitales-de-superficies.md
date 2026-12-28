# Modelli digitali delle superfici
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Un modello digitale delle superfici (DSM, dall'inglese) è una griglia che memorizza la quota del terreno e di
ciò che vi si trova sopra (edifici, alberi). StereoSat usa i DSM caricati per posizionare il cursore alla quota
corretta e le estensioni li usano per calcolare ortofoto. StereoSat non visualizza i DSM.

## Requisiti del file

- Un file TIFF locale con una sola banda di numeri in virgola mobile a 32 bit.
- Georeferenziazione GeoTIFF (la posizione della griglia sul terreno) con orientamento a nord e senza rotazione.
- Un sistema di riferimento delle coordinate proiettato con codice EPSG (il registro dei sistemi di
  coordinate dell'Associazione internazionale dei produttori di petrolio e gas (IOGP)).
- Quote ellissoidiche (misurate rispetto all'ellissoide, come quelle dei coefficienti polinomiali razionali,
  RPC) oppure quote EGM2008 (riferite al geoide del modello gravitazionale terrestre del 2008, codice
  EPSG 3855).

## Caricare un DSM

1. Premi «Aggiungi immagini…» nel [pannello «Livelli»](panel-capas.md).
2. Seleziona il file del DSM. Puoi selezionare contemporaneamente immagini e DSM.

Il DSM compare sotto le immagini. Per rimuoverlo, premi il pulsante «×» della sua riga.

## Usare il DSM con «Proietta Z»

1. Apri una coppia.
2. Premi [«Proietta Z»](pestana-inicio/raton.md).

Il cursore assume la quota del primo DSM dell'elenco che dispone di una quota nella sua posizione, interpolata tra le
4 celle vicine. Dove nessun DSM dispone di una quota, StereoSat la calcola per correlazione delle due
immagini. StereoSat scrive «(DSM)» o «(correlazione)» dopo la quota mostrata sull'immagine.

## DSM con quote EGM2008

Per usare quote EGM2008 è necessaria la griglia del geoide (933 MB), che contiene la differenza tra le
quote ellissoidiche e quelle EGM2008. Se carichi un DSM EGM2008 senza averla, StereoSat mostra la finestra di dialogo
«Griglia del geoide EGM2008 non scaricata»:

1. Premi «Sì» per scaricare la griglia in background, oppure «No» per scaricarla in seguito dalla sezione
   [«Geoide»](configuracion/geoide.md) delle impostazioni.

Senza la griglia, la riga del DSM termina con «· EGM2008 (griglia non scaricata)» e «Proietta Z» non usa quel DSM.

## Errori di caricamento

La finestra di dialogo «Impossibile caricare il DSM» indica il motivo:

| Motivo nel messaggio | Causa |
|---|---|
| «Impossibile aprire come TIFF» | Il file non può essere letto |
| «non è un DSM supportato» | Non ha una sola banda in virgola mobile a 32 bit |
| «non ha la georeferenziazione GeoTIFF» | Il file non indica dove si trova la griglia |
| «la griglia deve essere orientata a nord, senza rotazione» | La griglia è ruotata |
| «deve essere proiettato» o «non ha un codice EPSG» | Il sistema di coordinate non è supportato |
| «ha un sistema di riferimento verticale delle coordinate» | Il sistema verticale non è EGM2008 |
| «Impossibile creare il sistema di riferimento delle coordinate EPSG» | StereoSat non riconosce quel codice |

## Creare un DSM

L'estensione [DSM e nuvola densa](extensiones/mds-y-nube-densa.md) calcola il DSM di una coppia. Se è
attiva l'opzione «Carica il DSM al termine del calcolo», StereoSat lo carica nel pannello «Livelli».
