# Paneeli ”Tasot”
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

Paneeli ”Tasot” sisältää ladatut kuvat ja [digitaaliset
pintamallit](modelos-digitales-de-superficies.md) (DSM, korkeushilat). Siinä valitaan, minkä kuvan
kumpikin silmä näkee.

![Paneeli ”Tasot”, jossa vasen ja oikea kuva on merkitty, kolmas kuva on merkitsemättä ja mukana on DSM](../images/stereosat-capas.png)

## Painikkeet

| Painike | Toiminto |
|---|---|
| ”Lisää kuvia…” | Avaa tiedostoja tietokoneelta (katso [Kuvien avaaminen](abrir-imagenes.md)) |
| ”Lisää URL-osoitteesta…” (pilvikuvake) | Avaa kuvia Azure Blob Storage -säilöstä |

## Kuvan rivi

| Osa | Toiminto |
|---|---|
| Valintaruutu (”Näytä tai piilota kuva”) | Näyttää tai piilottaa kuvan; kuva pysyy ladattuna |
| Nimi ja koko pikseleinä | Kun osoitin pysäytetään kohdalle, näkyviin tulee polku tai verkko-osoite ilman jaetun käytön allekirjoitusta |
| ”V” (”Vasemman silmän kuva”) | Valitsee kuvan vasemmalle silmälle |
| ”O” (”Oikean silmän kuva”) | Valitsee kuvan oikealle silmälle |
| ”×” (”Poista kuva”) | Poistaa kuvan ladattujen kuvien luettelosta; ei poista tiedostoa |

## Kuvaparin muodostaminen

1. Paina vasemman silmän kuvan kohdalla ”V”.
2. Paina oikean silmän kuvan kohdalla ”O”.

StereoSat näyttää kuvaparin. Kumpikin merkki voi olla enintään yhdessä kuvassa, ja kullakin kuvalla voi olla enintään yksi
merkki. Jos merkkejä on vain yksi, StereoSat näyttää vain merkityn kuvan. Jos kuvaparia ei voida muodostaa (kuvasta
puuttuvat rationaalisten polynomien kertoimet eli RPC-kertoimet tai kuvilla ei ole yhteistä peittoaluetta), StereoSat näyttää
syyn ja peruu viimeisimmän merkin ”V” tai ”O” asettamisen kuvalle. Jos poistat paneelista kuvaparin toisen kuvan, StereoSat näyttää vain jäljelle jäävän kuvan.

## Kuvan pikavalikko

Napsauta riviä hiiren oikealla painikkeella.

| Valinta | Toiminto |
|---|---|
| ”Näytä koko kuva” | Sovittaa näkymän ikkunaan; käytettävissä, jos kuva on näkyvissä |
| ”Näytä vain tämä” | Näyttää kuvan ilman kuvaparia |
| ”Kanavien järjestys” | Määrittää kunkin kanavan merkityksen; näkyy kuvissa, joissa on vähintään 2 kanavaa |
| ”Ominaisuudet…” | Näyttää polun tai URL-osoitteen, koon, pyramiditasot (kuvan pienennetyt kopiot), kanavat, bittimäärän näytettä kohti ja RPC-kertoimien lähteen |

Rivin kaksoisnapsautus suorittaa toiminnon ”Näytä koko kuva”, jos kuva on näkyvissä. Muussa tapauksessa se näyttää kuvan yksinään.

## Kanavien järjestys

Kanava on monispektrisen kuvan yksittäinen spektrikanava, esimerkiksi punainen tai lähi-infrapuna.
StereoSat tunnistaa kanavat metatiedoista. Jos kuvassa ei ole kanavien järjestyksen ilmoittavia metatietoja, StereoSat olettaa järjestyksen:
4-kanavaisessa kuvassa sininen, vihreä, punainen ja infrapuna. Jos värit ovat väärin, muuta järjestystä:

1. Napsauta kuvaa hiiren oikealla painikkeella.
2. Valitse ”Kanavien järjestys”.
3. Valitse vaihtoehto.

Ensimmäinen vaihtoehto alkaa sanalla ”Automaattinen” ja kertoo tunnistetun järjestyksen ja sen lähteen. Muut vaihtoehdot riippuvat
kanavien määrästä:

| Kanavat | Vaihtoehdot |
|---|---|
| 2 | ”Harmaa, läpinäkyvyys” ja ”Kaksi kanavaa” |
| 4 | ”Punainen, Vihreä, Sininen, Lähi-infrapuna 1”, ”Sininen, Vihreä, Punainen, Lähi-infrapuna 1”, ”Punainen, Vihreä, Sininen, Läpinäkyvyys” ja ”Tunnistamaton” |
| 8 | ”WorldView” (jonka perässä ovat sen kanavat) ja ”Tunnistamaton” |
| Muu määrä, vähintään 3 | ”Tunnistamaton” |

StereoSat käyttää kanavien nimiä ”Rannikkosininen”, ”Sininen”, ”Vihreä”, ”Keltainen”, ”Punainen”, ”Punareuna”,
”Lähi-infrapuna 1”, ”Lähi-infrapuna 2”, ”Pankromaattinen (PAN)” ja ”Läpinäkyvyys”. Jos kanavan merkitystä
ei tunneta, sen nimenä on ”Kanava” ja sen numero. StereoSat muistaa valinnan kyseiselle kuvalle. ”Automaattinen” poistaa valitulle kuvalle tallennetun kanavajärjestyksen. Näytettävät kanavat
valitaan painikkeella [”Kanavat”](pestana-inicio/imagen.md).

## DSM:n rivi

DSM:t näkyvät kuvien alapuolella latausjärjestyksessä. Jokaisella rivillä näkyy nimi, koko
hilasoluina, hilasolun koko metreinä ja painike ”×” (”Poista DSM”). StereoSat ei piirrä DSM:iä.
