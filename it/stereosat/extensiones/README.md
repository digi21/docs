# Estensioni
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Un'estensione aggiunge funzioni a StereoSat. Puoi installarle dal [Negozio](../tienda.md). Le tre estensioni
di Digi21 sono a pagamento, richiedono una licenza e offrono una dimostrazione di 7 giorni. Ognuna crea una propria
scheda nel ribbon (la barra multifunzione).

| Estensione | Cosa calcola | Scheda | Pagina |
|---|---|---|---|
| DSM e nuvola densa | Il modello digitale delle superfici (DSM, una griglia di quote) e una nuvola di punti del terreno coperto dalle due immagini | «DSM» | [DSM e nuvola densa](mds-y-nube-densa.md) |
| Ortofoto | Un'immagine corretta dagli effetti della prospettiva e del rilievo, sovrapponibile a una mappa | «Ortofoto» | [Ortofoto](ortofoto.md) |
| Compensazione a blocchi RPC | Correzioni dei coefficienti polinomiali razionali (RPC) delle due immagini a partire da punti misurati | «Compensazione» | [Compensazione a blocchi RPC](ajuste-en-bloque-de-rpc.md) |

Tutte e tre richiedono una coppia aperta con RPC.

## Installare un'estensione

1. Apri il [Negozio](../tienda.md).
2. Seleziona l'estensione e premi «Installa».
3. Premi «Richiedi una dimostrazione», oppure attiva la licenza che hai acquistato (vedi
   [«Licenze»](../configuracion/licencias.md)).
4. Chiudi StereoSat e riaprilo.

La scheda dell'estensione appare nel ribbon. Se esegui il relativo comando senza licenza, StereoSat mostra
«Licenza necessaria».

## Scegliere l'estensione

- Per calcolare un DSM o una nuvola di punti dalla coppia, usa DSM e nuvola densa.
- Per ottenere un'immagine sovrapponibile a una mappa, usa Ortofoto. L'estensione Ortofoto può usare il DSM calcolato da DSM e nuvola densa.
- Per correggere la posizione delle immagini con punti di appoggio, usa Compensazione a blocchi RPC prima di
  calcolare il DSM o l'ortofoto.

Le estensioni eseguono i calcoli usando le correzioni che la compensazione salva nei file `.digi3d_rpcba`.
