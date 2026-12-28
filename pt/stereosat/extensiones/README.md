# Extensões
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Uma extensão acrescenta funções ao StereoSat. As extensões são instaladas a partir da [Loja](../tienda.md). As três extensões
da Digi21 são pagas, precisam de uma licença e têm uma demonstração de 7 dias. Cada uma cria o seu próprio
separador no ribbon (o friso).

| Extensão | O que calcula | Separador | Página |
|---|---|---|---|
| MDS e nuvem densa | O modelo digital de superfície (MDS, uma grelha de alturas) e uma nuvem de pontos do terreno abrangido pelas duas imagens | «MDS» | [MDS e nuvem densa](mds-y-nube-densa.md) |
| Ortofoto | Uma imagem corrigida dos efeitos da perspetiva e do relevo, que se sobrepõe a um mapa | «Ortofoto» | [Ortofoto](ortofoto.md) |
| Ajuste em bloco de RPC | Correções dos coeficientes polinomiais racionais (RPC) das duas imagens a partir de pontos medidos | «Ajuste» | [Ajuste em bloco de RPC](ajuste-en-bloque-de-rpc.md) |

As três precisam de um par aberto com RPC.

## Instalar uma extensão

1. Abra a [Loja](../tienda.md).
2. Selecione a extensão e clique em «Instalar».
3. Clique em «Pedir uma demonstração» ou ative a licença que comprou (ver
   [«Licenças»](../configuracion/licencias.md)).
4. Feche o StereoSat e volte a abri-lo.

O separador da extensão aparece no ribbon. Se executar o respetivo comando sem licença, o StereoSat mostra
«Licença necessária».

## Escolher a extensão

- Para calcular um MDS ou uma nuvem de pontos a partir do par, use MDS e nuvem densa.
- Para obter uma imagem que se sobreponha a um mapa, use Ortofoto. A extensão Ortofoto pode usar o MDS calculado por MDS e nuvem densa.
- Para corrigir a posição das imagens com pontos de apoio, use Ajuste em bloco de RPC antes de
  calcular o MDS ou a ortofoto.

As extensões fazem os cálculos com as correções que o ajuste guarda nos ficheiros `.digi3d_rpcba`.
