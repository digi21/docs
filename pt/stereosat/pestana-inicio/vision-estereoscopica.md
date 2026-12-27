# Grupo «Visão estereoscópica»
<!-- id: stereosat.group.stereo-viewing -->
<!-- origen: 9f0f746daf1211af3a1984c07d5663a2af75835f -->

O grupo «Visão estereoscópica», à direita do separador «Início», inclui os controlos da marca central,
dos óculos estereoscópicos e da janela de realidade virtual. A disposição das imagens na janela principal escolhe-se em
[«Estereoscopia»](../configuracion/estereoscopia.md).

## Marca flutuante

«Marca flutuante» é a marca situada no centro da vista de cada olho quando há um par aberto. Assinala a posição do cursor. O
botão abre um painel.

1. Escolha em «Forma»: «Cruz» (por predefinição), «X», «Ponto pequeno», «Ponto médio» ou «Ponto grande»
   (círculos de 3, 5 e 9 píxeis de diâmetro).
2. Escolha a cor em «Cor». A cor predefinida é o amarelo.
3. Prima «Repor» para voltar à cruz amarela.

O StereoSat guarda a forma e a cor.

## Estéreo SBS

SBS (side-by-side, lado a lado) é o formato dos óculos e dos monitores 3D que recebem as duas imagens
uma ao lado da outra. O Windows tem de detetar os óculos como um segundo monitor.

1. Ligue os óculos.
2. Prima «Estéreo SBS». O StereoSat abre no monitor dos óculos uma janela em ecrã completo com a
   imagem esquerda na metade esquerda e a direita na metade direita.
3. Prima novamente «Estéreo SBS» para fechar a janela.

O rato e o teclado atuam na janela principal. A seta do botão abre duas opções:

| Opção | Efeito |
|---|---|
| «Full SBS (sem compressão horizontal)» | A imagem de cada olho ocupa metade da largura da janela, sem compressão horizontal |
| «Half SBS (escala horizontal de 50 %)» | Cada imagem é comprimida para metade da largura e os óculos esticam-na |

Escolha a opção configurada nos óculos. Com Full SBS, o monitor tem de ter uma largura de, pelo menos, o dobro
da altura; caso contrário, o StereoSat mostra um aviso. O monitor escolhe-se em
[«Óculos lado a lado»](../configuracion/gafas-lado-a-lado.md).

| Mensagem | Causa |
|---|---|
| «O Windows deteta apenas um monitor. …» | Os óculos não estão ligados como segundo monitor |
| «O monitor dos óculos foi desligado …» | O monitor foi desligado ou a janela passou para outro monitor |

## Janela de RV

Com uns óculos de realidade virtual (RV) com um ambiente de execução de OpenXR (a norma da Khronos para
realidade virtual), «Janela de RV» mostra o par numa janela plana fixa na divisão, onde se vê em relevo. Por
exemplo, pode utilizar uns óculos Meta Quest ligados ao computador com Link.

1. Ligue os óculos de realidade virtual e abra o software do fabricante. Com uns óculos Meta Quest, inicie o
   Link nos óculos.
2. Prima «Janela de RV».
3. Utilize o StereoSat com o rato e o teclado na janela principal.
4. Prima novamente «Janela de RV» para terminar a sessão de realidade virtual.

A opção «Recentrar a janela de RV» da seta do botão, disponível com a sessão em curso, volta a
colocar a janela à frente da sua cabeça. O tamanho, a distância e a opção de ver a divisão
em redor (passthrough) ajustam-se em [«Realidade virtual»](../configuracion/realidad-virtual.md). A
janela de realidade virtual e a dos óculos lado a lado não funcionam ao mesmo tempo: abrir uma fecha a outra.

| Mensagem | O que fazer |
|---|---|
| «Não há nenhum runtime OpenXR disponível. …» | Instale o software dos óculos e ative o respetivo ambiente de execução de OpenXR |
| «O runtime OpenXR não encontra nenhum visor de RV. …» | Ligue os óculos e verifique se o respetivo software os deteta |

## Comandos sem botão

Execute-os a partir da [caixa de comandos](../cuadro-de-comandos.md) ou com um atalho.

| Comando | Atalho predefinido | Efeito |
|---|---|---|
| «Norte na metade superior» | Nenhum | Ativa ou desativa a rotação de 180° (ver [«Estereoscopia»](../configuracion/estereoscopia.md)) |
| «Subir a imagem direita» | Shift + Page Up | Sobe 1 píxel de ecrã a imagem do olho direito |
| «Descer a imagem direita» | Shift + Page Down | Desce 1 píxel de ecrã a imagem do olho direito |

Os dois últimos corrigem a paralaxe vertical, o desfasamento vertical entre as duas imagens que impede
fundi-las em relevo. Precisam de um par aberto e repetem-se enquanto mantiver a tecla premida. A correção não
é guardada.
