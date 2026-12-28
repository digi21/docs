# Estereoscopia
<!-- id: stereosat.config.estereoscopia -->
<!-- origen: 374274d236675740a0149e797f861d79cf2936e0 -->

A secção «Estereoscopia» permite escolher como a janela principal apresenta as duas imagens de um par (um par são duas
imagens do mesmo terreno, uma para cada olho).

## Disposição

Escolha uma opção em «Disposição».

| Opção | Como são apresentadas as imagens |
|---|---|
| «Monoscópica» (por predefinição) | Uma única imagem em toda a área da imagem |
| «Divisão horizontal» | A do olho esquerdo na metade esquerda e a do direito na metade direita, comprimidas horizontalmente para metade |
| «Estereoscópio» | A do olho esquerdo na metade esquerda e a do direito na metade direita, sem compressão |
| «Divisão vertical» | A do olho esquerdo na faixa inferior e a do direito na faixa superior |
| «Anaglifo» | As duas em toda a área da imagem, cada uma nos seus canais de cor; vê-se com óculos anáglifos vermelhos e ciano |
| «Quad-buffer» | As duas em toda a área da imagem, com todas as suas cores; a placa gráfica envia cada imagem ao respetivo olho num monitor 3D |

A disposição é aplicada de imediato e é a que o StereoSat usa no arranque. Enquanto a janela
de [«Estéreo SBS»](../pestana-inicio/vision-estereoscopica.md) (óculos lado a lado) estiver aberta, a janela
principal mostra uma única imagem.

## Quad-buffer

Com «Quad-buffer», a placa gráfica envia ao monitor 3D uma imagem para cada olho, sem as comprimir
nem alterar as suas cores. Precisa de uma placa gráfica, um controlador e um monitor compatíveis
com o modo de ecrã 3D do Windows, e dos óculos do monitor.

1. Abra as Definições do Windows e aceda a «Sistema» > «Ecrã».
2. Ative o modo de ecrã 3D (3D display mode). Se a opção não aparecer, a placa gráfica, o controlador ou o
   monitor não são compatíveis com o modo de ecrã 3D do Windows.
3. No StereoSat, escolha «Quad-buffer» em «Disposição».

Se desativar o modo de ecrã 3D, o StereoSat mostra uma única imagem e a secção «Estereoscopia» indica o
motivo. Quando voltar a ativar o modo de ecrã 3D, o StereoSat regressa ao estéreo sem reiniciar.

## Norte na metade superior

Ao formar um par, o StereoSat roda as imagens para que o desfasamento entre as duas vistas de um mesmo
ponto, que produz o relevo, seja horizontal no ecrã. Essa rotação pode deixar o norte do terreno na metade inferior.

Se ativar «Norte na metade superior» e o norte ficar em baixo, o StereoSat roda as duas imagens 180° e troca a imagem que cada olho vê, de modo que o
relevo se mantém correto. A opção está desativada por predefinição. O comando «Norte na metade
superior» (`north_in_upper_half`) ativa-a e desativa-a a partir da [caixa de
comandos](../cuadro-de-comandos.md).
