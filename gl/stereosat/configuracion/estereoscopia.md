# Estereoscopía
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

A sección «Estereoscopía» escolle como debuxa a xanela principal as dúas imaxes dunha parella (unha parella son dúas
imaxes do mesmo terreo, unha para cada ollo).

## Disposición

Escolle unha opción en «Disposición».

| Opción | Como se debuxan as imaxes |
|---|---|
| «Monoscópica» (por defecto) | Unha soa imaxe en toda a zona da imaxe |
| «Dividido horizontal» | A do ollo esquerdo na metade esquerda e a do dereito na metade dereita, comprimidas horizontalmente á metade |
| «Estereoscopio» | A do ollo esquerdo na metade esquerda e a do dereito na metade dereita, sen compresión |
| «Dividido vertical» | A do ollo esquerdo na franxa inferior e a do dereito na franxa superior |
| «Anaglifo» | As dúas en toda a zona da imaxe, cada unha nas súas canles de cor; vese con lentes anaglifo vermello e cian |
| «Quad-buffer» | As dúas en toda a zona da imaxe, con todas as súas cores; a tarxeta gráfica envía cada imaxe ao seu ollo nun monitor 3D |

A disposición aplícase no momento e é a disposición coa que arranca StereoSat. Mentres a xanela
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (lentes lado a lado) está aberta, a xanela
principal mostra unha soa imaxe.

## Quad-buffer

Con «Quad-buffer», a tarxeta gráfica envía ao monitor 3D unha imaxe para cada ollo, sen comprimilas
nin cambiar as súas cores. Necesitas unha tarxeta gráfica, un controlador e un monitor compatibles
co modo de pantalla 3D de Windows, e os lentes do monitor.

1. Abre a Configuración de Windows e entra en «Sistema» > «Pantalla».
2. Activa o modo de pantalla 3D (3D display mode). Se a opción non aparece, a tarxeta gráfica, o controlador
   ou o monitor non son compatibles co modo de pantalla 3D de Windows.
3. En StereoSat, escolle «Quad-buffer» en «Disposición».

Se desactivas o modo de pantalla 3D, StereoSat mostra unha soa imaxe e a sección «Estereoscopía» indica o
motivo. Cando activas de novo o modo de pantalla 3D, StereoSat volve ao estéreo sen reiniciarse.

## Norte na metade superior

Ao formar unha parella, StereoSat xira as imaxes para que o desprazamento entre as dúas vistas dun mesmo
punto, que produce o relevo, sexa horizontal na pantalla. Ese xiro pode deixar o norte do terreo na metade inferior.

Se activas «Norte na metade superior» e o norte queda abaixo, StereoSat xira as dúas imaxes 180° e cambia cal ve cada ollo, de xeito que o
relevo segue sendo correcto. A opción está desactivada por defecto. O comando «Norte na metade
superior» (`north_in_upper_half`) actívaa e desactívaa desde o [cadro de
comandos](../cuadro-de-comandos.md).
