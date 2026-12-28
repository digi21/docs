# Geoidi
<!-- id: stereosat.config.geoide -->
<!-- origen: ebfa9fe30ee4deac9aa8f35966d7bab543707498 -->

”Geoidi”-osiossa ladataan EGM2008-geoidihila. Geoidi on ortometristen korkeuksien eli kartoissa käytettyjen
korkeuksien vertailupinta. EGM2008 on National Geospatial-Intelligence Agencyn (NGA) vuoden 2008
maan painovoimamalli. Hilan tarkkuus on 1 kaariminuutti, ja sen koko on 933 MB (1 MB = 1 000 000
tavua). Hila ei sisälly StereoSatiin.

Hilaa tarvitaan seuraaviin toimintoihin:

- kohdistimen EGM2008-korkeuden näyttämiseen (katso [”Koordinaatit”](coordenadas.md));
- EGM2008-korkeuksia sisältävän [digitaalisen pintamallin](../modelos-digitales-de-superficies.md) (DSM) käyttämiseen;
- EGM2008-korkeuksien syöttämiseen ”Siirry koordinaatteihin”-toiminnossa ja RPC-blokkitasoituksen pistetiedostossa
  (RPC, rationaalisten polynomien kertoimet).

## Lataaminen

1. Napsauta ”Lataa”.
2. Vahvista kohdassa ”Ladataanko EGM2008-hila?”.
3. Seuraa edistymistä tässä osiossa tai kohdassa [Taustatehtävät](../tareas-en-segundo-plano.md). Pysäytä lataaminen
   napsauttamalla ”Peruuta”.

Tila vaihtuu merkinnästä ”Ei ladattu” merkinnäksi ”Ladattu (…)”. Hila tallennetaan kansioon
`%LOCALAPPDATA%\StereoSat\Mallas`.

## Poistaminen

1. Napsauta ”Poista”.
2. Vahvista kohdassa ”Poistetaanko EGM2008-hila?”. StereoSat lopettaa EGM2008-korkeuksien näyttämisen.

## Virheet

| Ilmoitus | Toimintaohje |
|---|---|
| ”Lataaminen epäonnistui: …” | Tarkista yhteys ja vapaa levytila ja lataa uudelleen |
| ”ladatun tiedoston koko ei vastaa odotettua. Lataa se uudelleen.” | Lataa uudelleen |
| ”palvelin ei lähettänyt tietoja 60 sekuntiin. Yritä lataamista uudelleen.” | Yritä myöhemmin uudelleen |
| ”Hilan poistaminen epäonnistui: …” | Korjaa ilmoituksessa mainittu syy, esimerkiksi käytössä oleva tiedosto, ja poista uudelleen |
