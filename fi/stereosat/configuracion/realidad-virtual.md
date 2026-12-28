# Virtuaalitodellisuus
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 60665b3851d25e215210bf7b1a94d76c97ac4ae3 -->

”Virtuaalitodellisuus”-osiossa säädetään ikkunaa, jonka [”VR-ikkuna”](../pestana-inicio/vision-estereoscopica.md)-komento
näyttää virtuaalilaseissa (VR, virtuaalitodellisuus). Ikkuna on tasainen ja pysyy paikallaan huoneessa.

| Asetus | Arvoalue | Oletus | Vaikutus |
|---|---|---|---|
| ”Ikkunan leveys (m)” | 0,3-3 metriä, raja-arvot mukaan lukien | 1 | Ikkunan leveys; korkeus on 9/16 leveydestä |
| ”Etäisyys (m)” | 0,5-5 metriä, raja-arvot mukaan lukien | 1,2 | Pään etäisyys ikkunan keskipisteestä, kun ikkuna keskitetään |
| ”Läpikatselu” | Käytössä tai pois käytöstä | Käytössä | Näyttää huoneen ikkunan ympärillä |

”Läpikatselu” (todellisen ympäristön näkeminen lasien läpi) toimii, jos lasit ja niiden OpenXR-ajoympäristö
tukevat sitä. OpenXR on Khronosin virtuaalitodellisuusstandardi. Jos viimeksi käytetyt lasit eivät tue
läpikatselua, siitä kerrotaan asetuksen kuvauksessa. Link-yhteydellä liitetyt Meta Quest -virtuaalilasit eivät
tarjoa läpikatselua StereoSatille.

Muutokset tulevat voimaan myös käynnissä olevassa istunnossa. Siirrä ikkuna uudelleen pään eteen komennolla
”Keskitä VR-ikkuna uudelleen”.
