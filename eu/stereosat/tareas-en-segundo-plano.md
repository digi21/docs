# Atzeko planoko zereginak
<!-- id: stereosat.panel.background-tasks -->
<!-- origen: 74d47b9eb450f49b06c77857d9204cb3db94093f -->

Irudiaren azpiko «Atzeko planoko zereginak» panelak StereoSat-ek programa erabiltzen jarraitzen duzun
bitartean exekutatzen dituen lan luzeak erakusten ditu:

- JPEG 2000 irudiak eta DIMAP produktuak (satelite-irudiak banatzeko formatua) COG formatura
  (Cloud Optimized GeoTIFF) bihurtzea;
- EGM2008 geoidearen sareta deskargatzea (altuera elipsoidalen eta geoidearen gaineko altueren arteko
  aldea);
- luzapenen kalkuluak: GED (gainazalen eredu digitala), puntu-hodeia eta ortoargazkia.

![«Atzeko planoko zereginak» panela, amaitutako zeregin batekin, errorea duen batekin eta abian dagoen beste batekin](../images/stereosat-tareas.png)

Zereginik ez badago, panelak «Ez dago atzeko planoko zereginik» erakusten du. Panelak arreta eskatzen du
zeregin bat hasten denean.

## Lerro baten elementuak

Zeregin bakoitzak izen bat, egoera bat, aurrerapen-barra bat eta botoi bat ditu.

| Egoera | Esanahia |
|---|---|
| Uneko fasearen testua, adibidez «COGa idazten» | Zereginak abian jarraitzen du |
| «Bertan behera uzten…» | Bertan behera uzteko botoia sakatu duzu |
| «Zeregina amaituta» | Zeregina errorerik gabe amaitu da |
| «Bertan behera utzita» | Zeregina bertan behera utzi da |
| «Errorea: …» | Zereginak huts egin du; testuak arrazoia adierazten du |

## Utzi bertan behera edo kendu zeregin bat

1. Sakatu abian dagoen zeregin baten «Utzi» botoia gelditzeko. StereoSat-ek aldi baterako fitxategiak
   ezabatzen ditu.
2. Sakatu amaitutako zeregin baten «Kendu» botoia haren lerroa kentzeko.
3. Sakatu «Kendu amaitutako zereginak» abian ez dauden lerro guztiak kentzeko.

StereoSat-ek ez du lerrorik automatikoki kentzen. Zeregina helmugako fitxategiak idazten ari den bitartean jasotako
bertan behera uzteko eskaerak baliteke idazketa ez etetea; kasu horretan, zeregina amaitu egiten da eta
helmugako fitxategiak idazten ditu.

## Itxi StereoSat zereginak abian daudela

StereoSat-ek «StereoSat itxi?» koadroa erakusten du, abian dauden zereginen kopuruarekin.

1. Sakatu «Ez itxi StereoSat» lanean jarraitzeko. Aukera lehenetsia da.
2. Sakatu «Utzi zereginak eta itxi» gelditzeko. StereoSat-ek 30 segundoz itxaroten du gehienez amaitu
   arte, eta «Atzeko planoko zereginak bertan behera uzten StereoSat itxi aurretik…» erakusten du.
