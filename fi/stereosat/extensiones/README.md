# Laajennukset
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Laajennus lisää toimintoja StereoSatiin. Asenna laajennukset [Kaupasta](../tienda.md). Digi21:n kolme
laajennusta ovat maksullisia, tarvitsevat lisenssin ja tarjoavat 7 päivän kokeilun. Kukin luo oman
välilehtensä valintanauhaan.

| Laajennus | Mitä se laskee | Välilehti | Sivu |
|---|---|---|---|
| DSM ja tiheä pistepilvi | Digitaalisen pintamallin (DSM, korkeushilan) ja pistepilven molempien kuvien kattamasta maastosta | ”DSM” | [DSM ja tiheä pistepilvi](mds-y-nube-densa.md) |
| Ortokuva | Perspektiivin ja maastonmuotojen vaikutuksista korjatun kuvan, joka sopii kartan päälle | ”Ortokuva” | [Ortokuva](ortofoto.md) |
| RPC-blokkitasoitus | Kuvien rationaalisten polynomien kertoimien (RPC) korjaukset mitattujen pisteiden perusteella | ”Tasoitus” | [RPC-blokkitasoitus](ajuste-en-bloque-de-rpc.md) |

Kaikki kolme tarvitsevat avoimen stereokuvaparin, jossa on RPC-tiedot.

## Laajennuksen asentaminen

1. Avaa [Kauppa](../tienda.md).
2. Valitse laajennus ja napsauta ”Asenna”.
3. Napsauta ”Pyydä kokeilua” tai aktivoi ostettu lisenssi (katso
   [”Lisenssit”](../configuracion/licencias.md)).
4. Sulje StereoSat ja avaa se uudelleen.

Laajennuksen välilehti ilmestyy valintanauhaan. Jos sen komento suoritetaan ilman lisenssiä, StereoSat näyttää
ilmoituksen ”Lisenssi vaaditaan”.

## Laajennuksen valitseminen

- Laske stereokuvaparista DSM tai pistepilvi laajennuksella DSM ja tiheä pistepilvi.
- Luo kartan päälle sopiva kuva Ortokuva-laajennuksella. Ortokuva-laajennus voi käyttää DSM ja tiheä pistepilvi -laajennuksen laskemaa DSM:ää.
- Korjaa kuvien sijainti tukipisteiden avulla RPC-blokkitasoituksella ennen
  DSM:n tai ortokuvan laskemista.

Laajennukset käyttävät laskennassa korjauksia, jotka tasoitus tallentaa `.digi3d_rpcba`-tiedostoihin.
