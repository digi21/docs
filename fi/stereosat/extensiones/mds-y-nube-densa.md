# DSM ja tiheä pistepilvi
<!-- id: stereosat.dense-matching.compute-dsm -->
<!-- origen: 1663fc90df11224244adbedba096d9b667bb8be7 -->

”Laske DSM”-laajennus laskee stereokuvaparin molempien kuvien kattaman alueen korkeudet. Se etsii kuvista
samat yksityiskohdat tiheällä kuvasovituksella ja tallentaa tuloksen digitaalisena pintamallina (DSM,
hila, joka sisältää maaston ja sen päällä olevien kohteiden korkeudet), LAS-pistepilvenä
(pistepilvien siirtomuoto) tai molempina. Se tarvitsee stereokuvaparin, jossa on rationaalisten polynomien
kertoimet (RPC), sekä [lisenssin](README.md). Korkeudet ovat ellipsoidisia, kuten RPC-mallien korkeudet.

## Laskeminen

![Valintaikkuna ”Laske DSM”, jossa on hilasolun sivun pituus, tulostiedostot ja pisteiden määrän arvio](../../images/stereosat-mds.png)

1. Avaa stereokuvapari.
2. Napsauta ”Laske DSM” välilehden ”DSM” ryhmässä ”Tiheä kuvasovitus”.
3. Määritä asetukset ja napsauta ”Laske”.
4. Valitse kunkin tiedoston tallennuspaikka.
5. Seuraa edistymistä kohdassa [Taustatehtävät](../tareas-en-segundo-plano.md).

| Asetus | Vaikutus | Oletus |
|---|---|---|
| ”Hilasolun koko (m)” | DSM:n solun sivun pituus. Pienempi solu tuottaa enemmän yksityiskohtia ja pidentää laskentaa | Vasemman kuvan pikselin koko maastossa |
| ”Tallenna DSM GeoTIFF-muodossa” | Kirjoittaa GeoTIFF-tiedoston (TIFF, jossa on georeferointi) | Käytössä |
| ”Lataa DSM laskennan valmistuttua” | Lisää DSM:n ”Tasot”-paneeliin | Käytössä; vain GeoTIFF-tulosteen kanssa |
| ”Tallenna LAS-pistepilvi vasemman kuvan väreillä” | Kirjoittaa pistepilven | Pois käytöstä |

Jos LAS-pistepilven tallennus on käytössä, valintaikkunassa näkyvät pisteiden enimmäismäärä ja
LAS-tiedoston arvioitu koko.

## Kirjoitettavat tiedostot

| Tiedosto | Ehdotettu nimi | Sisältö |
|---|---|---|
| GeoTIFF | `<imagen izquierda>_mds.tif` | Korkeudet metreinä 32-bittisinä liukulukuina stereokuvaparin koordinaattijärjestelmässä; -32767 tarkoittaa solua, jolla ei ole korkeutta |
| LAS 1.2 | GeoTIFF-tiedoston nimi päätteellä `.las` tai `<imagen izquierda>_nube.las` | Piste jokaisen korkeuden sisältävän solun keskellä, vasemman kuvan väreillä |

Peruuttaminen poistaa väliaikaistiedostot ja säilyttää ennestään olemassa olevat kohdetiedostot.

## Alueet ilman korkeutta

Solu jää ilman korkeutta, jos kuvista ei löydy samaa yksityiskohtaa: piirteettömät pinnat, vesi, varjot tai
peittyneet alueet. Pikseleitä, joiden kaikki kanavat ovat enimmäisarvossaan, kuten kuvan valkoista reunaa,
käsitellään puuttuvina tietoina.

## Yleiset ilmoitukset

| Ilmoitus | Toimintaohje |
|---|---|
| ”Hilasolun koon on oltava luku, joka on suurempi kuin 0 m.” | Kirjoita luku |
| ”Valitse vähintään yksi tuloste: GeoTIFF tai LAS-pistepilvi.” | Valitse jokin tallennusvalintaruutu |
| ”GeoTIFF ja LAS eivät voi olla sama tiedosto. Valitse kummallekin tiedostolle eri polku.” | Valitse kaksi polkua |
| ”Hilasolun koolla … m DSM:n kullakin sivulla olisi yli … solua. Valitse suurempi hilasolun koko.” | Suurenna hilasolun kokoa |
| ”Tällä hilasolun koolla hilassa on … solua, mikä ylittää LAS 1.2 -tiedoston salliman enimmäismäärän … pistettä. Valitse suurempi hilasolun koko.” | Suurenna arvoa ”Hilasolun koko (m)” tai poista valinta ”Tallenna LAS-pistepilvi vasemman kuvan väreillä” |
| ”GeoTIFF-tiedostoa ei voi avata yksinomaiseen kirjoituskäyttöön. Jos DSM on ladattu ”Tasot”-paneeliin, poista se paneelista ja laske se uudelleen. Lisätiedot: …” | Poista DSM paneelista |
| ”… kuvan lukeminen epäonnistui: …” | Tarkista, että kuva on edelleen käytettävissä |
| ”Kuvien RPC-mallien korkeusvälit (HEIGHT_OFF ± HEIGHT_SCALE) eivät ole päällekkäisiä tai ne ovat virheellisiä.” | Tarkista, että kunkin kuvan RPC-tiedot kuuluvat kyseiseen kuvaan |
