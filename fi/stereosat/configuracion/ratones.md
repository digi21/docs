# Hiiret
<!-- id: stereosat.config.ratones -->
<!-- origen: 06e963511c64ffbb2cdd23fe09c2abbc2bf5697a -->

”Hiiret”-osiossa määritetään toiminto jokaiselle liitetylle hiirelle tai pallohiirelle. Toinen laite voi
säätää kohdistimen eli keskellä olevan mittausmerkin osoittaman maastopisteen korkeutta samalla, kun
ensisijainen laite siirtää kuvaa. Yhtä hiirtä käytettäessä ”XYZ-hiiri”-toiminto muuttaa korkeutta hiiren rullalla.
Toiminto on käytössä, kun [”Siirrä kuvaa hiirellä”](../pestana-inicio/raton.md) on käytössä;
XYZ-hiiren rulla muuttaa korkeutta myös ilman tätä tilaa.

## Toiminnon määrittäminen

1. Valitse laite kohdasta ”Hiiri”.
2. Valitse sen toiminto kohdasta ”Toiminto”.

| Toiminto | Laitteen toiminta |
|---|---|
| ”XY-hiiri: siirtää kohdistinta” (oletus) | Siirtää kuvaa; rulla muuttaa zoomausta |
| ”XYZ-hiiri: siirtää kohdistinta, ja rulla muuttaa sen korkeutta” | Siirtää kuvaa; rulla nostaa ja laskee kohdistinta |
| ”Z-hiiri: vaakaliike muuttaa kohdistimen korkeutta” | Vaakaliike nostaa ja laskee kohdistinta |
| ”Z-hiiri: pystyliike muuttaa kohdistimen korkeutta” | Pystyliike nostaa ja laskee kohdistinta |

Z-hiiri ei siirrä kuvaa. Laite, jota ei ole liitetty, näkyy merkinnällä ”(ei liitetty)”.

## Zoomauksen muuttaminen XYZ-hiirellä

Kun ”XYZ-hiiri” valitaan, ”Toiminto”-kohdan alla oleva ilmoitus muistuttaa, ettei rulla enää muuta zoomausta.
Muuta zoomausta näin:

- Napsauta ”Lähennä” tai ”Loitonna” ryhmässä [”Zoomaus”](../pestana-inicio/zoom.md).
- Lähennä painamalla Page Down tai loitonna painamalla Page Up. Näitä näppäimiä voi muuttaa kohdassa
  [”Pikanäppäimet”](atajos.md); ilmoitus näyttää määritetyt näppäimet.
- Pidä Vaihto painettuna ja pyöritä rullaa.

## Korkeusaskelia laskentayksikköä kohti

”Korkeusaskelia laskentayksikköä kohti” on käytettävissä Z-hiirelle. Se määrittää askelina, kuinka paljon
korkeus muuttuu kutakin hiiren anturin laskentayksikköä eli laitteen lähettämää liikeyksikköä kohti. Yksi askel
vastaa rullan yhden pykälän aiheuttamaa korkeuden muutosta. Sallittu arvo on -100-100, raja-arvot mukaan lukien;
oletusarvo on 1. Negatiivinen arvo kääntää suunnan.

## Hiiren rulla

| Tilanne | Rulla | Vaihto + rulla |
|---|---|---|
| XY-hiiri, stereokuvapari avoinna | Zoomaus | Kohdistimen korkeus |
| XYZ-hiiri tai Z-hiiri, stereokuvapari avoinna | Kohdistimen korkeus | Zoomaus |
| Ei avointa stereokuvaparia | Zoomaus | Zoomaus |

Kun stereokuvapari on avoinna eikä hiirtä ole kaapattu, StereoSat ei erota, minkä hiiren rullaa pyöritetään: jos jokin liitetyistä hiiristä on XYZ-hiiri, minkä tahansa hiiren rulla muuttaa kohdistimen korkeutta.

Korkeuden muutos kerrotaan [”Nopeusasetukset”](../pestana-inicio/raton.md)-kohdan ”Z-nopeus”-kertoimella.

## Näytä hiiren kaappausviesti

”Näytä hiiren kaappausviesti” on oletusarvoisesti käytössä. Se näyttää kuvan päällä ohjeen kaappauksen
lopettamiseen ja hiiren vapauttamiseen tilapäisesti Ctrl-näppäimellä.
