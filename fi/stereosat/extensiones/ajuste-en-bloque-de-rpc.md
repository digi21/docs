# RPC-blokkitasoitus
<!-- id: stereosat.rpc-bundle-adjustment.adjust -->
<!-- origen: 8f389071d6373a413f22c1ee8298fbd50c1f199a -->

”RPC-blokkitasoitus”-laajennus korjaa stereokuvaparin molempien kuvien rationaalisten polynomien kertoimia
(RPC, malli, joka yhdistää kunkin pikselin maastopisteeseen), jotta kuvat vastaavat tunnettuja pisteitä.
Se käyttää tukipisteitä (joiden koordinaatit tunnetaan) ja liitospisteitä (sama yksityiskohta mitattuna
molemmista kuvista ilman tunnettuja maastokoordinaatteja). Se tarvitsee paikallisen stereokuvaparin, jossa on RPC-tiedot, sekä [lisenssin](README.md).

![Paneeli ”RPC-blokkitasoitus”, jossa on mitatut pisteet ja jäännösvirhetaulukko](../../images/stereosat-ajuste-rpc.png)

## Pistetiedoston valmisteleminen

Kirjoita tiedostoon yksi piste riville: nimi, X, Y, Z ja haluttaessa kuvaus. Kentät erotetaan välilyönneillä,
sarkaimilla, pilkuilla, puolipisteillä tai yhtäsuuruusmerkillä. Lukujen desimaalierotin on piste.
Tiedostomuoto voi olla `.txt`, `.csv` tai `.xyz` ja merkistökoodaus UTF-8 tai Windows-1252.
Kahdella pisteellä ei saa olla samaa nimeä.

## Tasoituksen tekeminen

1. Avaa stereokuvapari ja napsauta ”RPC-blokkitasoitus” välilehden ”Tasoitus” ryhmässä ”Orientointi”.
   Paneeli avautuu oikealle.
2. Valitse ”Tiedoston koordinaattijärjestelmä”: ”Tasokoordinaatit (UTM) + ellipsoidinen korkeus”,
   ”Tasokoordinaatit (UTM) + EGM2008-korkeus” tai ”Maantieteelliset koordinaatit WGS 84 + ellipsoidinen korkeus”.
   UTM on Universal Transverse Mercator -projektio, WGS 84 on vuoden 1984 maailmanlaajuinen geodeettinen
   järjestelmä ja EGM2008 on vuoden 2008 painovoimamallin geoidi, joka tarvitsee [hilan](../configuracion/geoide.md).
3. Napsauta ”Avaa pistetiedosto…” kohdassa ”Pistetiedosto” ja valitse tiedosto.
4. Ota [”Siirrä kuvaa hiirellä”](../pestana-inicio/raton.md) käyttöön (välilyöntinäppäin).
5. Valitse piste, napsauta ”Mittaa”, kohdista mittausmerkki yksityiskohtaan sekä tasossa että korkeussuunnassa
   ja paina hiiren vasenta painiketta.
6. Mittaa muut tukipisteet toistamalla vaihe 5. Lisää liitospiste napsauttamalla ”Lisää liitospiste” ja mittaa se.
7. Tarkista jäännösvirheet.
8. Napsauta ”Käytä” ja vahvista kohdassa ”Korvaa RPC-korjaukset”.

## Paneelin painikkeet ja asetukset

| Toiminto | Toiminta |
|---|---|
| ”Mittaa” | Mittaa valitun pisteen |
| ”Lisää liitospiste” | Mittaa uuden liitospisteen |
| ”Poista mittaus” | Poistaa mittauksen; liitospiste poistetaan kokonaan |
| ”Ohita” | Valitsee seuraavan tukipisteen mittaamatta |
| ”Suurin kuvan jäännösvirhe” | Siirtyy pisteeseen, jolla on suurin virhe pikseleinä jommassakummassa kuvassa |
| ”Suurin maaston jäännösvirhe” | Siirtyy tukipisteeseen, jolla on suurin virhe metreinä |
| ”Tallenna raportti…” | Tallentaa tekstiraportin (ehdotettu nimi `informe-ajuste-en-bloque-de-rpc.txt`) |
| ”Käytä” | Kirjoittaa korjaukset, näyttää stereokuvaparin uudelleen ja päättää komennon |
| ”Valitse seuraava tukipiste ja pyydä sen mittausta automaattisesti” | Oletusarvoisesti käytössä |

Taulukossa näkyvät ”Nimi”, ”Tyyppi” (”Tukipiste” tai ”Liitospiste”), onko piste ”Mitattu”, sijainti pikseleinä
kummassakin kuvassa (”Rivi vas. (px)”, ”Sar. vas. (px)”, ”Rivi oik. (px)” ja ”Sar. oik. (px)”;
vas. tarkoittaa vasenta ja oik. oikeaa) sekä koordinaatit ”E (m)”, ”N (m)” ja ”h (m)” (itäkoordinaatti,
pohjoiskoordinaatti ja ellipsoidinen korkeus). ”Jäännösvirheet” näyttää keskiarvon, enimmäisarvon ja RMS:n (neliöllisen keskiarvon).

## Tasoitettavat parametrit

| Mitatut pisteet | Tasoitus |
|---|---|
| Vain liitospisteitä, alle 3 | Vasenta kuvaa ei tasoiteta; oikeaan tehdään vain siirtymä |
| Yksi tukipiste ja vähintään yksi liitospiste | Vain kummankin kuvan siirtymä (A0, B0) |
| Vain liitospisteitä, 3 tai enemmän, tai muut tapaukset | Kaikki parametrit |

## Kirjoitettavat tiedostot

”Käytä” kirjoittaa `<nombre de la imagen>.digi3d_rpcba`-tiedoston kummankin kuvan viereen. StereoSat lukee sen
aina kuvaa avattaessa. Poista korjaus poistamalla molemmat tiedostot. Mittausistunto tallennetaan ja
palautetaan, kun sama stereokuvapari avataan.

## Yleiset ilmoitukset

| Ilmoitus | Toimintaohje |
|---|---|
| ”Tasoitus vaatii paikalliset kuvat: stereokuvaparin toinen kuva on etäkuva.” | Lataa kuvat ja avaa ne tietokoneelta |
| ”Pistetiedoston … lukeminen epäonnistui: …” | Korjaa tiedosto, esimerkiksi toistuvat nimet |
| ”… pistetiedoston riviä ohitettiin, koska ne eivät sisällä tukipisteitä (jokainen piste tarvitsee nimen sekä X-, Y- ja Z-koordinaatit).” | Tarkista nämä rivit |
| ”Ei tulosta: laskenta ei konvergoitunut.” | Tarkista mittaukset ja koordinaattijärjestelmä |
| ”Käyttöön otettavaa kelvollista tulosta ei ole.” | Mittaa pisteitä, kunnes tulos saadaan |
| ”… tukipistettä ei voi muuntaa stereokuvaparin koordinaattijärjestelmään (leveysaste tai pituusaste on sallitun alueen ulkopuolella tai muunnosta ei ole käytettävissä), eikä niitä käytetä: …” | Tarkista valittu järjestelmä |
