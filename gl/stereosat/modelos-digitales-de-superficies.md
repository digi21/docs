# Modelos dixitais de superficies
<!-- id: stereosat.dsm -->
<!-- origen: 6d509edf1d0f8e3e4dad13b52ec2f05184eec020 -->

Un modelo dixital de superficies (MDS; en inglés, DSM) é unha grella que garda a altura do terreo e do
que hai sobre el (edificios, árbores). StereoSat usa os MDS cargados para colocar o cursor á altura
correcta e as extensións úsanos para calcular ortofotos. StereoSat non debuxa os MDS.

## Requisitos do ficheiro

- Un ficheiro TIFF local cunha soa banda de números de coma flotante de 32 bits.
- Xeorreferencia GeoTIFF (a posición da grella no terreo) co norte arriba e sen xiro.
- Un sistema de referencia de coordenadas proxectado con código EPSG (o rexistro de sistemas de
  coordenadas da Asociación Internacional de Produtores de Petróleo e Gas (IOGP)).
- Alturas elipsoidais (medidas sobre o elipsoide, como as dos coeficientes polinómicos racionais,
  RPC) ou alturas EGM2008 (referidas ao xeoide do modelo gravitatorio terrestre de 2008, código
  EPSG 3855).

## Cargar un MDS

1. Preme «Engadir imaxes…» no [panel «Capas»](panel-capas.md).
2. Selecciona o ficheiro do MDS. Podes seleccionar á vez imaxes e MDS.

O MDS aparece debaixo das imaxes. Para quitalo, preme o botón «×» da súa fila.

## Usar o MDS con «Proxectar Z»

1. Abre unha parella.
2. Preme [«Proxectar Z»](pestana-inicio/raton.md).

O cursor toma a altura do primeiro MDS da lista que ten altura na súa posición, interpolada entre as
4 celas veciñas. Onde ningún MDS ten altura, StereoSat calcula a altura por correlación das dúas
imaxes. StereoSat escribe «(MDS)» ou «(correlación)» detrás da altura que mostra sobre a imaxe.

## MDS con alturas EGM2008

Para usar alturas EGM2008 necesítase a malla do xeoide (933 MB), que contén a diferenza entre as
alturas elipsoidais e as EGM2008. Se cargas un MDS EGM2008 sen tela, StereoSat mostra o cadro
«Malla do xeoide EGM2008 non descargada»:

1. Preme «Si» para descargar a malla en segundo plano, ou «Non» para descargala máis tarde na sección
   [«Xeoide»](configuracion/geoide.md) da configuración.

Sen a malla, a fila do MDS remata en «· EGM2008 (malla non descargada)» e «Proxectar Z» non usa ese MDS.

## Erros de carga

O cadro «Non se puido cargar o MDS» indica o motivo:

| Motivo da mensaxe | Causa |
|---|---|
| «non se pode abrir como TIFF» | O ficheiro non se pode ler |
| «non é un MDS admitido» | Non ten unha soa banda de coma flotante de 32 bits |
| «non ten xeorreferenciación GeoTIFF» | O ficheiro non indica onde está a grella |
| «a grella debe ter o norte arriba, sen xiro» | A grella está xirada |
| «debe ser proxectado» ou «non ten código EPSG» | O sistema de coordenadas non está admitido |
| «ten un sistema de referencia de coordenadas vertical» | O sistema vertical non é EGM2008 |
| «Non se pode crear o sistema de referencia de coordenadas EPSG» | StereoSat non coñece ese código |

## Crear un MDS

A extensión [MDS e nube densa](extensiones/mds-y-nube-densa.md) calcula o MDS dunha parella. Se está
activada a opción «Cargar o MDS ao rematar o cálculo», StereoSat cárgao no panel «Capas».
