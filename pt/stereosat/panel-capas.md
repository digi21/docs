# Painel «Camadas»
<!-- id: stereosat.panel.layers -->
<!-- origen: b4073f5bead4800259d3826e6d8d08369fdc2f00 -->

O painel «Camadas» contém as imagens carregadas e os [modelos digitais de
superfície](modelos-digitales-de-superficies.md) (MDS, grelhas de alturas). Nele escolhe a imagem que cada olho
vê.

![Painel «Camadas» com as imagens esquerda e direita marcadas, uma terceira imagem desmarcada e um MDS](../images/stereosat-capas.png)

## Botões

| Botão | Ação |
|---|---|
| «Adicionar imagens…» | Abre ficheiros do seu computador (ver [Abrir imagens](abrir-imagenes.md)) |
| «Adicionar a partir de um URL…» (ícone de nuvem) | Abre imagens de um contentor do Azure Blob Storage |

## Linha de uma imagem

| Elemento | Ação |
|---|---|
| Caixa de verificação («Mostrar ou ocultar a imagem») | Mostra ou oculta a representação da imagem; a imagem continua carregada |
| Nome e tamanho em píxeis | Ao manter o ponteiro sobre este elemento, mostra o caminho ou o endereço Web sem a assinatura de acesso |
| «E» («Imagem do olho esquerdo») | Escolhe a imagem para o olho esquerdo |
| «D» («Imagem do olho direito») | Escolhe a imagem para o olho direito |
| «×» («Remover a imagem») | Remove a imagem da lista de imagens carregadas; não elimina o ficheiro |

## Formar um par

1. Prima «E» na imagem do olho esquerdo.
2. Prima «D» na imagem do olho direito.

O StereoSat apresenta o par. Cada marca pode estar, no máximo, numa imagem, e cada imagem pode ter, no máximo, uma
marca. Com uma única marca, o StereoSat apresenta apenas a imagem marcada. Se não for possível formar o par (uma
imagem sem coeficientes polinomiais racionais, RPC, ou duas imagens que não se sobrepõem), o StereoSat apresenta
o motivo e desfaz a última atribuição de «E» ou «D» a uma imagem. Se remover do painel uma imagem do par, o StereoSat apresenta apenas a outra.

## Menu de contexto de uma imagem

Clique com o botão direito na linha.

| Opção | Ação |
|---|---|
| «Zoom à extensão» | Ajusta a vista à janela; está ativada se a imagem estiver visível |
| «Mostrar apenas esta» | Apresenta a imagem sem formar um par |
| «Ordem das bandas» | Indica o que é cada banda; aparece em imagens com 2 ou mais bandas |
| «Propriedades…» | Mostra o caminho ou o URL, o tamanho, os níveis da pirâmide (cópias reduzidas da imagem), as bandas, os bits por amostra e a origem dos RPC |

Um duplo clique na linha executa «Zoom à extensão» se a imagem estiver visível; caso contrário, apresenta apenas essa imagem.

## Ordem das bandas

Uma banda é cada um dos canais de uma imagem multiespectral, por exemplo vermelho ou infravermelho próximo.
O StereoSat reconhece as bandas pelos metadados. Se a imagem não os tiver, assume uma ordem: numa imagem
com 4 bandas, azul, verde, vermelho e infravermelho. Se as cores estiverem incorretas, altere a ordem:

1. Clique com o botão direito na imagem.
2. Selecione «Ordem das bandas».
3. Escolha uma opção.

A primeira opção começa por «Automático» e indica a ordem reconhecida e a sua origem. As restantes dependem do
número de bandas:

| Bandas | Opções |
|---|---|
| 2 | «Cinzento, transparência» e «Duas bandas» |
| 4 | «Vermelho, Verde, Azul, Infravermelho próximo 1», «Azul, Verde, Vermelho, Infravermelho próximo 1», «Vermelho, Verde, Azul, Transparência» e «Sem identificação» |
| 8 | «WorldView» (seguida das respetivas bandas) e «Sem identificação» |
| Outro número, 3 ou mais | «Sem identificação» |

Os nomes de banda que o StereoSat usa são «Azul costeiro», «Azul», «Verde», «Amarelo», «Vermelho», «Borda vermelha»,
«Infravermelho próximo 1», «Infravermelho próximo 2», «Pancromática» e «Transparência». Uma banda sem função
conhecida chama-se «Banda» seguida do respetivo número. O StereoSat guarda a opção para essa imagem. «Automático» apaga a ordem das bandas guardada para a imagem selecionada. As bandas que se veem no
ecrã são escolhidas no botão [«Bandas»](pestana-inicio/imagen.md).

## Linha de um MDS

Os MDS aparecem por baixo das imagens, pela ordem de carregamento. Cada linha mostra o nome, o tamanho em
células, o lado da célula em metros e o botão «×» («Remover o MDS»). O StereoSat não apresenta uma representação dos MDS.
