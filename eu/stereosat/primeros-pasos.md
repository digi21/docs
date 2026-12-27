# Lehen urratsak
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Orri honek oinarrizko urratsak azaltzen ditu: adibideko eredu bat ireki, estereoan ikusi, bertan mugitu eta
lurraren altuera irakurri. Bikote estereoskopikoa, eredu ere deitua, lur-eremu berari posizio
desberdinetatik hartutako bi irudik osatzen dute.

## Adibideko eredua irekitzea

Adibideko eredua Interneten dago; beraz, konexioa behar duzu.

1. Abiarazi StereoSat.
2. Sakatu «Geruzak» paneleko «Gehitu URL batetik…» botoia, hodeiaren ikonoa duena. Panela ezkerreko
   ertzean ezkutatuta badago, sakatu lehenik haren «Geruzak» fitxa.
3. Egiaztatu «Ireki URL batetik» koadroan adibidearen esteka idatzita dagoela eta «Ezkerreko irudia»
   eta «Eskuineko irudia» zerrendetan irudiak agertzen direla. Oraindik irudirik ikusten ez bada, StereoSat-ek
   `WV3_2015-12-18_A.tif` hautatzen du ezkerrean eta `WV3_2015-12-18_B.tif` eskuinean.
4. Sakatu «Ireki».

Ereduak San Fernando (Argentina) erakusten du WorldView-3 irudiekin. Irudiak IARPA MVS3DM datu-multzokoak
dira, DigitalGlobe-ren adeitasunez eskainiak. Irudi bakoitzak 8 banda ditu, horietako bi infragorri hurbilekoak.
StereoSat-ek erakusten dituen irudien zatiak baino ez ditu deskargatzen.

![«Ireki URL batetik» koadroa, adibideko ereduaren estekarekin eta hautatutako bi irudiekin](../images/stereosat-primeros-pasos-url.png)

Zure irudiak irekitzeko, ikusi [Irudiak irekitzea](abrir-imagenes.md).

## Antolamendu estereoskopikoa aukeratzea

StereoSat instalatzean, antolamendua «Monoskopikoa» da, eta irudi bakarra erakusten du.

1. Sakatu «Ezarpenak» botoia (titulu-barrako engranajea).
2. Hautatu [«Estereoskopia»](configuracion/estereoscopia.md) atala.
3. «Antolamendua» aukeran, aukeratu zure ekipoari dagokion aukera. Anaglifoetarako betaurreko gorri eta
   zianak badituzu, aukeratu «Anaglifoa». Windowsen 3D pantaila-moduarekin bateragarria den 3D monitorea
   baduzu, aukeratu [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

StereoSat-ek berehala aplikatzen du aldaketa. Anaglifoak bi ikuspegiak kolore desberdinetan biltzen ditu
irudi bakarrean, eta betaurrekoek begi bakoitzari dagokiona helarazten diote.

## Irudia saguarekin mugitzea

1. Sakatu zuriune-barra edo «Sagua» taldeko «Mugitu irudia saguarekin» botoia.
2. Mugitu sagua. Erdiko marka irudiaren gainean mugitzen da, saguaren noranzkoan.
3. Biratu gurpila zooma aldatzeko. Bikote batekin, eduki Maius sakatuta eta biratu gurpila kurtsorearen
   altuera igotzeko edo jaisteko. Nahiago baduzu gurpilak bakarrik altuera aldatzea, aukeratu «XYZ sagua»
   ezarpenetako [«Saguak»](configuracion/ratones.md) atalean.
4. Sakatu zuriune-barra edo Esc saguaren harrapaketa desaktibatzeko.

Ctrl sakatuta duzun bitartean, sagua aldi baterako libre geratzen da.

Modu hori aktibatu gabe ere, irudia arrasta dezakezu ezkerreko edo erdiko botoiarekin, gurpila biratu
zooma aldatzeko eta klik bikoitza egin irudia leihora egokitzeko.

## Z proiektatzea

Bikote batekin, kurtsorea lurreko puntu bat da: kokapen horizontala eta altuera ditu. Altuera zuzena da
marka erliebean ikusten den lurraren gainean bermatuta ikusten denean.

1. Sakatu «Sagua» taldeko «Proiektatu Z» botoia.
2. Mugitu irudia. StereoSat-ek automatikoki kokatzen du kurtsorea lurraren gainean, gainazalen eredu digital
   baten altuerarekin (GED, altueren sareta bat), edo, kargatutako GED batek ere kurtsorearen kokapenean
   altuerarik ematen ez badu, bi irudien korrelazioaren bidez kalkulatzen duen altuerarekin; hau da,
   bietan xehetasun berak bilatuz.
3. Irakurri altuera irudiaren beheko ezkerreko izkinako testuan.

## Zooma aldatzea

Erabili «Zooma» taldeko «Handitu», «Txikitu», «Zoom hedadura» eta «Zoom 1x1» botoiak,
[«Zooma» taldea](pestana-inicio/zoom.md) orrian azalduta daudenak.

## Tutoriala berriro ikustea

StereoSat-ek tutorial bat erakusten du lehen aldiz abiaraztean. Urrats bakoitzak ekintza bat eskatzen dizu,
adibidez botoi bat sakatzea, eta hura egitean aurrera egiten du. «Saltatu urrats hau» aukerak hurrengo urratsera
eramaten zaitu, eta «Irten tutorialetik» aukerak itxi egiten du. Amaitzen baduzu edo bertatik irteten bazara,
StereoSat-ek ez du berriro automatikoki erakusten. Berriro ikusteko, sakatu titulu-barrako galdera-ikurra
duen «Erakutsi tutoriala» botoia. «Erakutsi tutoriala» komandoa ere exekuta dezakezu
[komando-koadrotik](cuadro-de-comandos.md).
