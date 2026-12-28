# Gruppo «Immagine»
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

Il gruppo «Immagine» della scheda «Home» cambia l'aspetto delle immagini. Non modifica i file. I due
pulsanti aprono ciascuno un pannello di controlli.

## Regolazioni immagine

![Pannello a discesa «Regolazioni immagine» con la luminosità, il contrasto e la gamma](../../images/stereosat-ajustes-de-imagen.png)

| Controllo | Effetto |
|---|---|
| «Luminosità (%)» | Schiarisce o scurisce; da -100 a 100, estremi inclusi |
| «Contrasto (%)» | Aumenta o riduce la differenza tra chiari e scuri; da -100 a 100 |
| «Gamma» | Schiarisce o scurisce i toni medi; da 0,1 a 10 |
| «Negativo» | Inverte i colori |
| «Scala di grigi» | Mostra l'immagine in bianco e nero |
| «Ripristina» | Rimuove tutte le regolazioni |

Le regolazioni si applicano a entrambe le immagini e non vengono salvate: StereoSat si avvia senza regolazioni.

## Bande

Una banda è ciascuno dei canali di un'immagine multispettrale. «Bande» permette di scegliere quali bande visualizzare come
rosso, verde e blu sullo schermo.

![Pannello a discesa «Bande» con «Infrarosso in falsi colori» selezionato](../../images/stereosat-bandas.png)

| Opzione | Mostra | Requisito |
|---|---|---|
| «Colore naturale» | I colori visibili all'occhio (opzione iniziale) | Nessuno |
| «Infrarosso in falsi colori» | La vegetazione in tonalità rosse | 3 bande o più, con infrarosso vicino, rosso e verde |
| «Acqua e costa» | Dettagli dell'acqua e della costa | 3 bande o più, con verde, blu e blu costiero |
| «Una banda in scala di grigi» | La banda che scegli nell'elenco | 2 bande o più |
| «Personalizzata» | Le tre bande che scegli per rosso, verde e blu | 3 bande o più |
| «Ripristina» | Torna a «Colore naturale» | |

Le bande di trasparenza non vengono conteggiate. Le opzioni non supportate dall'immagine sono disabilitate. Con una
coppia, entrambe le immagini devono avere le bande scelte. Il pannello indica da dove proviene l'ordine delle
bande:

- «Ordine delle bande letto dai metadati dell'immagine.»
- «Ordine delle bande scelto nel pannello «Livelli».»
- «Ordine delle bande presunto. Per cambiarlo, fai clic con il pulsante destro sull'immagine in «Livelli».» Vedi
  [Ordine delle bande](../panel-capas.md).

Un'immagine con rosso, verde e blu non ha né infrarosso né blu costiero, quindi «Infrarosso in falsi colori» e
«Acqua e costa» sono disabilitate. Il modello di esempio di [Primi passi](../primeros-pasos.md) ha 8
bande e supporta tutte le opzioni.

Per visualizzare altre bande:

1. Premi «Bande».
2. Seleziona un'opzione.
3. In «Una banda in scala di grigi» o «Personalizzata», scegli le bande negli elenchi.

Con la disposizione «Anaglifo», se i tre canali non mostrano la stessa banda, l'anaglifo fornisce a ciascun
occhio una banda diversa e il rilievo si percepisce male. Il pannello lo segnala; premi «Mostra in scala di grigi» per
attivare «Scala di grigi».

La scelta viene mantenuta finché non chiudi StereoSat. Con immagini a 16 bit, StereoSat regola
automaticamente il contrasto di ciascuna banda.
