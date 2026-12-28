# Kuvien avaaminen
<!-- id: stereosat.open-images -->
<!-- origen: 588834dd841266fad0d1f1a67d3e2bb53241b9a6 -->

StereoSat avaa kuvia tietokoneelta ja Azure Blob Storage -säilöstä (Microsoftin pilvessä olevasta
tiedostovarastosta). Jokainen avattu kuva näkyy [paneelissa ”Tasot”](panel-capas.md).

## Tiedostomuodot

| Tiedostomuoto | Tietokoneelta | Verkko-osoitteesta (URL) |
|---|---|---|
| Tiilitetty TIFF (jaettu neliönmuotoisiin lohkoihin) | Kyllä | Kyllä |
| COG (Cloud Optimized GeoTIFF, tiilitetty TIFF, jossa on pienennettyjä kuvatasoja) | Kyllä | Kyllä |
| Kaistaleittain tallennettu TIFF (jaettu riveihin) | Kyllä, COG-muotoon muuntamisen jälkeen | Ei |
| JPEG 2000 (`.jp2`, `.j2k`) | Kyllä, COG-muotoon muuntamisen jälkeen | Ei |
| DIMAP-tuote (esimerkiksi Pléiades-kuvien toimitusmuoto; avataan sen tiedosto `DIM_*.XML`), joka sisältää JPEG 2000 -kuvia | Kyllä, COG-muotoon muuntamisen jälkeen | Ei |

Näytteiden on oltava 8- tai 16-bittisiä etumerkittömiä kokonaislukuja (JPEG-pakkauksessa 12-bittisiä).

## RPC-kertoimet

Kuvaparin muodostamiseen tarvitaan kummankin kuvan rationaalisten polynomien kertoimet (RPC), eli malli,
joka yhdistää jokaisen pikselin maaston pisteeseen. StereoSat etsii niitä seuraavista paikoista:

- itse kuvasta (TIFF-tunniste 50844);
- samassa kansiossa olevista tiedostoista `<nombre de la imagen>.rpb`, `<nombre de la imagen>_rpc.txt`,
  `<nombre de la imagen>.json` ja `DIM_*.xml`.

Jos StereoSat ei löydä kuvaparin kuvan RPC-kertoimia, se pyytää valitsemaan tiedoston. Jos kuvan vieressä on
tiedosto `<nombre de la imagen>.digi3d_rpcba`, StereoSat soveltaa siinä olevaa korjausta RPC-kertoimiin.
Tämän tiedoston luo [RPC-blokkitasoitus](extensiones/ajuste-en-bloque-de-rpc.md).

## Tietokoneella olevien tiedostojen avaaminen

1. Paina paneelissa ”Tasot” painiketta ”Lisää kuvia…”.
2. Valitse yksi tai useita tiedostoja.
3. Paina tiedostonvalitsimessa ”Avaa”.

Jos ikkunan keskellä ei vielä näy yhtään kuvaa:

- Jos valitset yhden tiedoston, StereoSat näyttää sen kuvan.
- Jos valitset kaksi tiedostoa, StereoSat näyttää ne stereokuvaparina: ensimmäinen on vasemman silmän
  kuva ja toinen oikean silmän kuva.
- Jos valitset vähintään kolme tiedostoa, StereoSat näyttää ensimmäisen kuvan ja lisää muut paneelin ”Tasot” luetteloon.

Jos näkyvissä on jo kuva tai kuvapari, StereoSat säilyttää nykyisen näkymän ja lisää uudet kuvat
paneelin ”Tasot” luetteloon. Saat ne näkyviin niiden rivien painikkeilla (katso [Paneeli ”Tasot”](panel-capas.md)).

[Komentoruudun](cuadro-de-comandos.md) komento ”Avaa kuva…” avaa saman tiedostonvalitsimen
kuin ”Lisää kuvia…”.
Komento ”Avaa stereokuvapari…” pyytää valitsemaan kaksi tiedostoa peräkkäin: ensin vasemman kuvan ja
sitten oikean.

Paikallinen TIFF-tiedosto, jossa on yksi 32-bittinen liukulukukanava, ladataan
[digitaalisena pintamallina](modelos-digitales-de-superficies.md), ei kuvana.

## Kaistaleittain tallennetun TIFF-tiedoston muuntaminen

