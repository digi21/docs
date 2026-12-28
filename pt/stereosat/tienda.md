# Loja
<!-- id: stereosat.panel.store -->
<!-- origen: 3777dac5bb9f20df624ed72d44c6a1c2042d0131 -->

O painel «Loja» instala [extensões](extensiones/README.md), que acrescentam funções ao StereoSat, a partir de
stereosat.xyz. Por predefinição, o painel está oculto na margem direita da janela. Abra-o através do separador «Loja» ou com
o comando `store` da [caixa de comandos](cuadro-de-comandos.md). Precisa de ligação à Internet.

![Painel «Loja» com a lista de extensões e a ficha de uma delas](../images/stereosat-tienda.png)

## A lista e a ficha

A lista separa as extensões em «Instaladas» e «Disponíveis». Ao selecionar uma extensão, aparece a respetiva ficha, com os
separadores «Detalhes», «Instruções» e «Novidades».

| Controlo | Ação |
|---|---|
| «Pesquisar extensões» | Filtra a lista |
| «Procurar com um código de acesso» | Mostra uma extensão oculta através do código de 20 letras e algarismos, ou da ligação, que o respetivo programador lhe enviou |
| «Atualizar o catálogo» | Volta a transferir a lista |
| «Cancelar a operação em curso» | Para a transferência ou a instalação |
| «Fechar a ficha» | Volta à lista |
| «Ver a ficha em stereosat.xyz» | Abre a ficha no navegador |

## Instalar uma extensão

1. Selecione a extensão.
2. Prima «Instalar».
3. Confirme na caixa de diálogo «Instalar …». A extensão executa código no seu computador com as mesmas permissões que
   o StereoSat; a Digi21 revê cada versão antes de a publicar.
4. Feche o StereoSat e volte a abri-lo. As extensões são carregadas no arranque.

As extensões são instaladas em `%LOCALAPPDATA%\StereoSat\extensions`.

## Licença e demonstração

Uma extensão paga exige que este computador tenha uma licença ativada do módulo da extensão
(ver [«Licenças»](configuracion/licencias.md)). Algumas oferecem uma demonstração gratuita durante um determinado número
de dias.

1. Selecione a extensão.
2. Prima «Pedir uma demonstração».
3. Se aparecer a caixa de diálogo «Este computador não está ativado», continue: o StereoSat abre a página de registo no
   navegador e mostra o código na secção «Licenças». Aprove o registo. O StereoSat volta a pedir a
   demonstração.
4. Se a extensão não estiver instalada, instale-a. Reinicie o StereoSat.

Cada conta e cada computador podem ter uma única demonstração por módulo.

Se executar um comando de uma extensão paga sem uma licença para essa extensão, o StereoSat mostra
«Licença necessária» com o botão «Abrir a
Loja».

## Atualizar e desinstalar

O StereoSat procura novas versões e mostra um aviso sobre a imagem com o botão «Abrir a Loja».
Para atualizar, prima «Instalar a versão …» e reinicie o StereoSat. Para remover uma extensão, prima
«Desinstalar».

As versões beta (de teste) instalam-se com «Instalar a versão beta …». Prima «Voltar à versão estável …»
para substituir a versão beta instalada da extensão pela sua versão estável.

## Mensagens frequentes

| Mensagem | O que fazer |
|---|---|
| «Não foi possível transferir de stereosat.xyz o catálogo da loja ou a lista de versões retiradas.» | Verifique a ligação e prima «Atualizar o catálogo» |
| «Requer o StereoSat … ou posterior» | Prima «Atualizar o StereoSat na Microsoft Store» |
| «O pacote transferido não corresponde ao manifesto assinado; não foi instalado.» | Volte a instalar a extensão |
| «A versão … foi publicada após o fim do suporte da sua licença (…)» | Renove o suporte ou adquira uma nova licença |
| «Licença ativada. Reinicie o StereoSat para carregar a extensão.» | Reinicie o StereoSat |
