# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat è un visualizzatore gratuito di coppie stereoscopiche di immagini satellitari per Windows. Una coppia
stereoscopica è composta da due immagini dello stesso terreno riprese da posizioni diverse. StereoSat legge i
coefficienti polinomiali razionali (RPC, il modello matematico che mette in relazione ogni pixel di un'immagine con
un punto del terreno) delle due immagini, calcola la geometria della coppia e mostra un'immagine per ciascun occhio.

![Finestra di StereoSat con una coppia aperta in anaglifo, il pannello «Livelli» a sinistra e le coordinate sull'immagine](../images/stereosat-ventana.jpg)

## Requisiti

- Windows 10 versione 2004 (build 19041) o successiva, a 64 bit.
- Scheda grafica compatibile con Direct3D 11.
- Connessione a Internet per aprire immagini da un indirizzo web, scaricare la griglia del geoide, aprire
  mappe, installare estensioni e attivare licenze.

L'interfaccia è disponibile in tedesco, catalano, spagnolo, basco, finlandese, francese, galiziano, inglese, italiano, portoghese e svedese.
StereoSat usa la lingua di Windows e, se non è una delle nove, usa l'inglese.

## Parti della finestra

| Parte | Contenuto | Pagina |
|---|---|---|
| Ribbon (barra multifunzione) | La scheda «Home» e le schede delle estensioni installate | [Scheda «Home»](pestana-inicio/README.md) |
| Barra del titolo | Il pulsante «Crea un ticket di supporto», il pulsante «Mostra il tutorial», con un punto interrogativo, e il pulsante «Impostazioni», con un ingranaggio | [Impostazioni](configuracion/README.md) |
| Pannello «Livelli» | Le immagini e i modelli digitali delle superfici caricati | [Pannello «Livelli»](panel-capas.md) |
| Area dell'immagine, al centro | L'immagine o la coppia e le coordinate del cursore | [Primi passi](primeros-pasos.md) |
| Pannello «Attività in background» | L'avanzamento delle conversioni, dei download e dei calcoli | [Attività in background](tareas-en-segundo-plano.md) |
| Pannello «Negozio» | L'installazione delle estensioni | [Negozio](tienda.md) |

StereoSat salva la posizione dei pannelli alla chiusura della finestra e la ripristina all'avvio.

## Aiuto con il tasto F1

Il tasto F1 esegue il comando `help`, che apre nel browser predefinito la pagina della guida relativa
all'elemento attivo dell'interfaccia, nella lingua dell'interfaccia. Ad esempio:

- Con il pannello «Livelli» attivo, F1 apre la pagina del pannello «Livelli».
- Con la finestra delle impostazioni attiva, F1 apre la pagina della sezione selezionata.
- Con una finestra di dialogo o un pannello di un comando aperto, F1 apre la pagina di quel comando.
- Con la scheda «Home» e nessun altro elemento attivo, F1 apre la pagina della scheda «Home».

Se non esiste una pagina della guida per l'elemento attivo dell'interfaccia, F1 apre questa pagina iniziale. Per usare un altro tasto, modifica la scorciatoia
del comando `help` in [Scorciatoie da tastiera](configuracion/atajos.md).

## Supporto tecnico

Per fare una domanda a Digi21 o segnalare un problema, premi il pulsante «Crea un ticket di supporto»
sulla barra del titolo, a sinistra del punto interrogativo. La procedura è descritta in
[Segnalare un problema](configuracion/acerca-de.md#segnalare-un-problema).

## Indice

- [Primi passi](primeros-pasos.md)
- [Aprire immagini](abrir-imagenes.md)
- [Pannello «Livelli»](panel-capas.md)
- [Modelli digitali delle superfici](modelos-digitales-de-superficies.md)
- [Scheda «Home»](pestana-inicio/README.md)
- [Casella dei comandi](cuadro-de-comandos.md)
- [Attività in background](tareas-en-segundo-plano.md)
- [Negozio](tienda.md)
- [Impostazioni](configuracion/README.md)
- [Estensioni](extensiones/README.md)

## File di StereoSat

| File o cartella | Contenuto |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Le opzioni di configurazione |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | La posizione dei pannelli |
| `%LOCALAPPDATA%\StereoSat\` | La griglia del geoide, le estensioni installate e i relativi dati, e l'autorizzazione all'uso |
| `%TEMP%\StereoSat.WinUI.log` | Il registro degli errori; invialo se segnali un problema |

Nella versione installata da Microsoft Store, Windows può reindirizzare `%APPDATA%` e `%LOCALAPPDATA%` alla
cartella dei dati dell'applicazione.
