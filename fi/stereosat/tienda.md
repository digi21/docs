# Kauppa
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

”Kauppa”-paneelista asennetaan stereosat.xyz-sivuston [laajennuksia](extensiones/README.md), jotka lisäävät
StereoSatiin toimintoja. Oletusarvoisesti paneeli on piilotettu ikkunan oikeaan reunaan. Avaa se
”Kauppa”-välilehdestä tai [komentoruudun](cuadro-de-comandos.md) komennolla `store`. Toiminto edellyttää
Internet-yhteyttä.

![Paneeli ”Kauppa”, jossa on laajennusten luettelo ja yhden laajennuksen tuotesivu](../images/stereosat-tienda.png)

## Luettelo ja tuotesivu

Luettelossa ovat erikseen ”Asennetut” ja ”Saatavilla”. Laajennuksen valitseminen avaa sen tuotesivun, jossa
ovat välilehdet ”Tiedot”, ”Ohjeet” ja ”Uutta”.

| Toiminto | Vaikutus |
|---|---|
| ”Hae laajennuksia” | Suodattaa luetteloa |
| ”Hae pääsykoodilla” | Näyttää piilotetun laajennuksen kehittäjän lähettämällä 20 kirjaimen ja numeron koodilla tai linkillä |
| ”Päivitä luettelo” | Lataa luettelon uudelleen |
| ”Peruuta käynnissä oleva toiminto” | Pysäyttää lataamisen tai asentamisen |
| ”Sulje tiedot” | Palaa luetteloon |
| ”Näytä tuotesivu stereosat.xyz-sivustolla” | Avaa tuotesivun selaimessa |

## Laajennuksen asentaminen

1. Valitse laajennus.
2. Paina ”Asenna”.
3. Vahvista ”Asenna …” -valintaikkunassa. Laajennus suorittaa tietokoneessa koodia samoilla oikeuksilla kuin
   StereoSat; Digi21 tarkistaa jokaisen version ennen julkaisua.
4. Sulje StereoSat ja avaa se uudelleen. Laajennukset ladataan käynnistettäessä.

Laajennukset asennetaan kansioon `%LOCALAPPDATA%\StereoSat\extensions`.

## Lisenssi ja kokeilu

Maksullinen laajennus edellyttää, että sen moduulin lisenssi on aktivoitu tälle tietokoneelle
(katso [”Lisenssit”](configuracion/licencias.md)). Joihinkin laajennuksiin on saatavilla maksuton kokeilu
määrätyksi määräksi päiviä.

1. Valitse laajennus.
2. Paina ”Pyydä kokeilua”.
3. Jos ”Tätä tietokonetta ei ole aktivoitu” -valintaikkuna tulee näkyviin, jatka: StereoSat avaa
   rekisteröintisivun selaimessa ja näyttää koodin ”Lisenssit”-osiossa. Hyväksy rekisteröinti. StereoSat
   pyytää kokeilua uudelleen.
4. Jos laajennusta ei ole asennettu, asenna se. Käynnistä StereoSat uudelleen.

Kullakin tilillä ja tietokoneella voi olla vain yksi kokeilu moduulia kohden.

Jos maksullisen laajennuksen komento suoritetaan ilman kyseisen laajennuksen lisenssiä, StereoSat näyttää
”Lisenssi vaaditaan” ja painikkeen ”Avaa kauppa”.

## Päivittäminen ja asennuksen poistaminen

StereoSat tarkistaa uusien versioiden saatavuuden ja näyttää kuvan päällä ilmoituksen, jossa on painike
”Avaa kauppa”. Päivitä painamalla ”Asenna versio …” ja käynnistä StereoSat uudelleen. Poista laajennuksen
asennus painamalla ”Poista asennus”.

Beetaversiot (testiversiot) asennetaan painamalla ”Asenna beetaversio …”. Korvaa laajennuksen asennettu
beetaversio vakaalla versiolla painamalla ”Palaa vakaaseen versioon …”.

## Yleiset viestit

| Viesti | Toimenpide |
|---|---|
| ”Kaupan luettelon tai jakelusta poistettujen versioiden luettelon lataaminen stereosat.xyz-sivustolta epäonnistui.” | Tarkista yhteys ja paina ”Päivitä luettelo” |
| ”Vaatii StereoSat-version … tai uudemman” | Paina ”Päivitä StereoSat Microsoft Storessa” |
| ”Ladattu paketti ei vastaa allekirjoitettua luettelotiedostoa; sitä ei ole asennettu.” | Asenna laajennus uudelleen |
| ”Versio … julkaistiin lisenssisi tuen päättymisen (…) jälkeen” | Uusi tuki tai hanki uusi lisenssi |
| ”Lisenssi on aktivoitu. Käynnistä StereoSat uudelleen, jotta laajennus ladataan.” | Käynnistä StereoSat uudelleen |
