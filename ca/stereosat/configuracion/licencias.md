# Llicències
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

La secció «Llicències» registra aquest equip al teu compte de stereosat.xyz i mostra els mòduls amb llicència
que té. Les [extensions](../extensiones/README.md) de pagament necessiten una llicència a l'equip.
StereoSat sense extensions de pagament no en necessita cap.

## Registrar l'equip

1. Prem «Activa aquest equip» (o «Activa llicències en aquest equip» si ja hi ha una autorització desada).
2. Escriu a la pàgina del navegador el codi que mostra la secció i aprova el registre. Si la pàgina no
   s'obre, prem «Obre la pàgina de registre».

El botó «Cancel·la el registre» cancel·la l'espera de l'aprovació del registre a stereosat.xyz. L'autorització es vincula a una clau d'aquest equip,
protegida pel mòdul de plataforma segura (TPM, un xip de seguretat) o, si no n'hi ha, per Windows.

## Fer servir les llicències

StereoSat renova l'autorització automàticament quan li queda menys d'un terç de la vigència, i
l'equip s'ha de connectar a stereosat.xyz abans de la data que mostra la secció.

| Botó | Acció |
|---|---|
| «Renova l'autorització d'ús» | Renova-la ara, per exemple després de comprar una llicència |
| «Les meves llicències a stereosat.xyz» | Obre les teves llicències al navegador |

La llista «Mòduls amb llicència en aquest equip» indica per a cada mòdul el tipus (compra, lloguer o
demostració), fins quan es pot fer servir («ús permès abans del …») i fins a quina data de publicació
cobreix les versions noves («versions publicades fins al …, inclòs»). Després d'activar una llicència,
reinicia StereoSat per carregar l'extensió.

## Missatges

| Missatge | Què cal fer |
|---|---|
| «Aquest equip no té desada cap autorització d'ús del programari; registra l'equip a stereosat.xyz.» | Registra l'equip |
| «L'equip s'ha de connectar a stereosat.xyz per renovar l'autorització d'ús del programari.» | Connecta l'equip a Internet i prem «Renova l'autorització d'ús» |
| «El registre s'ha denegat a stereosat.xyz.» o «El codi va caducar abans que s'aprovés el registre.» | Torna a registrar l'equip |
| «No s'ha pogut renovar l'autorització d'ús del programari amb stereosat.xyz. …» | StereoSat torna a intentar automàticament la renovació de l'autorització d'ús; prem «Renova l'autorització d'ús» per tornar-ho a provar ara |
| «Windows no ha pogut crear ni obrir la clau d'aquest equip; l'equip no pot fer servir llicències.» | Escriu a soporte@digi21.net |

L'autorització es desa a `%LOCALAPPDATA%\StereoSat\argos`.
