# Licenças
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

A secção «Licenças» regista este computador na sua conta de stereosat.xyz e mostra os módulos com licença
que tem. As [extensões](../extensiones/README.md) pagas precisam de uma licença no computador.
O StereoSat sem extensões pagas não precisa de nenhuma.

## Registar o computador

1. Clique em «Ativar este computador» (ou «Ativar licenças neste computador» se já houver uma autorização guardada).
2. Introduza na página do navegador o código mostrado na secção e aprove o registo. Se a página não
   abrir, clique em «Abrir a página de registo».

O botão «Cancelar o registo» cancela a espera pela aprovação do registo em stereosat.xyz. A autorização fica associada a uma chave deste computador,
protegida pelo módulo de plataforma fidedigna (TPM, um chip de segurança) ou, se não existir, pelo Windows.

## Usar as licenças

O StereoSat renova a autorização automaticamente quando resta menos de um terço do prazo de validade, e o
computador precisa de se ligar a stereosat.xyz antes da data indicada na secção.

| Botão | Ação |
|---|---|
| «Renovar a autorização de utilização» | Renova de imediato, por exemplo depois de comprar uma licença |
| «As minhas licenças em stereosat.xyz» | Abre as suas licenças no navegador |

A lista «Módulos com licença neste computador» indica, para cada módulo, o tipo (compra, aluguer ou
demonstração), até quando pode ser usado («utilização permitida antes de …») e até que data de publicação
abrange as novas versões («versões publicadas até …, inclusive»). Depois de ativar uma licença,
reinicie o StereoSat para carregar a extensão.

## Mensagens

| Mensagem | O que fazer |
|---|---|
| «Não há nenhuma autorização de utilização guardada neste computador; registe o computador em stereosat.xyz.» | Registe o computador |
| «O computador tem de se ligar a stereosat.xyz para renovar a sua autorização de utilização.» | Ligue o computador à Internet e clique em «Renovar a autorização de utilização» |
| «O registo foi recusado em stereosat.xyz.» ou «O código expirou antes de o registo ser aprovado.» | Volte a registar o computador |
| «Não foi possível renovar a autorização de utilização em stereosat.xyz. …» | O StereoSat volta a tentar automaticamente a renovação da autorização de utilização; clique em «Renovar a autorização de utilização» para tentar agora |
| «O Windows não conseguiu criar nem abrir a chave deste computador; o computador não pode usar licenças.» | Escreva para soporte@digi21.net |

A autorização é guardada em `%LOCALAPPDATA%\StereoSat\argos`.
