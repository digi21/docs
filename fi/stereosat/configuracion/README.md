# Asetukset
<!-- id: stereosat.config -->
<!-- origen: cabf59ab4fde6b7d166c65ea5c829da176cd7736 -->

”Asetukset”-ikkuna kokoaa yhteen StereoSatin asetukset. Muutokset tulevat voimaan heti ja tallentuvat;
niitä ei tarvitse vahvistaa painikkeella.

## Ikkunan avaaminen

1. Paina otsikkorivin ”Asetukset”-painiketta, jossa on hammasrattaan kuva.

Ikkunan voi avata myös suorittamalla komennon ”Asetukset…” (`settings`)
[komentoruudusta](../cuadro-de-comandos.md). Ikkuna avautuu ensimmäiseen osioon.

![Asetusikkuna, jossa on osioiden valikko ja osio ”Stereoskopia”](../../images/stereosat-configuracion.png)

## Osiot

| Osio | Sisältö |
|---|---|
| [”Stereoskopia”](estereoscopia.md) | Kahden kuvan asettelu ja pohjoisen pitäminen yläpuoliskossa |
| [”Koordinaatit”](coordenadas.md) | Kuvan päällä näytettävät koordinaatit |
| [”Virtuaalitodellisuus”](realidad-virtual.md) | Virtuaalitodellisuusikkunan koko ja etäisyys |
| [”Lasit rinnakkaiskuville”](gafas-lado-a-lado.md) | Stereolasien näyttö ja asettelu |
| [”Hiiret”](ratones.md) | Kunkin hiiren toiminto ja kaappausviesti |
| [”Pikanäppäimet”](atajos.md) | Kunkin komennon pikanäppäin |
| [”Geoidi”](geoide.md) | EGM2008-geoidihilan lataaminen (ellipsoidisten korkeuksien ja geoidista mitattujen korkeuksien erotus) |
| [”Lisenssit”](licencias.md) | Tietokoneen rekisteröinti ja laajennusten lisenssit |
| [”Tietoja”](acerca-de.md) | Versio, tuki ja kolmansien osapuolten lisenssit |

Asetukset tallennetaan tiedostoon `%APPDATA%\StereoSat\StereoSat.WinUI.configuracion.json`. Jos tiedosto
poistetaan StereoSatin ollessa suljettuna, ohjelma käynnistyy oletusasetuksilla.
