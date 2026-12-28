# Pikanäppäimet
<!-- id: stereosat.config.atajos -->
<!-- origen: 8a6b63d0aeb45b503410dc0ae3f048ebb8b1d45a -->

”Pikanäppäimet”-osiossa määritetään komentojen näppäimet. Pikanäppäin voi olla yksi näppäinyhdistelmä,
kuten Ctrl+K, tai kaksi peräkkäistä yhdistelmää, kuten Ctrl+K ja sen jälkeen Ctrl+L. Oletuspikanäppäimet ovat
[komentoruudun](../cuadro-de-comandos.md) taulukossa.

![Osio ”Pikanäppäimet”, jossa on kentät näppäinyhdistelmän määrittämiseen ja komentotaulukko](../../images/stereosat-atajos.png)

Taulukossa näkyvät ”Komento”, ”Komennon nimi”, ”Pikanäppäin”, ”Oletus” ja ”Huomautus”. Huomautus kertoo, jos
oletuspikanäppäin ei ole käytössä, koska se on ristiriidassa toisen pikanäppäimen kanssa.
”Hae komennolla, komennon nimellä tai näppäimillä” suodattaa taulukon.

## Pikanäppäimen määrittäminen

1. Napsauta ”Yhdistelmä”-kenttää ja paina näppäimiä. Jos pikanäppäimessä on kaksi vaihetta, paina sen jälkeen
   toista näppäinyhdistelmää.
2. Valitse komento kohdasta ”Komento”.
3. Napsauta ”Määritä”.
4. Jos näppäimet on jo määritetty toiselle komennolle, vahvista ”Korvataanko pikanäppäin?” valitsemalla ”Korvaa”.

”Tyhjennä yhdistelmä”-painike tyhjentää ”Yhdistelmä”-kentän.

## Rivien painikkeet

| Painike | Toiminta |
|---|---|
| ”Valitse tämä komento pikanäppäimen määrittämistä varten” | Siirtää komennon ”Komento”-kenttään |
| ”Poista tämä pikanäppäin” | Poistaa tämän pikanäppäimen komennolta |
| ”Korvaa tämän komennon pikanäppäimet sen oletuspikanäppäimellä” | Palauttaa oletuspikanäppäimen |

Muutokset tulevat voimaan käynnistämättä StereoSatia uudelleen.

## Erikoisnäppäimet

- F1 on ohjeen avaavan `help`-komennon oletuspikanäppäin. `help`-komennolle voi määrittää toisen pikanäppäimen tai poistaa sen pikanäppäimen.
- Esc ilman Ctrl- tai Alt-näppäintä ei voi olla pikanäppäimen toinen vaihe, koska se peruuttaa toisen vaiheen odotuksen.
- Kaksivaiheisen pikanäppäimen ensimmäinen vaihe ei voi samalla olla yksivaiheinen pikanäppäin.
- Valintanauha käyttää joitakin näppäimiä ilman Ctrl- tai Alt-näppäintä näppäimistöllä liikkumiseen. Jos ne
  määritetään pikanäppäimiksi, valintanauha ei enää vastaanota niitä.

Pikanäppäimet eivät toimi tekstikenttään kirjoitettaessa tai valintaikkunan tai valikon ollessa avoinna.
`help`-komennon pikanäppäin toimii myös näissä tilanteissa, jos se on toimintonäppäin (F1-F24) tai Ctrl- tai
Alt-yhdistelmä, jota ei käytetä tekstin muokkaamiseen. Tekstin muokkaamiseen käytetyt yhdistelmät, kuten Ctrl+C, eivät toimi.
