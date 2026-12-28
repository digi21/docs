# Lisenssit
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

”Lisenssit”-osiossa rekisteröidään tämä tietokone stereosat.xyz-tilille ja näytetään tietokoneen lisensoidut
moduulit. Maksulliset [laajennukset](../extensiones/README.md) tarvitsevat lisenssin tietokoneessa.
Ilman maksullisia laajennuksia StereoSat ei tarvitse lisenssiä.

## Tietokoneen rekisteröiminen

1. Napsauta ”Aktivoi tämä tietokone” (tai ”Aktivoi lisenssit tässä tietokoneessa”, jos käyttöoikeus on jo tallennettu).
2. Kirjoita osiossa näkyvä koodi selaimen sivulle ja hyväksy rekisteröinti. Jos sivu ei
   avaudu, napsauta ”Avaa rekisteröintisivu”.

”Peruuta rekisteröinti”-painike peruuttaa stereosat.xyz-sivustolla tehtävän rekisteröinnin hyväksynnän odottamisen.
Käyttöoikeus sidotaan tämän tietokoneen avaimeen, jota suojaa Trusted Platform Module
(TPM, suojauspiiri) tai sen puuttuessa Windows.

## Lisenssien käyttäminen

StereoSat uusii käyttöoikeuden automaattisesti, kun sen voimassaoloajasta on jäljellä alle kolmannes.
Tietokoneen on muodostettava yhteys stereosat.xyz-sivustoon ennen osiossa näkyvää päivämäärää.

| Painike | Toiminta |
|---|---|
| ”Uudista ohjelmiston käyttövaltuutus” | Uusii käyttöoikeuden heti, esimerkiksi lisenssin ostamisen jälkeen |
| ”Omat lisenssit stereosat.xyz-sivustolla” | Avaa omat lisenssit selaimessa |

”Tämän tietokoneen lisensoidut moduulit”-luettelossa näkyvät kunkin moduulin lisenssityyppi (osto, vuokraus tai
kokeilu), käytön päättymisaika (”käyttö sallittu ennen …”) sekä päivämäärä, johon mennessä julkaistut
uudet versiot lisenssi kattaa (”viimeistään … julkaistut versiot”). Aktivoinnin jälkeen
käynnistä StereoSat uudelleen, jotta laajennus latautuu.

## Ilmoitukset

| Ilmoitus | Toimintaohje |
|---|---|
| ”Tähän tietokoneeseen ei ole tallennettu ohjelmiston käyttöoikeutta; rekisteröi tietokone stereosat.xyz-sivustolla.” | Rekisteröi tietokone |
| ”Tietokoneen on muodostettava yhteys stereosat.xyz-sivustoon ohjelmiston käyttöoikeuden uusimiseksi.” | Yhdistä tietokone Internetiin ja napsauta ”Uudista ohjelmiston käyttövaltuutus” |
| ”Rekisteröinti hylättiin stereosat.xyz-sivustolla.” tai ”Koodi vanheni ennen rekisteröinnin hyväksymistä.” | Rekisteröi tietokone uudelleen |
| ”Ohjelmiston käyttöoikeuden uusiminen stereosat.xyz-sivuston kautta epäonnistui. …” | StereoSat yrittää käyttöoikeuden uusimista automaattisesti uudelleen; yritä heti uudelleen napsauttamalla ”Uudista ohjelmiston käyttövaltuutus” |
| ”Windows ei voinut luoda tai avata tämän tietokoneen avainta, joten tietokone ei voi käyttää lisenssejä.” | Lähetä sähköpostia osoitteeseen soporte@digi21.net |

Käyttöoikeus tallennetaan kansioon `%LOCALAPPDATA%\StereoSat\argos`.
