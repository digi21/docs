# Extensions
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Una extensió afegeix funcions a StereoSat. Les instal·les des de la [Botiga](../tienda.md). Les tres extensions
de Digi21 són de pagament, necessiten una llicència i tenen una demostració de 7 dies. Cadascuna crea la seva pròpia
pestanya al ribbon (la cinta d'opcions).

| Extensió | Què calcula | Pestanya | Pàgina |
|---|---|---|---|
| MDS i núvol dens | El model digital de superfícies (MDS, una reixa d'alçades) i un núvol de punts del terreny que cobreixen les dues imatges | «MDS» | [MDS i núvol dens](mds-y-nube-densa.md) |
| Ortofoto | Una imatge corregida de la perspectiva i el relleu, que se superposa a un mapa | «Ortofoto» | [Ortofoto](ortofoto.md) |
| Ajust en bloc d'RPC | Correccions dels coeficients polinòmics racionals (RPC) de les dues imatges a partir de punts mesurats | «Ajust» | [Ajust en bloc d'RPC](ajuste-en-bloque-de-rpc.md) |

Totes tres necessiten un parell obert amb RPC.

## Instal·lar una extensió

1. Obre la [Botiga](../tienda.md).
2. Selecciona l'extensió i prem «Instal·la».
3. Prem «Demana una demostració», o activa la llicència que hagis comprat (vegeu
   [«Llicències»](../configuracion/licencias.md)).
4. Tanca StereoSat i torna'l a obrir.

La pestanya de l'extensió apareix al ribbon. Si executes la seva ordre sense llicència, StereoSat mostra
«Llicència necessària».

## Triar l'extensió

- Per calcular un MDS o un núvol de punts a partir del parell, fes servir MDS i núvol dens.
- Per obtenir una imatge que se superposi a un mapa, fes servir Ortofoto. L'extensió Ortofoto pot fer servir l'MDS que calcula MDS i núvol dens.
- Per corregir la posició de les imatges amb punts de suport, fes servir Ajust en bloc d'RPC abans de
  calcular l'MDS o l'ortofoto.

Les extensions calculen amb les correccions que l'ajust desa als fitxers `.digi3d_rpcba`.
