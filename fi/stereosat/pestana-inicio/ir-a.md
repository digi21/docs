# Ryhmä ”Siirry”
<!-- id: stereosat.view.go-to-coordinates -->
<!-- origen: 7b96d4f7f497e3d44fde1aea47d1f511e2f3fe41 -->

”Aloitus”-välilehden ”Siirry”-ryhmä siirtää kohdistimen eli keskimerkin osoittaman maastopisteen haluttuun
sijaintiin. Molemmat painikkeet edellyttävät avointa stereokuvaparia, eikä kummallakaan ole oletuspikanäppäintä.
Näkymän mittakaava ja kierto eivät muutu.

## Siirry alkupisteeseen

”Siirry alkupisteeseen” siirtää kohdistimen mallin alkupisteeseen: vasemman kuvan rationaalisten polynomien
kertoimien (RPC, kuvan matemaattinen malli) määrittämään vertailupituusasteeseen, vertailuleveysasteeseen ja
vertailukorkeuteen.

## Siirry koordinaatteihin

![Valintaikkuna ”Siirry koordinaatteihin”, jossa on kolme koordinaattijärjestelmää ja avoin pistetiedosto](../../images/stereosat-ir-a-coordenadas.png)

1. Paina ”Siirry koordinaatteihin”.
2. Valitse vaihtoehto kohdasta ”Koordinaattijärjestelmä”.
3. Kirjoita koordinaatit tekstikenttään, jonka otsikko on ”X Y [Z]” tai maantieteellisillä koordinaateilla
   ”Pituusaste Leveysaste [h]”. Kentässä näkyy avattaessa kohdistimen nykyinen sijainti.
4. Paina ”OK”.

| Järjestelmä | Syötettävät tiedot |
|---|---|
| ”Tasokoordinaatit (UTM) + ellipsoidinen korkeus” | X (itä), Y (pohjoinen) ja Z metreinä. UTM tarkoittaa Universal Transverse Mercator -projektiota |
| ”Tasokoordinaatit (UTM) + EGM2008-korkeus” | X ja Y metreinä sekä Z metreinä EGM2008-geoidista eli vuoden 2008 Maan painovoimamallin geoidista |
| ”Maantieteelliset koordinaatit WGS 84 + ellipsoidinen korkeus” | Pituusaste ja leveysaste desimaaliasteina vuoden 1984 maailmanlaajuisessa geodeettisessa järjestelmässä (WGS 84) sekä korkeus metreinä |

Ellipsoidinen korkeus mitataan WGS 84 -ellipsoidista. EGM2008-vaihtoehto ei ole käytettävissä, jos
geoidihilaa ei ole ladattu kohdassa [”Geoidi”](../configuracion/geoide.md).

Kirjoita 2 tai 3 lukua ja erota ne välilyönneillä, pilkuilla, puolipisteillä tai sarkaimilla. Käytä
desimaalierottimena pistettä, sillä pilkku erottaa lukuja. Ilman kolmatta lukua kohdistin säilyttää nykyisen
korkeutensa. Jos ”Projisoi Z” on käytössä ja kohdesijainnissa on korkeustieto, kohdistin saa sen korkeuden.

Jos koordinaatit eivät kelpaa tai piste on jommankumman kuvan ulkopuolella, valintaikkuna jää auki ja
näyttää syyn punaisella, esimerkiksi ”Piste … on stereokuvaparin ainakin toisen kuvan ulkopuolella.” tai
”Odotettiin 2 tai 3 lukua (X Y Z), mutta löytyi …”.

StereoSat muistaa viimeksi valitun järjestelmän.

## Pisteen valitseminen tiedostosta

1. Paina valintaikkunassa ”Avaa pistetiedosto…”.
2. Valitse tekstitiedosto.
3. Napsauta pistettä luettelossa, jossa näkyvät ”Nimi”, X, Y, Z ja ”Kuvaus”. Pisteen koordinaatit siirtyvät
   tekstikenttään.
4. Tarkista, että ”Koordinaattijärjestelmä” vastaa tiedoston järjestelmää. StereoSat ei muunna koordinaatteja.
5. Paina ”OK”.

Tiedoston jokaisella rivillä on yksi piste: nimi, X, Y, Z ja valinnainen kuvaus erotettuina välilyönneillä,
sarkaimilla, pilkuilla, puolipisteillä tai yhtäsuuruusmerkillä. Käytä desimaalierottimena pistettä. StereoSat
ohittaa ensimmäisen otsikkorivin ja näyttää virheellisten rivien määrän. Esimerkki:

```text
V1 431250.20 4475120.75 652.31 Esquina de nave
V2 431400.00 4475300.50 649.10
```
