# Digitaaliset pintamallit
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Digitaalinen pintamalli (DSM, englanniksi digital surface model) on hila, johon on tallennettu maaston ja
sen päällä olevien kohteiden (rakennusten, puiden) korkeudet. StereoSat käyttää ladattuja DSM:iä kohdistimen sijoittamiseen
oikealle korkeudelle, ja laajennukset käyttävät niitä ortokuvien laskentaan. StereoSat ei piirrä DSM:iä.

## Tiedoston vaatimukset

- Paikallinen TIFF-tiedosto, jossa on yksi 32-bittinen liukulukukanava.
- GeoTIFF-georeferointi (hilan sijainti maastossa), jossa pohjoinen on ylhäällä eikä hilaa ole kierretty.
- Tasokoordinaattijärjestelmä, jolla on EPSG-koodi (kansainvälisen öljyn- ja kaasuntuottajien
  järjestön IOGP:n koordinaattijärjestelmärekisteri).
- Ellipsoidiset korkeudet (mitattu ellipsoidista, kuten rationaalisten polynomien kertoimien eli
  RPC-kertoimien korkeudet) tai EGM2008-korkeudet (vuoden 2008 Maan painovoimamallin geoidiin perustuvat korkeudet,
  koodi EPSG 3855).

## DSM:n lataaminen

1. Paina [paneelissa ”Tasot”](panel-capas.md) painiketta ”Lisää kuvia…”.
2. Valitse DSM-tiedosto. Voit valita samalla kertaa sekä kuvia että DSM:iä.

DSM näkyy kuvien alapuolella. Poista se painamalla sen rivin painiketta ”×”.

## DSM:n käyttäminen toiminnolla ”Projisoi Z”

1. Avaa kuvapari.
2. Paina [”Projisoi Z”](pestana-inicio/raton.md).

Kohdistin saa korkeutensa luettelon ensimmäisestä DSM:stä, jossa on korkeustieto kohdistimen sijainnissa. Korkeus interpoloidaan
4 viereisestä hilasolusta. Jos yhdessäkään DSM:ssä ei ole korkeustietoa, StereoSat laskee korkeuden kahden kuvan
kuvasovituksella. StereoSat lisää kuvan päällä näkyvän korkeuden perään tekstin ”(DSM)” tai ”(kuvasovitus)”.

## EGM2008-korkeuksia sisältävät DSM:t

EGM2008-korkeuksien käyttöön tarvitaan geoidihila (933 MB), joka sisältää ellipsoidisten korkeuksien ja
EGM2008-korkeuksien erotuksen. Jos lataat EGM2008-korkeuksia sisältävän DSM:n ilman geoidihilaa, StereoSat näyttää valintaikkunan
”EGM2008-geoidihilaa ei ole ladattu”:

1. Paina ”Kyllä”, jos haluat ladata hilan taustalla, tai ”Ei”, jos haluat ladata sen myöhemmin asetusten osiosta
   [”Geoidi”](configuracion/geoide.md).

Ilman hilaa DSM:n rivin lopussa näkyy ”· EGM2008 (hilaa ei ole ladattu)”, eikä ”Projisoi Z” käytä kyseistä DSM:ää.

## Latausvirheet

Valintaikkuna ”DSM:n lataaminen epäonnistui” kertoo syyn:

| Ilmoituksessa mainittu syy | Aiheuttaja |
|---|---|
| ”ei voi avata TIFF-muodossa” | Tiedostoa ei voi lukea |
| ”ei ole tuettu DSM” | Tiedostossa ei ole yhtä 32-bittistä liukulukukanavaa |
| ”ei ole GeoTIFF-georeferointia” | Tiedosto ei kerro hilan sijaintia |
| ”hilan pohjoisen on oltava ylhäällä, eikä hilaa saa olla kierretty” | Hilaa on kierretty |
| ”on oltava tasokoordinaattijärjestelmä” tai ”ei ole EPSG-koodia” | Koordinaattijärjestelmää ei tueta |
| ”on korkeuskoordinaattijärjestelmä” | Korkeusjärjestelmä ei ole EGM2008 |
| ”koordinaattijärjestelmää EPSG ei voi luoda” | StereoSat ei tunne kyseistä koodia |

## DSM:n luominen

Laajennus [DSM ja tiheä pistepilvi](extensiones/mds-y-nube-densa.md) laskee DSM:n kuvaparista. Jos
vaihtoehto ”Lataa DSM laskennan valmistuttua” on valittuna, StereoSat lataa sen paneeliin ”Tasot”.
