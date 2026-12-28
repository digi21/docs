# Ryhmä ”Kuva”
<!-- id: stereosat.group.image -->
<!-- origen: 6eb8edbc80142877e184b1f6cd355cedf52a0fd4 -->

”Aloitus”-välilehden ”Kuva”-ryhmä muuttaa kuvien esitystapaa. Se ei muuta tiedostoja. Ryhmän molemmista
painikkeista avautuu paneeli, jossa ovat toiminnon säätimet.

## Kuvan säädöt

![Avattava paneeli ”Kuvan säädöt”, jossa on kirkkaus, kontrasti ja gamma](../../images/stereosat-ajustes-de-imagen.png)

| Säädin | Vaikutus |
|---|---|
| ”Kirkkaus (%)” | Vaalentaa tai tummentaa; arvot -100–100, raja-arvot mukaan lukien |
| ”Kontrasti (%)” | Lisää tai vähentää vaaleiden ja tummien sävyjen eroa; arvot -100–100 |
| ”Gamma” | Vaalentaa tai tummentaa keskisävyjä; arvot 0,1–10 |
| ”Negatiivi” | Kääntää värit vastakkaisiksi |
| ”Harmaasävyt” | Näyttää kuvan mustavalkoisena |
| ”Palauta” | Poistaa kaikki säädöt |

Säädöt vaikuttavat molempiin kuviin, eikä niitä tallenneta: StereoSat käynnistyy ilman säätöjä.

## Kanavat

Kanava on monispektrisen kuvan yksittäinen spektrikanava. ”Kanavat” määrittää, mitkä kanavat
näytetään näytöllä punaisena, vihreänä ja sinisenä.

![Avattava paneeli ”Kanavat”, jossa ”Vääräväri-infrapuna” on valittuna](../../images/stereosat-bandas.png)

| Vaihtoehto | Näyttää | Vaatimus |
|---|---|---|
| ”Luonnonväri” | Silmän näkemät värit (oletusvaihtoehto) | Ei vaatimuksia |
| ”Vääräväri-infrapuna” | Kasvillisuuden punaisina sävyinä | Vähintään 3 kanavaa, joihin kuuluvat lähi-infrapuna, punainen ja vihreä |
| ”Vesi ja rannikko” | Veden ja rannikon yksityiskohdat | Vähintään 3 kanavaa, joihin kuuluvat vihreä, sininen ja rannikkosininen |
| ”Yksi kanava harmaasävyinä” | Luettelosta valitun kanavan | Vähintään 2 kanavaa |
| ”Mukautettu” | Punaiselle, vihreälle ja siniselle valitut kolme kanavaa | Vähintään 3 kanavaa |
| ”Palauta” | Palauttaa vaihtoehdon ”Luonnonväri” | |

Läpinäkyvyyskanavia ei lasketa mukaan. Vaihtoehdot, joita kuva ei tue, eivät ole käytettävissä.
Stereokuvaparin molemmissa kuvissa on oltava valitut kanavat. Paneeli kertoo, mistä kanavien järjestys on
peräisin:

- ”Kanavien järjestys on luettu kuvan metatiedoista.”
- ”Kanavien järjestys on määritetty ”Tasot”-paneelissa.”
- ”Kanavien järjestys on oletettu. Muuta kanavien järjestystä napsauttamalla kuvaa hiiren kakkospainikkeella ”Tasot”-paneelissa.” Katso
  [Kanavien järjestys](../panel-capas.md).

Kuvassa, jossa on vain punainen, vihreä ja sininen kanava, ei ole lähi-infrapuna- eikä rannikkosinistä kanavaa,
joten ”Vääräväri-infrapuna” ja ”Vesi ja rannikko” eivät ole käytettävissä. [Aloittaminen](../primeros-pasos.md)-sivun
esimerkkimallissa on 8 kanavaa, ja se tukee kaikkia vaihtoehtoja.

Muiden kanavien näyttäminen:

1. Paina ”Kanavat”.
2. Valitse vaihtoehto.
3. Valitse kanavat luetteloista, kun käytössä on ”Yksi kanava harmaasävyinä” tai ”Mukautettu”.

Kun asetteluna on ”Anaglyfi” ja kolme näyttökanavaa eivät näytä samaa kuvakanavaa, kumpikin silmä näkee eri
kuvakanavan ja syvyysvaikutelma jää heikoksi. Paneeli varoittaa tästä; paina ”Näytä harmaasävyinä”, jolloin
”Harmaasävyt” otetaan käyttöön.

Valinta säilyy StereoSatin sulkemiseen asti. Kun kuvat ovat 16-bittisiä, StereoSat säätää kunkin kanavan
kontrastin automaattisesti.