StereoSat näyttää valintaikkunan ”Muunna TIFF COG-muotoon?”. Alkuperäistä tiedostoa ei muuteta.

1. Paina ”Muunna”, jos haluat luoda tiedoston `<nombre>_cog.tif` kuvan kansioon, tai ”Valitse sijainti…”, jos haluat
   tallentaa sen toiseen kansioon.
2. Odota muunnoksen valmistumista. StereoSat lataa kopion.

## JPEG 2000 -kuvan tai DIMAP-tuotteen muuntaminen

Kun avaat JPEG 2000 -kuvan tai DIMAP-tuotteen uudelleen, StereoSat käyttää olemassa olevaa COG-tiedostoa,
elleivät alkuperäiset tiedostot ole muuttuneet.

1. Tarkista valintaikkunasta ”Muunna JPEG 2000 -kuva COG-muotoon?” COG-tiedoston polku, arvioitu koko ja
   tarvittava vapaa levytila.
2. Paina ”Muunna” tai ”Valitse sijainti…”.
3. Seuraa edistymistä paneelissa [Taustatehtävät](tareas-en-segundo-plano.md).

Muunnokset suoritetaan yksi kerrallaan. DIMAP-tuotteen osat muodostavat yhden kuvan.
Kuvaparin molemmat kuvat ladataan, kun molemmat muunnokset ovat valmiit. ”Muunna” ei ole käytettävissä,
jos kohde ei kelpaa, ja valintaikkuna kertoo syyn (esimerkiksi levytilan puutteen).

## Avaaminen verkko-osoitteesta

Linkin on osoitettava julkiseen säilöön, tai siinä on oltava jaetun käytön allekirjoitus (SAS, linkkiin
sisältyvä tilapäinen käyttöoikeus), joka sallii lukemisen ja sisällön luetteloinnin. Linkki voi osoittaa
säilön sisällä olevaan kansioon.

1. Paina paneelissa ”Tasot” painiketta ”Lisää URL-osoitteesta…”.
2. Liitä linkki kenttään ”Säilön linkki”.
3. Paina ”Näytä kuvat”. Luetteloissa näkyvät `.tif`- ja `.tiff`-tiedostot.
4. Valitse vasen ja oikea kuva. Jos haluat ladata vain yhden kuvan, valitse kohdasta
   ”Oikea kuva” vaihtoehto ”(ei mitään)”.
5. Paina ”Avaa”.

Komento ”Avaa kuva URL-osoitteesta…” näyttää valintaikkunan, jossa on yksi kuvaluettelo.
Komento ”Avaa stereokuvapari URL-osoitteesta…” näyttää valintaikkunan, jossa vasemmalle ja oikealle kuvalle on
omat luettelonsa. StereoSat ei tallenna SAS-allekirjoitusta lokiin eikä asetuksiin.

## Virheilmoitukset

| Ilmoitus | Toimi näin |
|---|---|
| ”Linkin jaetun käytön allekirjoitus vanheni … Pyydä uusi linkki.” | Pyydä säilön omistajalta uusi linkki |
| ”Jaetun käytön allekirjoituksen on sallittava lukeminen ja sisällön luettelointi (sp=rl).” | Pyydä linkki, joka sallii lukemisen ja sisällön luetteloinnin |
| ”Säilössä ei ole .tif- tai .tiff-kuvia.” | Tarkista linkin osoittama kansio |
| ”Kuvaa ei ole tiilitetty” | Jos kuva on verkossa, muunna se COG-muotoon ja lähetä se säilöön |
| ”RPC-kertoimia ei löytynyt” | Kopioi RPC-tiedosto kuvan viereen tai valitse se, kun StereoSat pyytää |
| ”Kuvilla ei ole yhteistä peittoaluetta” | Valitse kaksi kuvaa, jotka kattavat saman maastoalueen |
| ”Molemmat kuvat ovat sama tiedosto” | Valitse kaksi eri kuvaa |
| ”Pakkausta ei tueta”, ”Värimallia ei tueta” tai ”Näytemuotoa ei tueta” | Muunna kuva tuettuun muotoon |

Jos SAS-allekirjoitus vanhenee kuvan ollessa avoinna, StereoSat pyytää uutta linkkiä samaan säilöön.
