# Botiga
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

El panell «Botiga» instal·la [extensions](extensiones/README.md), que afegeixen funcions a StereoSat, des de
stereosat.xyz. Per defecte, el panell està ocult a la vora dreta de la finestra. Obre'l amb la seva pestanya «Botiga» o amb
l'ordre `store` del [quadre d'ordres](cuadro-de-comandos.md). Necessita connexió a Internet.

![Panell «Botiga» amb la llista d'extensions i la fitxa d'una d'elles](../images/stereosat-tienda.png)

## La llista i la fitxa

La llista separa «Instal·lades» i «Disponibles». En seleccionar una extensió apareix la seva fitxa, amb les
pestanyes «Detalls», «Instruccions» i «Novetats».

| Control | Acció |
|---|---|
| «Cerca extensions» | Filtra la llista |
| «Cerca amb un codi d'accés» | Mostra una extensió oculta amb el codi de 20 lletres i xifres, o l'enllaç, que t'ha enviat el seu desenvolupador |
| «Actualitza el catàleg» | Torna a baixar la llista |
| «Cancel·la l'operació en curs» | Atura la baixada o la instal·lació |
| «Tanca la fitxa» | Torna a la llista |
| «Mostra la fitxa a stereosat.xyz» | Obre la fitxa al navegador |

## Instal·lar una extensió

1. Selecciona l'extensió.
2. Prem «Instal·la».
3. Confirma al quadre «Instal·la …». L'extensió executa codi al teu equip amb els mateixos permisos que
   StereoSat; Digi21 revisa cada versió abans de publicar-la.
4. Tanca StereoSat i torna'l a obrir. Les extensions es carreguen en iniciar-se.

Les extensions s'instal·len a `%LOCALAPPDATA%\StereoSat\extensions`.

## Llicència i demostració

Una extensió de pagament necessita que aquest equip tingui activada una llicència del mòdul de l'extensió
(vegeu [«Llicències»](configuracion/licencias.md)). Algunes ofereixen una demostració gratuïta durant un nombre
de dies.

1. Selecciona l'extensió.
2. Prem «Demana una demostració».
3. Si apareix el quadre «Aquest equip no està activat», continua: StereoSat obre la pàgina de registre al
   navegador i mostra el codi a la secció «Llicències». Aprova el registre. StereoSat torna a demanar la
   demostració.
4. Si l'extensió no està instal·lada, instal·la-la. Reinicia StereoSat.

Cada compte i cada equip poden tenir una sola demostració per mòdul.

Si executes una ordre d'una extensió de pagament sense una llicència per a aquesta extensió, StereoSat mostra «Llicència necessària» amb el botó «Obre la
Botiga».

## Actualitzar i desinstal·lar

StereoSat comprova si hi ha versions noves i mostra un avís sobre la imatge amb el botó «Obre la Botiga».
Per actualitzar, prem «Instal·la la versió …» i reinicia StereoSat. Per treure una extensió, prem
«Desinstal·la».

Les versions beta (de prova) s'instal·len amb «Instal·la la versió beta …». Prem «Torna a la versió estable …»
per substituir la versió beta instal·lada de l'extensió per la seva versió estable.

## Missatges freqüents

| Missatge | Què cal fer |
|---|---|
| «No s'ha pogut baixar el catàleg o la llista de versions retirades de stereosat.xyz.» | Comprova la connexió i prem «Actualitza el catàleg» |
| «Requereix StereoSat … o posterior» | Prem «Actualitza StereoSat a la Microsoft Store» |
| «El paquet baixat no coincideix amb el manifest signat; no s'ha instal·lat.» | Torna a instal·lar l'extensió |
| «La versió … es va publicar després de la fi del suport de la teva llicència (…)» | Renova el suport o adquireix una llicència nova |
| «Llicència activada. Reinicia StereoSat per carregar l'extensió.» | Reinicia StereoSat |
