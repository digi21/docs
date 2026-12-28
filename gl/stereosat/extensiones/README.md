# Extensións
<!-- id: stereosat.extensions -->
<!-- origen: 1d457b9cb69fef7b92fab8007bcf8fb474150bf1 -->

Unha extensión engade funcións a StereoSat. Instálalas desde a [Tenda](../tienda.md). As tres extensións
de Digi21 son de pagamento, necesitan unha licenza e teñen unha demostración de 7 días. Cada unha crea a súa propia
pestana no ribbon (a cinta de opcións).

| Extensión | Que calcula | Pestana | Páxina |
|---|---|---|---|
| MDS e nube densa | O modelo dixital de superficies (MDS, unha grella de alturas) e unha nube de puntos do terreo que cobren as dúas imaxes | «MDS» | [MDS e nube densa](mds-y-nube-densa.md) |
| Ortofoto | Unha imaxe corrixida da perspectiva e do relevo, que se superpón a un mapa | «Ortofoto» | [Ortofoto](ortofoto.md) |
| Axuste en bloque de RPC | Correccións dos coeficientes polinómicos racionais (RPC) das dúas imaxes a partir de puntos medidos | «Axuste» | [Axuste en bloque de RPC](ajuste-en-bloque-de-rpc.md) |

As tres necesitan unha parella aberta con RPC.

## Instalar unha extensión

1. Abre a [Tenda](../tienda.md).
2. Selecciona a extensión e preme «Instalar».
3. Preme «Pedir unha demostración», ou activa a licenza que comprases (ver
   [«Licenzas»](../configuracion/licencias.md)).
4. Pecha StereoSat e volve abrilo.

A pestana da extensión aparece no ribbon. Se executas o seu comando sen licenza, StereoSat mostra
«Licenza necesaria».

## Escoller a extensión

- Para calcular un MDS ou unha nube de puntos a partir da parella, usa MDS e nube densa.
- Para obter unha imaxe que se superpoña a un mapa, usa Ortofoto. A extensión Ortofoto pode usar o MDS que calcula MDS e nube densa.
- Para corrixir a posición das imaxes con puntos de apoio, usa Axuste en bloque de RPC antes de
  calcular o MDS ou a ortofoto.

As extensións calculan coas correccións que o axuste garda nos ficheiros `.digi3d_rpcba`.
