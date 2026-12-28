# «Sagua» taldea
<!-- id: stereosat.group.mouse -->
<!-- origen: f0f6af13eefda2c44b5df6adbdd51c788dff276b -->

«Hasiera» fitxako «Sagua» taldeak irudia nola mugitzen duzun eta kurtsorearen altuera kontrolatzen ditu.
Kurtsorea irudiaren eremuaren erdiko marka finkoak adierazten duen lurreko puntua da.

## Irudia saguarekin mugitzea

Modu honek sagua harrapatzen du: erakuslea desagertzen da eta saguaren mugimenduak irudia mugitzen du.
Teklatuko lasterbidea zuriune-barra da.

1. Sakatu «Mugitu irudia saguarekin» edo zuriune-barra.
2. Mugitu sagua. Marka irudiaren gainean mugitzen da, saguaren noranzkoan.
3. Sakatu zuriune-barra edo Esc saguaren harrapaketa desaktibatzeko.

| Ekintza sagua harrapatuta dagoela | Emaitza |
|---|---|
| Gurpila biratzea | Zooma aldatzen du; bikote batekin eta XYZ sagu batekin, kurtsorearen altuera |
| Maius + gurpila, bikote batekin | Kurtsorearen altuera aldatzen du; XYZ sagu batekin, zooma |
| Ctrl sakatuta edukitzea | Sagua aldi baterako askatzen du |
| Ezkerreko botoia, luzapen bat puntu bat eskatzen ari den bitartean | Puntua kurtsorearen kokapenean neurtzen du |

Modua aktibatuta dagoen bitartean, StereoSat-ek mezu hau erakusten du irudiaren gainean: «Saguaren
harrapaketa aktibatuta. Sakatu … edo Esc saguaren harrapaketa desaktibatzeko. Eduki Ctrl sakatuta sagua
aldi baterako askatzeko.», etenpuntuen ordez lasterbidea jarrita. Mezua ezkuta dezakezu
[«Saguak»](../configuracion/ratones.md) atalean. Atal horretan aukeratzen duzu, halaber, gurpilak altuera
aldatzea («XYZ sagua»), edo funtzio hori bigarren sagu edo trackball bati esleitzen diozu.

Sagua harrapatu gabe, irudia ezkerreko edo erdiko botoiarekin arrasta dezakezu, zooma gurpilarekin aldatu,
altuera Maius + gurpilarekin aldatu (bikote batekin) eta ikuspegia klik bikoitzarekin egokitu. XYZ sagu
batekin eta bikote batekin, gurpilak altuera aldatzen du, eta Maius + gurpilak, zooma.

## Abiadura-doikuntzak

«Abiadura-doikuntzak» botoiak bi graduatzaile irekitzen ditu; bakoitzak 0,1 eta 10 arteko faktorea du,
bi muturrak barne. 1 faktoreak ez du abiadura aldatzen.

| Kontrola | Zer biderkatzen duen |
|---|---|
| «XY abiadura» | Irudiaren desplazamendua sagua harrapatuta dagoenean |
| «Z abiadura» | Kurtsorearen altuera-aldaketa gurpilarekin, Z saguekin eta Maius + gurpilarekin |

1. Mugitu graduatzailea nahi duzun faktorera. Panelak balioa erakusten du, adibidez ×1,00.
2. Sakatu «Berrezarri» bi faktoreak 1 baliora itzultzeko.

StereoSat-ek bi faktoreak gordetzen ditu. Ez dute aldatzen erakuslearekin arrastatzea, zooma edo komandoak.

## Z proiektatzea

«Proiektatu Z» txandakatzeko botoia da. Bikote bat irekita dagoenean gaituta dago, eta StereoSat abiarazten
den bakoitzean desaktibatuta dago. Ez du lasterbide lehenetsirik.

1. Sakatu «Proiektatu Z».
2. Mugitu irudia. Kurtsorearen altuera kokapen bakoitzean eguneratzen da.

StereoSat-ek kokapen horretan altuera duen kargatutako lehen gainazalen eredu digitalaren altuera hartzen
du (GED, altueren sareta bat). Ezeinek ez badu, korrelazioaren bidez kalkulatzen du altuera, hau da,
bi irudietan xehetasun berak bilatuz. StereoSat-ek «(GED)» edo «(korrelazioa)» gehitzen dio irudiaren gainean erakusten duen altuerari.

- GED batek edo korrelazioak altuera ematen duten tokietan, gurpilak eta Z saguek ez dute altuera aldatzen.
- Kalkulatu ezin den tokietan, kurtsoreak aurreko altuerari eusten dio.
- Korrelazioaren bidezko altuera gutxi gorabeherakoa izan daiteke puntuaren kalkulua amaitu arte.
- EGM2008 altuerak dituen GED batek (2008ko grabitazio-ereduaren geoideari dagozkionak) geoidearen sareta
  behar du (ikusi [«Geoidea»](../configuracion/geoide.md)).
