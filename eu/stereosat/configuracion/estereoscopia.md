# Estereoskopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

«Estereoskopia» atalak leiho nagusiak bikote bateko bi irudiak nola marrazten dituen aukeratzen du
(bikote bat lurzoru beraren bi irudi dira, bana begi bakoitzerako).

## Antolamendua

Aukeratu aukera bat «Antolamendua» eremuan.

| Aukera | Irudiak nola marrazten diren |
|---|---|
| «Monoskopikoa» (lehenespenez) | Irudi bakarra irudi-eremu osoan |
| «Banaketa horizontala» | Ezkerreko begiarena ezkerreko erdian eta eskuinekoarena eskuineko erdian, horizontalki erdira konprimituak |
| «Estereoskopioa» | Ezkerreko begiarena ezkerreko erdian eta eskuinekoarena eskuineko erdian, konpresiorik gabe |
| «Banaketa bertikala» | Ezkerreko begiarena beheko zerrendan eta eskuinekoarena goiko zerrendan |
| «Anaglifoa» | Biak irudi-eremu osoan, bakoitza bere kolore-kanaletan; anaglifo-betaurreko gorri eta zianekin ikusten da |
| «Quad-buffer» | Biak irudi-eremu osoan, kolore guztiekin; txartel grafikoak irudi bakoitza dagokion begiari bidaltzen dio 3D monitore batean |

Antolamendua berehala aplikatzen da, eta StereoSat abiaraztean erabiltzen den antolamendua da.
[«SBS estereoa»](../pestana-inicio/vision-estereoscopica.md) leihoa (alboz alboko betaurrekoak) irekita
dagoen bitartean, leiho nagusiak irudi bakarra erakusten du.

## Quad-buffer

«Quad-buffer» erabiliz, txartel grafikoak begi bakoitzerako irudi bana bidaltzen dio 3D monitoreari,
irudiak konprimitu edo koloreak aldatu gabe. Windowsen 3D pantaila-moduarekin bateragarriak diren
txartel grafikoa, kontrolatzailea eta monitorea behar dituzu, baita monitorearen betaurrekoak ere.

1. Ireki Windowsen Ezarpenak eta joan «Sistema» > «Pantaila» atalera.
2. Aktibatu 3D pantaila-modua (3D display mode). Aukera agertzen ez bada, txartel grafikoa, kontrolatzailea
   edo monitorea ez da bateragarria Windowsen 3D pantaila-moduarekin.
3. StereoSat-en, aukeratu «Quad-buffer» «Antolamendua» eremuan.

3D pantaila-modua desaktibatzen baduzu, StereoSat-ek irudi bakarra erakusten du, eta «Estereoskopia» atalak
arrazoia adierazten du. 3D pantaila-modua berriro aktibatzen duzunean, StereoSat estereora itzultzen da,
berrabiarazi beharrik gabe.

## Iparraldea goiko erdian

Bikote bat osatzean, StereoSat-ek irudiak biratzen ditu, puntu beraren bi ikuspegien arteko desplazamendua,
erliebea sortzen duena, pantailan horizontala izan dadin. Biraketa horrek lurzoruaren iparraldea beheko erdian utz dezake.

«Iparraldea goiko erdian» aktibatzen baduzu eta iparraldea behean geratzen bada, StereoSat-ek bi irudiak 180° biratzen ditu eta begi bakoitzak ikusten duen irudia trukatzen du,
erliebeak zuzena izaten jarrai dezan. Aukera desgaituta dago lehenespenez. «Iparraldea goiko erdian»
(`north_in_upper_half`) komandoak aktibatu eta desaktibatu egiten du
[komando-koadrotik](../cuadro-de-comandos.md).
