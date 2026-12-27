# Realidade virtual
<!-- id: stereosat.config.realidad-virtual -->
<!-- origen: 60665b3851d25e215210bf7b1a94d76c97ac4ae3 -->

A secção «Realidade virtual» ajusta a janela apresentada pelo comando [«Janela de
RV»](../pestana-inicio/vision-estereoscopica.md) (RV, realidade virtual) nos óculos de realidade virtual. A
janela é plana e fica fixa na divisão.

| Opção | Intervalo | Predefinido | Efeito |
|---|---|---|---|
| «Largura da janela (m)» | De 0,3 a 3 metros, inclusive | 1 | A largura da janela; a altura é 9/16 da largura |
| «Distância (m)» | De 0,5 a 5 metros, inclusive | 1,2 | A distância da sua cabeça ao centro da janela ao centrá-la |
| «Passthrough» | Ativado ou desativado | Ativado | Mostra a divisão à volta da janela |

O «Passthrough» (ver o ambiente real através dos óculos) funciona se os óculos e o respetivo ambiente de
execução de OpenXR (a norma da Khronos para realidade virtual) o disponibilizarem. Se os últimos óculos
utilizados não o disponibilizarem, a descrição da opção indica-o. Uns óculos Meta Quest ligados com Link não
disponibilizam passthrough ao StereoSat.

As alterações também se aplicam a uma sessão em curso. Para voltar a colocar a janela à frente da sua cabeça, use
«Recentrar a janela de RV».
