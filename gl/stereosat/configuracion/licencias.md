# Licenzas
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

A sección «Licenzas» rexistra este equipo na túa conta de stereosat.xyz e mostra os módulos con licenza
que ten. As [extensións](../extensiones/README.md) de pagamento necesitan unha licenza no equipo.
StereoSat sen extensións de pagamento non necesita ningunha.

## Rexistrar o equipo

1. Preme «Activar este equipo» (ou «Activar licenzas neste equipo» se xa hai unha autorización gardada).
2. Escribe na páxina do navegador o código que mostra a sección e aproba o rexistro. Se a páxina non
   se abre, preme «Abrir a páxina de rexistro».

O botón «Cancelar o rexistro» cancela a espera da aprobación do rexistro en stereosat.xyz. A autorización vincúlase a unha clave deste equipo,
protexida polo módulo de plataforma segura (TPM, un chip de seguridade) ou, se non o hai, por Windows.

## Usar as licenzas

StereoSat renova a autorización automaticamente cando lle queda menos dun terzo da súa vixencia, e o
equipo necesita conectarse con stereosat.xyz antes da data que mostra a sección.

| Botón | Acción |
|---|---|
| «Renovar a autorización de uso» | Renova agora, por exemplo despois de comprar unha licenza |
| «As miñas licenzas en stereosat.xyz» | Abre as túas licenzas no navegador |

A lista «Módulos con licenza neste equipo» indica para cada módulo o tipo (compra, alugueiro ou
demostración), ata cando se pode usar («uso permitido antes do …») e ata que data de publicación
cobre as versións novas («versións publicadas ata o …, inclusive»). Despois de activar unha licenza,
reinicia StereoSat para cargar a extensión.

## Mensaxes

| Mensaxe | Que facer |
|---|---|
| «Este equipo non ten unha autorización de uso gardada; rexistra o equipo en stereosat.xyz.» | Rexistra o equipo |
| «O equipo ten que conectarse con stereosat.xyz para renovar a súa autorización de uso.» | Conecta o equipo a Internet e preme «Renovar a autorización de uso» |
| «O rexistro denegouse en stereosat.xyz.» ou «O código caducou antes de que se aprobase o rexistro.» | Volve rexistrar o equipo |
| «Non se puido renovar a autorización de uso con stereosat.xyz. …» | StereoSat volve tentar automaticamente a renovación da autorización de uso; preme «Renovar a autorización de uso» para tentalo agora |
| «Windows non puido crear nin abrir a clave deste equipo; o equipo non pode usar licenzas.» | Escribe a soporte@digi21.net |

A autorización gárdase en `%LOCALAPPDATA%\StereoSat\argos`.
