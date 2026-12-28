# Taustatehtävät
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Kuvan alapuolella oleva ”Taustatehtävät”-paneeli näyttää pitkäkestoiset työt, joita StereoSat suorittaa
samalla, kun ohjelman käyttöä jatketaan:

- JPEG 2000 -kuvien ja DIMAP-tuotteiden (satelliittikuvien toimitusmuoto) muuntaminen COG-muotoon
  (Cloud Optimized GeoTIFF);
- EGM2008-geoidihilan lataaminen (ellipsoidisten korkeuksien ja geoidista mitattujen korkeuksien erotus);
- laajennusten laskennat: DSM (digitaalinen pintamalli), pistepilvi ja ortokuva.

![Paneeli ”Taustatehtävät”, jossa on yksi valmistunut, yksi epäonnistunut ja yksi käynnissä oleva tehtävä](../images/stereosat-tareas.png)

Kun tehtäviä ei ole, paneelissa näkyy ”Ei taustatehtäviä”. Paneeli kiinnittää huomion tehtävän alkaessa.

## Rivin osat

Jokaisella tehtävällä on nimi, tila, edistymispalkki ja painike.

| Tila | Merkitys |
|---|---|
| Käynnissä olevan vaiheen teksti, esimerkiksi ”Kirjoitetaan COG-tiedostoa” | Tehtävä on yhä käynnissä |
| ”Peruutetaan…” | Peruutuspainiketta on painettu |
| ”Tehtävä valmistui” | Tehtävä on valmistunut virheittä |
| ”Peruutettu” | Tehtävä on peruutettu |
| ”Epäonnistui: …” | Tehtävä on epäonnistunut; teksti kertoo syyn |

## Tehtävän peruuttaminen tai poistaminen

1. Pysäytä käynnissä oleva tehtävä painamalla sen ”Peruuta”-painiketta. StereoSat poistaa väliaikaiset
   tiedostot.
2. Poista päättyneen tehtävän rivi painamalla sen ”Poista”-painiketta.
3. Poista kaikki rivit, joiden tehtävä ei ole käynnissä, painamalla ”Poista valmistuneet tehtävät”.

StereoSat ei poista rivejä automaattisesti. Jos peruutuspyyntö saapuu tehtävän kirjoittaessa
kohdetiedostoja, se ei välttämättä keskeytä kirjoittamista. Tällöin tehtävä valmistuu ja kirjoittaa
kohdetiedostot.

## StereoSatin sulkeminen tehtävien ollessa käynnissä

StereoSat näyttää ”Suljetaanko StereoSat?” -valintaikkunan, jossa näkyy käynnissä olevien tehtävien määrä.

1. Jatka työskentelyä painamalla ”Pidä StereoSat avoinna”. Se on oletusvaihtoehto.
2. Pysäytä tehtävät painamalla ”Peruuta tehtävät ja sulje”. StereoSat odottaa niiden päättymistä enintään
   30 sekuntia ja näyttää ”Peruutetaan taustatehtäviä ennen StereoSatin sulkemista…”.
