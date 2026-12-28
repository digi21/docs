# Scorciatoie da tastiera
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

La sezione «Scorciatoie da tastiera» assegna tasti ai comandi. Una scorciatoia può essere una combinazione, come
Ctrl+K, oppure due combinazioni in sequenza, come Ctrl+K e poi Ctrl+L. Le scorciatoie predefinite sono nella tabella
della [casella dei comandi](../cuadro-de-comandos.md).

![Sezione «Scorciatoie da tastiera» con i campi per assegnare una combinazione e la tabella dei comandi](../../images/stereosat-atajos.png)

La tabella mostra «Comando», «Nome del comando», «Scorciatoia», «Predefinita» e «Nota». La nota indica se la scorciatoia
predefinita non si applica perché entra in conflitto con un'altra scorciatoia. «Cerca per comando, nome del comando o tasti»
filtra la tabella.

## Assegnare una scorciatoia

1. Fai clic nella casella «Combinazione» e premi i tasti. Per una scorciatoia in due passaggi, premi poi
   la seconda combinazione.
2. Scegli il comando in «Comando».
3. Premi «Assegna».
4. Se i tasti sono già assegnati a un altro comando, conferma in «Sostituire la scorciatoia?» con «Sostituisci».

Il pulsante «Cancella la combinazione» svuota la casella.

## Pulsanti di ogni riga

| Pulsante | Azione |
|---|---|
| «Seleziona questo comando per acquisire una scorciatoia» | Riporta il comando nel campo «Comando» |
| «Rimuovi questa scorciatoia» | Rimuove questa scorciatoia dal comando |
| «Ripristina la scorciatoia predefinita di questo comando» | Ripristina la scorciatoia predefinita |

Le modifiche si applicano senza riavviare StereoSat.

## Tasti speciali

- F1 è la scorciatoia predefinita del comando `help`, che apre la guida. Puoi assegnare un'altra scorciatoia al comando `help` o rimuovere la scorciatoia di quel comando.
- Esc senza Ctrl né Alt non può essere il secondo passaggio di una scorciatoia, perché annulla l'attesa del secondo passaggio.
- Il primo passaggio di una scorciatoia in due passaggi non può essere anche una scorciatoia a un solo passaggio.
- Senza Ctrl né Alt, alcuni tasti vengono usati dal ribbon per spostarsi al suo interno con la tastiera. Se li assegni, il
  ribbon non li riceve più.

Le scorciatoie non funzionano mentre scrivi in una casella di testo o quando è aperta una finestra di dialogo o un menu. La scorciatoia di
`help` funziona anche in questi casi se è un tasto funzione (da F1 a F24) o una combinazione con Ctrl o Alt che non venga
usata per modificare il testo. Le combinazioni usate per modificare il testo, come Ctrl+C, sono escluse.
