# Stereoskopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

”Stereoskopia”-osiossa valitaan, miten pääikkuna näyttää stereokuvaparin kaksi kuvaa (stereokuvapari
koostuu kahdesta saman maaston kuvasta, yksi kummallekin silmälle).

## Asettelu

Valitse vaihtoehto kohdasta ”Asettelu”.

| Vaihtoehto | Kuvien esitystapa |
|---|---|
| ”Monoskooppinen” (oletus) | Yksi kuva koko kuva-alueella |
| ”Vaakajako” | Vasemman silmän kuva vasemmalla puoliskolla ja oikean silmän kuva oikealla puoliskolla, vaakasuunnassa puoleen puristettuina |
| ”Stereoskooppi” | Vasemman silmän kuva vasemmalla puoliskolla ja oikean silmän kuva oikealla puoliskolla ilman puristusta |
| ”Pystyjako” | Vasemman silmän kuva alakaistaleessa ja oikean silmän kuva yläkaistaleessa |
| ”Anaglyfi” | Molemmat kuvat koko kuva-alueella, kumpikin omissa värikanavissaan; katseluun tarvitaan punasyaaniset anaglyfilasit |
| ”Quad-buffer” | Molemmat kuvat koko kuva-alueella kaikissa väreissään; näytönohjain välittää kummankin kuvan omalle silmälleen 3D-näytöllä |

Asettelu tulee voimaan heti, ja StereoSat käyttää sitä myös käynnistyessään. Kun
[”SBS-stereo”](../pestana-inicio/vision-estereoscopica.md)-ikkuna (lasit rinnakkaiskuville) on avoinna,
pääikkunassa näkyy vain yksi kuva.

## Quad-buffer

”Quad-buffer”-asettelussa näytönohjain lähettää 3D-näytölle kuvan kummallekin silmälle puristamatta
kuvia tai muuttamatta niiden värejä. Tarvitset Windowsin 3D-näyttötilaa tukevan näytönohjaimen,
ajurin ja näytön sekä näytön lasit.

1. Avaa Windowsin Asetukset ja siirry kohtaan ”Järjestelmä” > ”Näyttö”.
2. Ota 3D-näyttötila (3D display mode) käyttöön. Jos vaihtoehtoa ei näy, näytönohjain, ajuri tai näyttö ei tue
   Windowsin 3D-näyttötilaa.
3. Valitse StereoSatissa ”Quad-buffer” kohdasta ”Asettelu”.

Jos 3D-näyttötila poistetaan käytöstä, StereoSat näyttää vain yhden kuvan ja ”Stereoskopia”-osio
kertoo syyn. Kun tila otetaan uudelleen käyttöön, StereoSat palaa stereonäkymään ilman uudelleenkäynnistystä.

## Pohjoinen yläpuoliskossa

Muodostaessaan stereokuvaparin StereoSat kiertää kuvia niin, että saman pisteen kahden näkymän välinen,
syvyysvaikutelman tuottava siirtymä on näytöllä vaakasuuntainen. Kierto voi jättää maaston pohjoissuunnan
alapuoliskoon.

Jos ”Pohjoinen yläpuoliskossa” otetaan käyttöön ja pohjoinen on alhaalla, StereoSat kiertää molempia kuvia
180° ja vaihtaa silmien näkemät kuvat keskenään, jolloin syvyysvaikutelma säilyy oikeana. Asetus on
oletusarvoisesti pois käytöstä. Komento ”Pohjoinen yläpuoliskossa” (`north_in_upper_half`) ottaa sen
käyttöön tai poistaa sen käytöstä [komentoruudusta](../cuadro-de-comandos.md).
