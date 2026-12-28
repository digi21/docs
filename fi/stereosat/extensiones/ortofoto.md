# Ortokuva
<!-- id: stereosat.orthophoto.compute-orthophoto -->
<!-- origen: 522d22ed0b56b38ea146678069b768273a4195c6 -->

”Laske ortokuva”-laajennus luo ortokuvan: kuvan, josta perspektiivin ja maastonmuotojen aiheuttamat siirtymät
on poistettu ja joka voidaan asettaa kartan päälle. Se käyttää stereokuvaparin jompaakumpaa kuvaa ja
digitaalisen pintamallin (DSM) korkeuksia tai vakiokorkeutta. Se tarvitsee stereokuvaparin, jossa on
rationaalisten polynomien kertoimet (RPC), sekä [lisenssin](README.md).

## Laskeminen

![Valintaikkunan ”Laske ortokuva” yläosa, jossa on lähdekuva ja pikselikoko](../../images/stereosat-ortofoto.png)

![Valintaikkunan ”Laske ortokuva” alaosa, jossa on alue, interpolointi ja tulostiedostojen asetukset](../../images/stereosat-ortofoto-opciones.png)

1. Avaa stereokuvapari ja, jos haluat käyttää DSM:ää, lataa se [”Tasot”-paneeliin](../panel-capas.md).
2. Napsauta ”Laske ortokuva” välilehden ”Ortokuva” ryhmässä ”Orto-oikaisu”.
3. Määritä asetukset ja napsauta ”Laske”.
4. Valitse GeoTIFF-tiedoston nimi. Ehdotettu nimi on `<imagen>_orto.tif`.
5. Seuraa edistymistä kohdassa [Taustatehtävät](../tareas-en-segundo-plano.md).

| Asetus | Arvot | Oletus |
|---|---|---|
| ”Lähdekuva” | ”Vasen kuva” tai ”Oikea kuva” | Vasen |
| ”Pikselikoko (m)” | Suurempi kuin 0 | Kuvan pikselin koko maastossa |
| ”Korkeudet” | ”Tasot-paneelin DSM:t” tai ”Vakiokorkeus” | ”Tasot-paneelin DSM:t” |
| ”Ellipsoidinen vakiokorkeus (m)” | Vain asetuksella ”Vakiokorkeus” | Kohdistimen korkeus tai, jos sitä ei ole, RPC-mallin viitekorkeus |
| ”DSM:n aukkojen täytön enimmäishakuetäisyys (m)” | 0-100, raja-arvot mukaan lukien; 0 poistaa DSM:n aukkojen täytön käytöstä | 10 |
| ”Alue” | ”Kuvan peittoalue” (kuvan kattama alue) tai ”Suorakulmio” | Peittoalue |
| ”Pienin itäkoordinaatti (m)”, ”Pienin pohjoiskoordinaatti (m)”, ”Suurin itäkoordinaatti (m)”, ”Suurin pohjoiskoordinaatti (m)” | Vain asetuksella ”Suorakulmio” | Peittoalueen rajaava suorakulmio |
| ”Interpolointi” | ”Lähin naapuri”, ”Bilineaarinen” tai ”Bikuubinen” | ”Bilineaarinen” |
| ”Tallenna alfakanava (läpinäkyvyys)” | Kyllä tai ei | Kyllä |
| ”Kirjoita myös TIFF-georeferointitiedosto (.tfw)” | Kyllä tai ei | Ei |
| ”Lisää ortokuva Tasot-paneeliin” | Kyllä tai ei | Kyllä |

Jos DSM:iä on useita, StereoSat käyttää kullekin tulosteen pisteelle luettelon ensimmäistä DSM:ää, joka antaa
korkeuden kyseisessä pisteessä. Aukkojen täyttö arvioi korkeuden pienille alueille, joilta tieto puuttuu,
kuten puiden vieressä oleville alueille.

Valintaikkunassa näkyy arvio pakkaamattoman tiedoston enimmäiskoosta. Laskennan aikana levyllä on oltava
vapaata tilaa neljä kertaa tämän koon verran.

## Kirjoitettavat tiedostot

- Pilvikäyttöön optimoitu GeoTIFF (COG, jossa on kuvalohkot ja pienennetyt pyramiditasot), joka sisältää kaikki kuvan kanavat
  ja haluttaessa alfakanavan. Alfakanavaa käytettäessä pikselit, joilta puuttuu korkeus tai kuva, ovat läpinäkyviä.
- Haluttaessa `.tfw`-tiedosto, joka on 6-rivinen tekstitiedosto ja sisältää pikselin sijainnin ja koon.

## Rajoitukset

StereoSat ei tunnista peittyneitä alueita: DSM:ää käytettäessä ortokuva saattaa toistaa julkisivuja
maastoalueilla, jotka eivät näy lähdekuvassa. Se ei myöskään yhdistä kahta kuvaa mosaiikiksi.

## Yleiset ilmoitukset

| Ilmoitus | Toimintaohje |
|---|---|
| ”Yksikään Tasot-paneelin DSM ei anna korkeuksia. Lataa DSM tai valitse vakiokorkeus.” | Lataa alueen kattava DSM |
| ”Korkeuksia antavien Tasot-paneelin DSM:ien rajaavalla suorakulmiolla ei ole yhteistä peittoaluetta … kuvan kanssa.” | Lataa alueen DSM |
| ”Pikselikoon on oltava luku, joka on suurempi kuin 0 m.” | Kirjoita luku |
| ”Pikselikoolla … m ortokuvan kummallakin sivulla olisi yli … pikseliä. Valitse suurempi pikselikoko tai pienempi alue.” | Suurenna arvoa ”Pikselikoko (m)” |
| ”Kansion … levyllä on … GB vapaata tilaa, ja laskenta tarvitsee … GB (neljä kertaa ortokuvan pakkaamattoman koon verran).” | Vapauta tilaa tai valitse toinen levy |
| ”StereoSat ei voi korvata tiedostoa … ortokuvalla. Jos kohdekuva on ladattu Tasot-paneeliin, poista kohdekuva Tasot-paneelista ja laske ortokuva uudelleen.” | Poista kuva paneelista tai käytä toista nimeä |
