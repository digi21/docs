# Ryhmä ”Zoomaus”
<!-- id: stereosat.group.zoom -->
<!-- origen: 131746915b510d1810c54ffe76d243166e4c7b2c -->

Välilehden ”Aloitus” ryhmä ”Zoomaus” muuttaa kuvan mittakaavaa. Kaikki neljä painiketta edellyttävät, että
kuva tai kuvapari on avoinna. Näkymä vaihtuu animoidusti.

| Painike | Pikanäppäin | Toiminto |
|---|---|---|
| ”Lähennä” | Page Down | Kertoo mittakaavan luvulla 2 |
| ”Loitonna” | Page Up | Kertoo mittakaavan luvulla 0,5 |
| ”Näytä koko kuva” | F3 | Sovittaa näkymän ikkunaan |
| ”Zoomaus 1x1” | F4 | Näyttää yhden kuvan pikselin yhden näytön pikselin alueella |

Jos pidät Page Down- tai Page Up -näppäintä painettuna, zoomaus toistuu.

## Zoomauksen keskipiste

- Kuvaparissa zoomaus pitää kummankin silmän näkymän keskipisteen eli merkin paikan kiinteänä.
- Yksittäisessä kuvassa zoomaus pitää osoittimen sijainnin kiinteänä. Jos hiiri on kaapattu tai
  osoitin on kuvan ulkopuolella, kuva-alueen keskipiste pysyy kiinteänä.

## Näytä koko kuva

Yksittäisen kuvan kohdalla ”Näytä koko kuva” keskittää kuvan ja valitsee suurimman mittakaavan, jolla kuva mahtuu
kokonaan ikkunaan. Kuvaparin kohdalla
toiminto sovittaa vasemman kuvan kattaman alueen ikkunaan ja siirtää kohdistimen sen keskelle mallin alkupisteen
korkeudelle (rationaalisten polynomien kertoimien eli RPC-kertoimien viitekorkeudelle). Se säilyttää
pystyparallaksin korjauksen.

## Zoomaus 1x1

Kuvaparin kohdalla ”Zoomaus 1x1” laskee mittakaavan vasemmasta kuvasta kohdistimen sijainnissa. Käytä sitä, kun haluat nähdä
pikselit suurentamatta tai pienentämättä niitä.

## Zoomaus hiirellä

Hiiren rulla muuttaa zoomausta: jokainen pykälä kertoo tai jakaa mittakaavan luvulla 2. Kun kuvapari on avoinna ja käytössä on
XYZ-hiiri, zoomausta muutetaan vaihtonäppäimellä + rullalla (katso [”Hiiret”](../configuracion/ratones.md)). Kaksoisnapsautus
sovittaa näkymän ikkunaan. Katso [Ryhmä ”Hiiri”](raton.md).
