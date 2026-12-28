# Luzapenak
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Luzapen batek funtzioak gehitzen dizkio StereoSat-i. [Dendatik](../tienda.md) instalatzen dituzu.
Digi21-en hiru luzapenak ordainpekoak dira, lizentzia bat behar dute eta 7 eguneko erakustaldia dute.
Bakoitzak bere fitxa sortzen du ribbon-ean (aukeren zintan).

| Luzapena | Zer kalkulatzen duen | Fitxa | Orria |
|---|---|---|---|
| GED eta hodei trinkoa | Gainazalen eredu digitala (GED, altuera-sareta bat) eta bi irudiek hartzen duten lurzoruaren puntu-hodei bat | «GED» | [GED eta hodei trinkoa](mds-y-nube-densa.md) |
| Ortoargazkia | Perspektibaren eta erliebearen eragina zuzenduta duen irudi bat, mapa baten gainean jartzeko | «Ortoargazkia» | [Ortoargazkia](ortofoto.md) |
| RPC bloke-doikuntza | Bi irudien koefiziente polinomiko arrazionalen (RPC) zuzenketak, neurtutako puntuetatik abiatuta | «Doikuntza» | [RPC bloke-doikuntza](ajuste-en-bloque-de-rpc.md) |

Hirurek RPCak dituen bikote bat irekita egotea behar dute.

## Luzapen bat instalatu

1. Ireki [Denda](../tienda.md).
2. Hautatu luzapena eta sakatu «Instalatu».
3. Sakatu «Eskatu erakustaldi bat», edo aktibatu erositako lizentzia (ikusi
   [«Lizentziak»](../configuracion/licencias.md)).
4. Itxi StereoSat eta ireki berriro.

Luzapenaren fitxa ribbon-ean agertzen da. Haren komandoa lizentziarik gabe exekutatzen baduzu, StereoSat-ek
«Lizentzia behar da» erakusten du.

## Luzapena aukeratu

- Bikotetik abiatuta GED bat edo puntu-hodei bat kalkulatzeko, erabili GED eta hodei trinkoa.
- Mapa baten gainean jar daitekeen irudi bat lortzeko, erabili Ortoargazkia. Ortoargazkia luzapenak GED eta hodei trinkoak kalkulatutako GEDa erabil dezake.
- Irudien kokapena kontrol-puntuekin zuzentzeko, erabili RPC bloke-doikuntza GEDa edo ortoargazkia kalkulatu
  aurretik.

Luzapenek doikuntzak `.digi3d_rpcba` fitxategietan gordetzen dituen zuzenketekin kalkulatzen dute.
