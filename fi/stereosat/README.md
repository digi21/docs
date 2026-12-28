# StereoSat
<!-- id: stereosat -->
<!-- origen: 4ab35cd6ef81a965011817356cf86e282bf250a7 -->

StereoSat on ilmainen Windows-ohjelma satelliittikuvien stereokuvaparien katseluun. Stereokuvapari
koostuu kahdesta samasta maastoalueesta eri paikoista otetusta kuvasta. StereoSat lukee kummankin kuvan
rationaalisten polynomien kertoimet (RPC, matemaattinen malli, joka yhdistää kuvan jokaisen pikselin
maaston pisteeseen), laskee parin geometrian ja näyttää kummallekin silmälle oman kuvan.

![StereoSatin ikkuna, jossa stereokuvapari on avoinna anaglyfinä, paneeli ”Tasot” on vasemmalla ja koordinaatit näkyvät kuvan päällä](../images/stereosat-ventana.jpg)

## Vaatimukset

- 64-bittinen Windows 10, versio 2004 (koontiversio 19041) tai uudempi.
- Direct3D 11 -yhteensopiva näytönohjain.
- Internet-yhteys kuvien avaamiseen verkko-osoitteesta, geoidihilan lataamiseen, karttojen avaamiseen,
  laajennusten asentamiseen ja lisenssien aktivointiin.

Käyttöliittymän kielet ovat saksa, katalaani, espanja, baski, ranska, galego, englanti, italia, portugali, suomi ja ruotsi.
StereoSat käyttää Windowsin kieltä. Jos Windowsin kieli ei ole jokin näistä yhdestätoista kielestä, StereoSat käyttää englantia.

## Ikkunan osat

| Osa | Sisältö | Sivu |
|---|---|---|
| Valintanauha | Välilehti ”Aloitus” ja asennettujen laajennusten välilehdet | [Välilehti ”Aloitus”](pestana-inicio/README.md) |
| Otsikkorivi | Painike ”Luo tukipyyntö”, kysymysmerkillä merkitty painike ”Näytä opastus” ja hammasrattaalla merkitty painike ”Asetukset” | [Asetukset](configuracion/README.md) |
| Paneeli ”Tasot” | Ladatut kuvat ja digitaaliset pintamallit | [Paneeli ”Tasot”](panel-capas.md) |
| Kuva-alue keskellä | Kuva tai kuvapari ja kohdistimen koordinaatit | [Aloittaminen](primeros-pasos.md) |
| Paneeli ”Taustatehtävät” | Muunnosten, latausten ja laskentojen edistyminen | [Taustatehtävät](tareas-en-segundo-plano.md) |
| Paneeli ”Kauppa” | Laajennusten asentaminen | [Kauppa](tienda.md) |

StereoSat tallentaa paneelien sijainnit, kun ikkuna suljetaan, ja palauttaa ne käynnistyessään.

## Ohje F1-näppäimellä

F1-näppäin suorittaa komennon `help`, joka avaa oletusselaimessa käyttöliittymän aktiivisen
osan ohjesivun käyttöliittymän kielellä. Esimerkiksi:

- Kun paneeli ”Tasot” on aktiivinen, F1 avaa sen ohjesivun.
- Kun asetusikkuna on aktiivinen, F1 avaa valitun osion ohjesivun.
- Kun jonkin komennon valintaikkuna tai paneeli on avoinna, F1 avaa kyseisen komennon ohjesivun.
- Kun välilehti ”Aloitus” on valittuna eikä mikään muu osa ole aktiivinen, F1 avaa välilehden ”Aloitus” ohjesivun.

Jos käyttöliittymän aktiiviselle osalle ei ole ohjesivua, F1 avaa tämän etusivun. Jos haluat käyttää toista näppäintä, vaihda
komennon `help` pikanäppäin kohdassa [Pikanäppäimet](configuracion/atajos.md).

## Tekninen tuki

Voit kysyä Digi21:ltä neuvoa tai ilmoittaa ongelmasta painamalla otsikkorivin painiketta ”Luo tukipyyntö”,
joka on kysymysmerkin vasemmalla puolella. Ohjeet ovat kohdassa
[Ongelmasta ilmoittaminen](configuracion/acerca-de.md#ongelmasta-ilmoittaminen).

## Sisällys

- [Aloittaminen](primeros-pasos.md)
- [Kuvien avaaminen](abrir-imagenes.md)
- [Paneeli ”Tasot”](panel-capas.md)
- [Digitaaliset pintamallit](modelos-digitales-de-superficies.md)
- [Välilehti ”Aloitus”](pestana-inicio/README.md)
- [Komentoruutu](cuadro-de-comandos.md)
- [Taustatehtävät](tareas-en-segundo-plano.md)
- [Kauppa](tienda.md)
- [Asetukset](configuracion/README.md)
- [Laajennukset](extensiones/README.md)

## StereoSatin tiedostot

| Tiedosto tai kansio | Sisältö |
|---|---|
| `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json` | Asetukset |
| `%APPDATA%\StereoSat\StereoSat.WinUI.layout.xml` | Paneelien sijainnit |
| `%LOCALAPPDATA%\StereoSat\` | Geoidihila, asennetut laajennukset ja niiden tiedot sekä käyttövaltuutus |
| `%TEMP%\StereoSat.WinUI.log` | Virheloki; lähetä se ongelmailmoituksen mukana |

Microsoft Storesta asennetussa versiossa Windows saattaa ohjata sijainnit `%APPDATA%` ja `%LOCALAPPDATA%`
sovelluksen tietokansioon.
