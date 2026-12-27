# Aloittaminen
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Tällä sivulla käydään läpi perusasiat: esimerkkimallin avaaminen, katselu stereona, mallissa liikkuminen ja
maaston korkeuden lukeminen. Stereokuvapari eli malli koostuu kahdesta samasta
maastoalueesta eri paikoista otetusta kuvasta.

## Esimerkkimallin avaaminen

Esimerkkimalli on verkossa, joten sen avaamiseen tarvitaan Internet-yhteys.

1. Käynnistä StereoSat.
2. Paina paneelin ”Tasot” pilvikuvakkeella merkittyä painiketta ”Lisää URL-osoitteesta…”. Jos paneeli on
   piilossa vasemmassa reunassa, paina ensin sen välilehteä ”Tasot”.
3. Tarkista, että valintaikkunassa ”Avaa URL-osoitteesta” on esimerkin linkki ja että luetteloissa
   ”Vasen kuva” ja ”Oikea kuva” näkyvät kuvat. Jos yhtään kuvaa ei vielä näy, StereoSat valitsee
   vasemmalle kuvan `WV3_2015-12-18_A.tif` ja oikealle kuvan `WV3_2015-12-18_B.tif`.
4. Paina ”Avaa”.

Malli esittää San Fernandoa (Argentiina) WorldView-3-kuvilla, jotka DigitalGlobe on antanut käyttöön
IARPA MVS3DM -aineistosta. Kummassakin kuvassa on 8 kanavaa, joista kaksi on lähi-infrapunakanavia. StereoSat
lataa kuvista vain näytettävät osat.

![Valintaikkuna ”Avaa URL-osoitteesta”, jossa on esimerkkimallin linkki ja kaksi valittua kuvaa](../images/stereosat-primeros-pasos-url.png)

Omien kuvien avaamisesta kerrotaan sivulla [Kuvien avaaminen](abrir-imagenes.md).

## Stereoskooppisen asettelun valitseminen

Asennuksen jälkeen StereoSatin asettelu on ”Monoskooppinen”, joka näyttää vain yhden kuvan.

1. Paina painiketta ”Asetukset” (otsikkorivin hammasratas).
2. Valitse osio [”Stereoskopia”](configuracion/estereoscopia.md).
3. Valitse kohdasta ”Asettelu” laitteistollesi sopiva vaihtoehto. Jos käytössä on punasyaaniset anaglyfilasit,
   valitse ”Anaglyfi”. Jos käytössä on Windowsin 3D-näyttötilaa tukeva 3D-näyttö, valitse
   [”Quad-buffer”](configuracion/estereoscopia.md#quad-buffer).

StereoSat ottaa muutoksen heti käyttöön. Anaglyfi yhdistää molemmat näkymät samaan kuvaan eri väreillä,
ja lasit välittävät kummallekin silmälle sen oman näkymän.

## Kuvan siirtäminen hiirellä

1. Paina välilyöntinäppäintä tai ryhmän ”Hiiri” painiketta ”Siirrä kuvaa hiirellä”.
2. Liikuta hiirtä. Keskellä oleva merkki liikkuu kuvan päällä hiiren liikkeen suuntaan.
3. Muuta zoomausta pyörittämällä hiiren rullaa. Kun kuvapari on avoinna, nosta tai laske
   kohdistimen korkeutta pitämällä vaihtonäppäintä painettuna ja pyörittämällä rullaa. Jos haluat muuttaa korkeutta pelkällä rullalla, valitse ”XYZ-hiiri” asetusten osiosta
   [”Hiiret”](configuracion/ratones.md).
4. Poista hiiren kaappaus käytöstä painamalla välilyöntinäppäintä tai Esc-näppäintä.

Hiiri on tilapäisesti vapaa niin kauan kuin Ctrl-näppäintä pidetään painettuna.

Voit myös siirtää kuvaa vetämällä hiiren vasemmalla tai keskipainikkeella, muuttaa zoomausta rullalla
ja sovittaa kuvan ikkunaan kaksoisnapsauttamalla ilman hiiren kaappausta.

## Projisoi Z

Kun kuvapari on avoinna, kohdistin on maaston piste: sillä on vaakasijainti ja korkeus. Korkeus on
oikea, kun merkki näyttää olevan kolmiulotteisen maaston pinnalla.

1. Paina ryhmän ”Hiiri” painiketta ”Projisoi Z”.
2. Siirrä kuvaa. StereoSat sijoittaa kohdistimen automaattisesti maaston pinnalle digitaalisen
   pintamallin (DSM, korkeushila) korkeuden perusteella. Jos mikään ladattu DSM ei anna korkeutta kyseisessä pisteessä,
   StereoSat laskee korkeuden kahden kuvan kuvasovituksella eli etsimällä molemmista samoja yksityiskohtia.
3. Lue korkeus kuva-alueen vasemman alakulman tekstistä.

## Zoomauksen muuttaminen

Käytä ryhmän ”Zoomaus” painikkeita ”Lähennä”, ”Loitonna”, ”Näytä koko kuva” ja ”Zoomaus 1x1”. Ne on kuvattu sivulla
[Ryhmä ”Zoomaus”](pestana-inicio/zoom.md).

## Opastuksen näyttäminen uudelleen

StereoSat näyttää opastuksen ensimmäisellä käynnistyskerralla. Jokaisessa vaiheessa pyydetään tekemään jokin toiminto, esimerkiksi painamaan painiketta,
ja opastus etenee, kun toiminto on tehty. ”Ohita tämä vaihe” siirtyy seuraavaan vaiheeseen ja ”Lopeta opastus” sulkee opastuksen. Kun opastus on käyty loppuun
tai suljettu, StereoSat ei näytä sitä enää automaattisesti. Avaa se uudelleen painamalla otsikkorivin kysymysmerkillä merkittyä painiketta ”Näytä opastus”.
Voit myös suorittaa komennon ”Näytä opastus” [komentoruudusta](cuadro-de-comandos.md).
