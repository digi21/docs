# Koordinaatit
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

”Koordinaatit”-osiossa valitaan, mitkä kohdistimen koordinaatit StereoSat näyttää kuvan päällä vasemmassa
alakulmassa. Kohdistin on keskimerkin osoittama maastopiste. Koordinaatit näkyvät vain, kun stereokuvapari on
avoinna.

![Kohdistimen UTM-koordinaatit ja ellipsoidinen korkeus kuvan päällä](../../images/stereosat-coordenadas.jpg)

## Vaakakoordinaatit

1. Valitse vaihtoehto kohdasta ”Vaakakoordinaatit”.

| Vaihtoehto | Näyttää |
|---|---|
| ”Ei mitään” | Ei mitään |
| ”Maantieteelliset koordinaatit (WGS 84)” | Pituusasteen ja leveysasteen asteina 7 desimaalin tarkkuudella vuoden 1984 maailmanlaajuisessa geodeettisessa järjestelmässä |
| ”UTM” (oletus) | Itä- ja pohjoiskoordinaatin metreinä 3 desimaalin tarkkuudella sekä Universal Transverse Mercator -projektion järjestelmän nimen |
| ”Tason 0 pikseli” | Rivin ja sarakkeen kummassakin kuvassa täydellä tarkkuudella, 1 desimaalin tarkkuudella |

## Korkeus

1. Valitse vaihtoehto kohdasta ”Korkeus”.

| Vaihtoehto | Näyttää |
|---|---|
| ”Ei mitään” | Ei mitään |
| ”Ellipsoidinen” (oletus) | Korkeuden metreinä WGS 84 -ellipsoidista 3 desimaalin tarkkuudella |
| ”Ortometrinen (EGM2008)” | Korkeuden metreinä EGM2008-geoidista (vuoden 2008 Maan painovoimamalli) 3 desimaalin tarkkuudella |

Ortometrinen korkeus edellyttää [geoidihilaa](geoide.md). Ilman geoidihilaa StereoSat näyttää ”EGM2008-hilaa ei ole
ladattu (katso Asetukset… → Geoidi)”.

Kun [”Projisoi Z”](../pestana-inicio/raton.md) on käytössä, korkeuden perässä näkyy ”(DSM)”, jos korkeus
saadaan digitaalisesta pintamallista, tai ”(kuvasovitus)”, jos StereoSat laskee sen vertaamalla kahta kuvaa.
Arvo, jota ei voi laskea, näytetään muodossa ”—”.
