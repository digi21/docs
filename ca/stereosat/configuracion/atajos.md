# Dreceres de teclat
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

La secció «Dreceres de teclat» assigna tecles a les ordres. Una drecera pot ser una combinació, com ara
Ctrl+K, o dues combinacions seguides, com ara Ctrl+K i després Ctrl+L. Les dreceres per defecte són a la taula
del [quadre d'ordres](../cuadro-de-comandos.md).

![Secció «Dreceres de teclat» amb els camps per assignar una combinació i la taula d'ordres](../../images/stereosat-atajos.png)

La taula mostra «Ordre», «Nom de l'ordre», «Drecera», «Per defecte» i «Nota». La nota indica si la drecera
per defecte no s'aplica perquè entra en conflicte amb una altra drecera. «Cerca per ordre, nom de l'ordre o tecles»
filtra la taula.

## Assignar una drecera

1. Fes clic a la casella «Combinació» i prem les tecles. Per a una drecera de dos passos, prem tot seguit
   la segona combinació.
2. Tria l'ordre a «Ordre».
3. Prem «Assigna».
4. Si les tecles ja pertanyen a una altra ordre, confirma a «Vols substituir la drecera?» amb «Substitueix».

El botó «Esborra la combinació» buida la casella.

## Botons de cada fila

| Botó | Acció |
|---|---|
| «Selecciona aquesta ordre per capturar una drecera» | Porta l'ordre al camp «Ordre» |
| «Treu aquesta drecera» | Deixa l'ordre sense aquesta drecera |
| «Restableix les dreceres d'aquesta ordre a la drecera per defecte» | Recupera la drecera per defecte |

Els canvis s'apliquen sense reiniciar StereoSat.

## Tecles especials

- F1 és la drecera per defecte de l'ordre `help`, que obre l'ajuda. Pots assignar una altra drecera a l'ordre `help` o treure la drecera d'aquesta ordre.
- Esc sense Ctrl ni Alt no pot ser el segon pas d'una drecera, perquè cancel·la l'espera del segon pas.
- El primer pas d'una drecera de dos passos no pot ser alhora una drecera d'un pas.
- Sense Ctrl ni Alt, algunes tecles les fa servir el ribbon per moure-s'hi amb el teclat. Si les assignes, el
  ribbon deixa de rebre-les.

Les dreceres no actuen mentre escrius en un quadre de text o hi ha un quadre o un menú obert. La drecera de
`help` sí que actua en aquests casos si és una tecla de funció (F1 a F24) o una combinació amb Ctrl o Alt que no es
faci servir per editar text. Les combinacions que es fan servir per editar text, com ara Ctrl+C, en queden excloses.
