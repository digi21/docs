# Geoide
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

La sezione «Geoide» scarica la griglia del geoide EGM2008. Il geoide è la superficie di riferimento delle
quote ortometriche (quelle usate nelle mappe), ed EGM2008 è il modello gravitazionale terrestre del 2008 della
National Geospatial-Intelligence Agency (NGA). La griglia, con passo di 1 minuto d'arco, occupa 933 MB (1 MB = 1.000.000
byte) e non è inclusa in StereoSat.

La griglia è necessaria per:

- mostrare la quota EGM2008 del cursore (vedi [«Coordinate»](coordenadas.md));
- usare un [modello digitale delle superfici](../modelos-digitales-de-superficies.md) (DSM) con quote EGM2008;
- inserire quote EGM2008 in «Vai alle coordinate» e nel file di punti della compensazione a blocchi RPC
  (coefficienti polinomiali razionali).

## Scaricare

1. Premi «Scarica».
2. Conferma in «Scaricare la griglia EGM2008?».
3. Segui l'avanzamento in questa sezione o in [Attività in background](../tareas-en-segundo-plano.md). Premi
   «Annulla» per interrompere il download.

Lo stato passa da «Non scaricata» a «Scaricata (…)». La griglia viene salvata in
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Eliminare

1. Premi «Elimina».
2. Conferma in «Eliminare la griglia EGM2008?». StereoSat smette di mostrare le quote EGM2008.

## Errori

| Messaggio | Cosa fare |
|---|---|
| «Download non riuscito: …» | Controlla la connessione e lo spazio libero e scarica di nuovo |
| «il file scaricato non ha la dimensione prevista. Scaricalo di nuovo.» | Scarica di nuovo |
| «il server non ha inviato dati per 60 secondi. Riprova il download.» | Riprova più tardi |
| «Impossibile eliminare la griglia: …» | Risolvi la causa indicata dal messaggio, ad esempio un file in uso, e riprova a eliminare la griglia |
