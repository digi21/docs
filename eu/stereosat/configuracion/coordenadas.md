# Koordenatuak
<!-- id: stereosat.config.coordenadas -->
<!-- origen: 2ed8ff3a50070a8287d4d76169dc485029eb4b7c -->

«Koordenatuak» atalak StereoSat-ek kurtsorearen zer koordenatu erakusten dituen aukeratzen du, irudiaren
gainean, behean ezkerrean. Kurtsorea erdiko markak adierazten duen lurzoruko puntua da. Koordenatuak bikote
bat irekita dagoenean soilik erakusten dira.

![Kurtsorearen UTM koordenatuak eta altuera elipsoidala irudiaren gainean](../../images/stereosat-coordenadas.jpg)

## Koordenatu horizontalak

1. Aukeratu aukera bat «Koordenatu horizontalak» eremuan.

| Aukera | Zer erakusten duen |
|---|---|
| «Bat ere ez» | Ezer ez |
| «Geografikoak (WGS 84)» | Longitudea eta latitudea gradutan, 7 hamartarrekin, 1984ko munduko sistema geodesikoan |
| «UTM» (lehenespenez) | Ekialdea eta iparraldea metrotan, 3 hamartarrekin, eta Universal Transversa de Mercator proiekzioaren sistemaren izena |
| «0 mailako pixela» | Irudi bakoitzeko errenkada eta zutabea bereizmen osoan, 1 hamartarrekin |

## Altuera

1. Aukeratu aukera bat «Altuera» eremuan.

| Aukera | Zer erakusten duen |
|---|---|
| «Bat ere ez» | Ezer ez |
| «Elipsoidala» (lehenespenez) | WGS 84 elipsoidearen gaineko altuera metrotan, 3 hamartarrekin |
| «Ortometrikoa (EGM2008)» | EGM2008 geoidearen gaineko altuera metrotan (2008ko Lurraren grabitate-eredua), 3 hamartarrekin |

Altuera ortometrikoak [geoidearen](geoide.md) sareta behar du. Hura gabe, StereoSat-ek «EGM2008 sareta
deskargatu gabe (ikus Ezarpenak… → Geoidea)» erakusten du.

[«Proiektatu Z»](../pestana-inicio/raton.md) aktibatuta dagoela, altuerak «(GED)» du amaieran gainazalen
eredu digital batek ematen badu, edo «(korrelazioa)» StereoSat-ek bi irudiak alderatuz kalkulatzen badu.
Kalkulatu ezin den balio bat «—» gisa erakusten da.
