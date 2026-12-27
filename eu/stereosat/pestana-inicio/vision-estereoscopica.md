# «Ikuspen estereoskopikoa» taldea
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

«Hasiera» fitxaren eskuinaldeko «Ikuspen estereoskopikoa» taldeak erdiko markaren, betaurreko
estereoskopikoen eta errealitate birtualeko leihoaren kontrolak biltzen ditu. Leiho nagusiko irudien antolamendua
[«Estereoskopia»](../configuracion/estereoscopia.md) atalean aukeratzen da.

## Marka flotatzailea

«Marka flotatzailea» begi bakoitzaren ikuspegiaren erdian dagoen marka da, bikote bat irekita dagoenean. Kurtsorearen posizioa
adierazten du. Botoiak panel bat irekitzen du.

1. Aukeratu «Forma» eremuan: «Gurutzea» (lehenespenez), «X», «Puntu txikia», «Puntu ertaina» edo «Puntu handia»
   (3, 5 eta 9 pixeleko diametroko zirkuluak).
2. Aukeratu kolorea «Kolorea» eremuan. Kolore lehenetsia horia da.
3. Sakatu «Berrezarri» gurutze horira itzultzeko.

StereoSat-ek forma eta kolorea gordetzen ditu.

## SBS estereoa

SBS (side-by-side, alboz albo) bi irudiak bata bestearen ondoan jasotzen dituzten betaurrekoen eta 3D
monitoreen formatua da. Windows-ek betaurrekoak bigarren monitore gisa detektatu behar ditu.

1. Konektatu betaurrekoak.
2. Sakatu «SBS estereoa». StereoSat-ek pantaila osoko leiho bat irekitzen du betaurrekoen monitorean,
   ezkerreko irudia ezkerreko erdian eta eskuinekoa eskuineko erdian dituela.
3. Sakatu berriro «SBS estereoa» leihoa ixteko.

Saguak eta teklatuak leiho nagusian eragiten dute. Botoiaren geziak bi aukera irekitzen ditu:

| Aukera | Eragina |
|---|---|
| «Full SBS (konpresio horizontalik gabe)» | Begi bakoitzaren irudiak leihoaren zabaleraren erdia hartzen du, konpresio horizontalik gabe |
| «Half SBS (%50eko eskala horizontala)» | Irudi bakoitza bere zabaleraren erdira konprimitu eta betaurrekoek zabaldu egiten dute |

Aukeratu betaurrekoetan konfiguratuta dagoena. Full SBS aukerarekin, monitorearen zabalerak altueraren
bikoitza izan behar du gutxienez; bestela, StereoSat-ek abisu bat erakusten du. Monitorea
[«Alboz alboko betaurrekoak»](../configuracion/gafas-lado-a-lado.md) atalean aukeratzen da.

| Mezua | Arrazoia |
|---|---|
| «Windows-ek monitore bakarra detektatzen du. …» | Betaurrekoak ez daude bigarren monitore gisa konektatuta |
| «Betaurrekoen monitorea deskonektatu egin da …» | Monitorea deskonektatu egin da, edo leihoa beste monitore batera pasatu da |

## VR leihoa

OpenXR exekuzio-ingurunea (Khronosen errealitate birtualerako estandarra) duten errealitate birtualeko (VR)
betaurrekoekin, «VR leihoa» aukerak gelan finko dagoen leiho lau batean erakusten du bikotea, erliebean
ikusteko. Adibidez, Link bidez ordenagailura konektatutako Meta Quest betaurrekoak erabil ditzakezu.

1. Konektatu errealitate birtualeko betaurrekoak eta ireki fabrikatzailearen softwarea. Meta Quest
   betaurrekoekin, abiarazi Link betaurrekoetan.
2. Sakatu «VR leihoa».
3. Erabili StereoSat saguarekin eta teklatuarekin leiho nagusian.
4. Sakatu berriro «VR leihoa» errealitate birtualeko saioa amaitzeko.

Botoiaren geziko «Birzentratu VR leihoa» aukerak, saioa abian dagoenean gaituta dagoenak, berriro jartzen du
leihoa zure buruaren aurrean. Tamaina, distantzia eta inguruko gela ikusteko aukera (passthrough)
[«Errealitate birtuala»](../configuracion/realidad-virtual.md) atalean doitzen dira. Errealitate birtualeko
leihoak eta alboz alboko betaurrekoen leihoak ez dute aldi berean funtzionatzen: bata irekitzeak bestea
ixten du.

| Mezua | Zer egin |
|---|---|
| «Ez dago OpenXR exekuzio-ingurunerik erabilgarri. …» | Instalatu betaurrekoen softwarea eta aktibatu haien OpenXR exekuzio-ingurunea |
| «OpenXR exekuzio-inguruneak ez du betaurrekorik aurkitzen. …» | Konektatu betaurrekoak eta egiaztatu haien softwareak detektatzen dituela |

## Botoirik gabeko komandoak

[Komando-koadrotik](../cuadro-de-comandos.md) edo laster-tekla batekin exekutatzen dituzu.

| Komandoa | Laster-tekla lehenetsia | Eragina |
|---|---|---|
| «Iparraldea goiko erdian» | Bat ere ez | 180°-ko biraketa aktibatu edo desaktibatzen du (ikus [«Estereoskopia»](../configuracion/estereoscopia.md)) |
| «Igo eskuineko irudia» | Maius + Page Up | Eskuineko begiaren irudia pantailako 1 pixel igotzen du |
| «Jaitsi eskuineko irudia» | Maius + Page Down | Eskuineko begiaren irudia pantailako 1 pixel jaisten du |

Azken biek paralaxi bertikala zuzentzen dute, hau da, bi irudiak erliebean bateratzea eragozten duen
desplazamendu bertikala. Bikote bat irekita egotea behar dute, eta tekla sakatuta mantentzean errepikatzen
dira. Zuzenketa ez da gordetzen.
