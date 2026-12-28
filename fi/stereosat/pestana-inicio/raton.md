# Ryhmä ”Hiiri”
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

Välilehden ”Aloitus” ryhmä ”Hiiri” ohjaa kuvan siirtämistä ja kohdistimen korkeutta. Kohdistin on
maaston piste, jota kuva-alueen keskellä oleva kiinteä merkki osoittaa.

## Kuvan siirtäminen hiirellä

Tämä tila kaappaa hiiren: osoitin katoaa, ja hiiren liike siirtää kuvaa. Tilan
pikanäppäin on välilyöntinäppäin.

1. Paina ”Siirrä kuvaa hiirellä” tai välilyöntinäppäintä.
2. Liikuta hiirtä. Merkki liikkuu kuvan päällä hiiren liikkeen suuntaan.
3. Poista hiiren kaappaus käytöstä painamalla välilyöntinäppäintä tai Esc-näppäintä.

| Toiminto hiiren ollessa kaapattuna | Tulos |
|---|---|
| Rullan pyörittäminen | Muuttaa zoomausta; jos kuvapari on avoinna ja käytössä on XYZ-hiiri, muuttaa kohdistimen korkeutta |
| Vaihtonäppäin + rulla, kun kuvapari on avoinna | Muuttaa kohdistimen korkeutta; XYZ-hiirellä zoomausta |
| Ctrl-näppäimen pitäminen painettuna | Vapauttaa hiiren tilapäisesti |
| Vasen painike, kun laajennus pyytää pistettä | Mittaa pisteen kohdistimen sijainnista |

Kun tila on käytössä, StereoSat näyttää kuvan päällä ilmoituksen ”Hiiren kaappaus on käytössä.
Poista hiiren kaappaus käytöstä painamalla … tai Esc. Vapauta hiiri tilapäisesti pitämällä Ctrl-näppäintä
painettuna.” Kolmen pisteen paikalla näkyy pikanäppäin. Voit piilottaa ilmoituksen
osiossa [”Hiiret”](../configuracion/ratones.md). Samassa osiossa voit myös valita, että rulla muuttaa
korkeutta (”XYZ-hiiri”), tai määrittää tämän toiminnon toiselle hiirelle tai pallohiirelle.

Kun hiirtä ei ole kaapattu, voit siirtää kuvaa vetämällä hiiren vasemmalla tai keskipainikkeella, muuttaa zoomausta
rullalla, muuttaa korkeutta vaihtonäppäimellä + rullalla (kun kuvapari on avoinna) ja sovittaa näkymän ikkunaan kaksoisnapsauttamalla. Kun käytössä on
XYZ-hiiri ja kuvapari on avoinna, rulla muuttaa korkeutta ja vaihtonäppäin + rulla zoomausta.

## Nopeusasetukset

Painike ”Nopeusasetukset” avaa kaksi liukusäädintä. Kummankin kerroin on välillä 0,1 ja 10, rajat mukaan lukien.
Kerroin 1 säilyttää nopeuden ennallaan.

| Säädin | Kertoo |
|---|---|
| ”XY-nopeus” | Kuvan siirtymän hiiren ollessa kaapattuna |
| ”Z-nopeus” | Kohdistimen korkeuden muutoksen rullaa, Z-hiiriä ja vaihtonäppäintä + rullaa käytettäessä |

1. Siirrä liukusäädin haluamaasi kertoimeen. Paneeli näyttää arvon, esimerkiksi ×1,00.
2. Palauta molemmat kertoimet arvoon 1 painamalla ”Palauta”.

StereoSat tallentaa molemmat kertoimet. XY- ja Z-nopeuskertoimet eivät vaikuta osoittimella vetämiseen, zoomaukseen eivätkä komentoihin.

## Projisoi Z

”Projisoi Z” on vaihtopainike. Se on käytettävissä, kun kuvapari on avoinna. Toiminto on pois käytöstä aina
StereoSatin käynnistyessä. Sillä ei ole oletuspikanäppäintä.

1. Paina ”Projisoi Z”.
2. Siirrä kuvaa. Kohdistimen korkeus päivittyy jokaisessa sijainnissa.

StereoSat ottaa korkeuden ensimmäisestä ladatusta digitaalisesta pintamallista (DSM, korkeushila), jossa
on korkeustieto kyseisessä sijainnissa. Jos yhdessäkään ei ole korkeustietoa, ohjelma laskee korkeuden kuvasovituksella eli etsimällä
samoja yksityiskohtia molemmista kuvista. StereoSat lisää kuvan päällä näkyvän korkeuden perään tekstin ”(DSM)” tai ”(kuvasovitus)”.

- Kun DSM tai kuvasovitus antaa korkeuden, rulla ja Z-hiiret eivät muuta sitä.
- Kun korkeutta ei voida laskea, kohdistin säilyttää edellisen korkeutensa.
- Kuvasovituksella saatu korkeus voi olla likimääräinen, kunnes pisteen laskenta valmistuu.
- EGM2008-korkeuksia (vuoden 2008 painovoimamallin geoidiin perustuvia korkeuksia) sisältävä DSM tarvitsee
  geoidihilan (katso [”Geoidi”](../configuracion/geoide.md)).
