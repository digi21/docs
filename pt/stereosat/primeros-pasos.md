# Primeiros passos
<!-- id: stereosat.getting-started -->
<!-- origen: db3826447bd880e3247c2f125203eb395f09aa57 -->

Esta página explica os passos básicos: abrir um modelo de exemplo, vê-lo em estéreo, navegar nele e
ler a altura do terreno. Um par estereoscópico, também chamado modelo, é um conjunto de duas imagens do mesmo
terreno captadas a partir de posições diferentes.

## Abrir o modelo de exemplo

O modelo de exemplo está na Internet, pelo que precisa de uma ligação.

1. Inicie o StereoSat.
2. Prima o botão «Adicionar a partir de um URL…», com um ícone de nuvem, no painel «Camadas». Se o painel estiver
   oculto na margem esquerda, prima primeiro o respetivo separador «Camadas».
3. Confirme que a caixa «Abrir a partir de um URL» contém a ligação do exemplo e que as listas
   «Imagem esquerda» e «Imagem direita» apresentam as imagens. Se ainda não houver nenhuma imagem visível, o StereoSat seleciona
   `WV3_2015-12-18_A.tif` à esquerda e `WV3_2015-12-18_B.tif` à direita.
4. Prima «Abrir».

O modelo mostra San Fernando (Argentina) com imagens WorldView-3, cedidas pela DigitalGlobe, do
conjunto de dados IARPA MVS3DM. Cada imagem tem 8 bandas, incluindo duas de infravermelho próximo. O StereoSat
transfere apenas as partes das imagens que apresenta.

![Caixa «Abrir a partir de um URL» com a ligação do modelo de exemplo e as duas imagens selecionadas](../images/stereosat-primeros-pasos-url.png)

Para abrir as suas próprias imagens, consulte [Abrir imagens](abrir-imagenes.md).

## Escolher a disposição estereoscópica

Ao instalar o StereoSat, a disposição é «Monoscópica», que apresenta uma única imagem.

1. Prima o botão «Configuração» (a roda dentada na barra de título).
2. Selecione a secção [«Estereoscopia»](configuracion/estereoscopia.md).
3. Escolha em «Disposição» a opção que corresponde ao seu equipamento. Com uns óculos anaglifo de vermelho e ciano,
   escolha «Anaglifo». Com um monitor 3D compatível com o modo de ecrã 3D do Windows, escolha
   [«Quad-buffer»](configuracion/estereoscopia.md#quad-buffer).

O StereoSat aplica a alteração de imediato. O anaglifo é uma imagem que contém as duas vistas em cores
diferentes, e os óculos fazem chegar a cada olho a vista correspondente.

## Mover a imagem com o rato

1. Prima a barra de espaços ou o botão «Mover a imagem com o rato» do grupo «Rato».
2. Mova o rato. A marca central avança sobre a imagem no sentido do movimento do rato.
3. Rode a roda para alterar o zoom. Com um par, mantenha a tecla Shift premida e rode a roda para aumentar ou diminuir
   a altura do cursor. Se preferir que a roda, por si só, altere a altura, escolha «Rato XYZ» na secção
   [«Ratos»](configuracion/ratones.md) da configuração.
4. Prima a barra de espaços ou Esc para desativar a captura do rato.

Enquanto mantém a tecla Ctrl premida, o rato fica temporariamente livre.

Sem ativar este modo, também pode arrastar a imagem com o botão esquerdo ou central, rodar a roda
para alterar o zoom e fazer duplo clique para ajustar a imagem à janela.

## Projetar Z

Com um par, o cursor é um ponto do terreno: tem uma posição horizontal e uma altura. A altura está
correta quando a marca parece assentar sobre o terreno em relevo.

1. Prima o botão «Projetar Z» do grupo «Rato».
2. Mova a imagem. O StereoSat coloca automaticamente o cursor sobre o terreno com a altura de um modelo
   digital de superfície (MDS, uma grelha de alturas) ou, se nenhum MDS carregado fornecer altura na posição do cursor, com a
   altura que calcula por correlação das duas imagens, ou seja, procurando os mesmos detalhes em ambas.
3. Leia a altura no texto do canto inferior esquerdo da imagem.

## Alterar o zoom

Use os botões «Ampliar», «Reduzir», «Zoom à extensão» e «Zoom 1x1» do grupo «Zoom», descritos em
[Zoom](pestana-inicio/zoom.md).

## Voltar a ver o tutorial

O StereoSat apresenta um tutorial no primeiro arranque. Cada passo pede-lhe uma ação, por exemplo premir um botão,
e avança quando a realiza. «Ignorar este passo» passa ao seguinte e «Sair do tutorial» fecha-o. Se o terminar
ou sair dele, o StereoSat deixa de o apresentar automaticamente. Para o ver de novo, prima o botão com o ponto de interrogação, «Ver o
tutorial», na barra de título. Também pode executar o comando «Ver o tutorial» a partir da [caixa de comandos](cuadro-de-comandos.md).
