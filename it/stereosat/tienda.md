# Negozio
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

Il pannello «Negozio» installa da stereosat.xyz le [estensioni](extensiones/README.md), che aggiungono funzioni a
StereoSat. Per impostazione predefinita, il pannello è nascosto sul bordo destro della finestra. Aprilo dalla scheda «Negozio» o con
il comando `store` della [casella dei comandi](cuadro-de-comandos.md). Richiede una connessione a Internet.

![Pannello «Negozio» con l'elenco delle estensioni e la scheda di una di esse](../images/stereosat-tienda.png)

## L'elenco e la scheda

L'elenco distingue tra «Installate» e «Disponibili». Selezionando un'estensione compare la relativa scheda, con le
schede «Dettagli», «Istruzioni» e «Novità».

| Controllo | Azione |
|---|---|
| «Cerca estensioni» | Filtra l'elenco |
| «Cerca con un codice di accesso» | Mostra un'estensione nascosta tramite il codice di 20 lettere e cifre, o il collegamento, che ti ha inviato lo sviluppatore |
| «Aggiorna il catalogo» | Scarica di nuovo l'elenco |
| «Annulla l'operazione in corso» | Interrompe il download o l'installazione |
| «Chiudi la scheda» | Torna all'elenco |
| «Vedi la scheda su stereosat.xyz» | Apre la scheda nel browser |

## Installare un'estensione

1. Seleziona l'estensione.
2. Premi «Installa».
3. Conferma nella finestra «Installa …». L'estensione esegue codice sul tuo computer con gli stessi permessi di
   StereoSat; Digi21 verifica ogni versione prima di pubblicarla.
4. Chiudi e riapri StereoSat. Le estensioni vengono caricate all'avvio.

Le estensioni vengono installate in `%LOCALAPPDATA%\StereoSat\extensions`.

## Licenza e dimostrazione

Un'estensione a pagamento richiede che su questo computer sia attivata una licenza del modulo dell'estensione
(vedi [«Licenze»](configuracion/licencias.md)). Alcune offrono una dimostrazione gratuita per un certo numero
di giorni.

1. Seleziona l'estensione.
2. Premi «Richiedi una dimostrazione».
3. Se compare la finestra «Questo computer non è attivato», continua: StereoSat apre la pagina di registrazione nel
   browser e mostra il codice nella sezione «Licenze». Approva la registrazione. StereoSat richiede nuovamente la
   dimostrazione.
4. Se l'estensione non è installata, installala. Riavvia StereoSat.

Ogni account e ogni computer possono avere una sola dimostrazione per modulo.

Se esegui un comando di un'estensione a pagamento senza una licenza per quell'estensione, StereoSat mostra
«Licenza necessaria» con il pulsante «Apri il
Negozio».

## Aggiornare e disinstallare

StereoSat verifica la disponibilità di nuove versioni e mostra un avviso sull'immagine con il pulsante «Apri il Negozio».
Per aggiornare, premi «Installa la versione …» e riavvia StereoSat. Per rimuovere un'estensione, premi
«Disinstalla».

Le versioni beta (di prova) si installano con «Installa la versione beta …». Premi «Torna alla versione stabile …»
per sostituire la versione beta installata dell'estensione con la sua versione stabile.

## Messaggi frequenti

| Messaggio | Cosa fare |
|---|---|
| «Impossibile scaricare da stereosat.xyz il catalogo del negozio o l'elenco delle versioni ritirate.» | Verifica la connessione e premi «Aggiorna il catalogo» |
| «Richiede StereoSat … o successivo» | Premi «Aggiorna StereoSat in Microsoft Store» |
| «Il pacchetto scaricato non corrisponde al manifesto firmato; non è stato installato.» | Installa di nuovo l'estensione |
| «La versione … è stata pubblicata dopo la scadenza del supporto della tua licenza (…)» | Rinnova il supporto o acquista una nuova licenza |
| «Licenza attivata. Riavvia StereoSat per caricare l'estensione.» | Riavvia StereoSat |
