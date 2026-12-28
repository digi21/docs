# Ryhmä ”Stereokatselu”
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

”Aloitus”-välilehden oikeassa reunassa oleva ”Stereokatselu”-ryhmä sisältää keskimerkin, stereolasien ja
virtuaalitodellisuusikkunan säätimet. Kuvien asettelu pääikkunassa valitaan kohdassa
[”Stereoskopia”](../configuracion/estereoscopia.md).

## Mittausmerkki

”Mittausmerkki” on kummankin silmän näkymän keskellä oleva merkki, kun stereokuvapari on avoinna. Se osoittaa
kohdistimen sijainnin. Painike avaa paneelin.

1. Valitse kohdasta ”Muoto”: ”Risti” (oletus), ”X”, ”Pieni piste”, ”Keskikokoinen piste” tai ”Suuri piste”
   (ympyröitä, joiden halkaisijat ovat 3, 5 ja 9 pikseliä).
2. Valitse väri kohdasta ”Väri”. Oletusväri on keltainen.
3. Palauta keltainen risti painamalla ”Palauta”.

StereoSat tallentaa muodon ja värin.

## SBS-stereo

SBS (side-by-side, rinnakkain) on lasien ja 3D-näyttöjen käyttämä muoto, jossa ne vastaanottavat kaksi kuvaa
vierekkäin. Windowsin on tunnistettava lasit toiseksi näytöksi.

1. Liitä lasit.
2. Paina ”SBS-stereo”. StereoSat avaa lasien näytölle koko näytön ikkunan, jossa vasen kuva näkyy vasemmalla
   puoliskolla ja oikea kuva oikealla puoliskolla.
3. Sulje ikkuna painamalla ”SBS-stereo” uudelleen.

Hiiri ja näppäimistö ohjaavat pääikkunaa. Painikkeen nuolesta avautuu kaksi vaihtoehtoa:

| Vaihtoehto | Vaikutus |
|---|---|
| ”Full SBS (ei vaakasuuntaista puristusta)” | Kummankin silmän kuva täyttää puolet ikkunan leveydestä ilman vaakasuuntaista puristusta |
| ”Half SBS (vaakaskaalaus 50 %)” | Kumpikin kuva puristetaan puoleen leveydestään, ja lasit palauttavat kuvan leveyden puristusta edeltävään arvoon |

Valitse lasien asetusta vastaava vaihtoehto. Full SBS edellyttää, että näyttö on vähintään kaksi kertaa
niin leveä kuin korkea; muuten StereoSat näyttää varoituksen. Näyttö valitaan kohdassa
[”Lasit rinnakkaiskuville”](../configuracion/gafas-lado-a-lado.md).

| Viesti | Syy |
|---|---|
| ”Windows tunnistaa vain yhden näytön. …” | Laseja ei ole liitetty toiseksi näytöksi |
| ”Lasien näyttö on irrotettu …” | Näyttö on irrotettu tai ikkuna on siirtynyt toiseen näyttöön |

## VR-ikkuna

Kun käytössä on virtuaalilasit ja OpenXR-suoritusympäristö (Khronosin virtuaalitodellisuusstandardi),
”VR-ikkuna” näyttää stereokuvaparin huoneeseen kiinnitetyssä tasomaisessa ikkunassa. Kuvapari näkyy
kolmiulotteisena. Voit esimerkiksi käyttää tietokoneeseen Link-yhteydellä liitettyjä Meta Quest
-virtuaalilaseja.

1. Liitä virtuaalilasit ja avaa niiden valmistajan ohjelmisto. Jos käytät Meta Quest -virtuaalilaseja,
   käynnistä Link laseissa.
2. Paina ”VR-ikkuna”.
3. Käytä StereoSatia hiirellä ja näppäimistöllä pääikkunassa.
4. Lopeta virtuaalitodellisuusistunto painamalla ”VR-ikkuna” uudelleen.

Painikkeen nuolen valikossa oleva ”Keskitä VR-ikkuna uudelleen” siirtää ikkunan takaisin pään eteen.
Toiminto on käytettävissä istunnon aikana. Koko, etäisyys ja ympäröivän huoneen näyttäminen
(läpikatselu) säädetään kohdassa [”Virtuaalitodellisuus”](../configuracion/realidad-virtual.md).
Virtuaalitodellisuusikkunaa ja rinnakkaiskuvia näyttävien lasien ikkunaa ei voi käyttää yhtä aikaa: toisen avaaminen
sulkee toisen.

| Viesti | Toimenpide |
|---|---|
| ”OpenXR-suoritusympäristöä ei ole käytettävissä. …” | Asenna lasien ohjelmisto ja aktivoi niiden OpenXR-suoritusympäristö |
| ”OpenXR-suoritusympäristö ei löydä virtuaalilaseja. …” | Liitä lasit ja tarkista, että niiden ohjelmisto tunnistaa ne |

## Komennot ilman painiketta

Suorita nämä komennot [komentoruudusta](../cuadro-de-comandos.md) tai pikanäppäimellä.

| Komento | Oletuspikanäppäin | Vaikutus |
|---|---|---|
| ”Pohjoinen yläpuoliskossa” | Ei ole | Ottaa 180 asteen kierron käyttöön tai poistaa sen käytöstä (katso [”Stereoskopia”](../configuracion/estereoscopia.md)) |
| ”Nosta oikeaa kuvaa” | Vaihto + Page Up | Siirtää oikean silmän kuvaa 1 näyttöpikselin ylöspäin |
| ”Laske oikeaa kuvaa” | Vaihto + Page Down | Siirtää oikean silmän kuvaa 1 näyttöpikselin alaspäin |

Kaksi viimeistä korjaavat pystyparallaksia eli kuvien välistä pystysuuntaista siirtymää, joka estää kuvien
yhdistymisen kolmiulotteiseksi näkymäksi. Ne edellyttävät avointa stereokuvaparia ja toistuvat, kun
näppäintä pidetään painettuna. Korjausta ei tallenneta.
