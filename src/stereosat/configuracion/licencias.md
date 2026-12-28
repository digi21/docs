# Licencias
<!-- id: stereosat.config.licencias -->

La sección «Licencias» registra este equipo en tu cuenta de stereosat.xyz y muestra los módulos con licencia
que tiene. Las [extensiones](../extensiones/README.md) de pago necesitan una licencia en el equipo.
StereoSat sin extensiones de pago no necesita ninguna.

## Registrar el equipo

1. Pulsa «Activar este equipo» (o «Activar licencias en este equipo» si ya hay una autorización guardada).
2. Escribe en la página del navegador el código que muestra la sección y aprueba el registro. Si la página no
   se abre, pulsa «Abrir la página de registro».

El botón «Cancelar el registro» cancela la espera de la aprobación del registro en stereosat.xyz. La autorización se vincula a una clave de este equipo,
protegida por el módulo de plataforma segura (TPM, un chip de seguridad) o, si no hay, por Windows.

## Usar las licencias

StereoSat renueva la autorización automáticamente cuando le queda menos de un tercio de su vigencia, y el
equipo necesita conectarse con stereosat.xyz antes de la fecha que muestra la sección.

| Botón | Acción |
|---|---|
| «Renovar la autorización de uso» | Renueva ahora, por ejemplo después de comprar una licencia |
| «Mis licencias en stereosat.xyz» | Abre tus licencias en el navegador |

La lista «Módulos con licencia en este equipo» indica por cada módulo el tipo (compra, alquiler o
demostración), hasta cuándo se puede usar («uso permitido antes del …») y hasta qué fecha de publicación
cubre las versiones nuevas («versiones publicadas hasta el …, inclusive»). Después de activar una licencia,
reinicia StereoSat para cargar la extensión.

## Mensajes

| Mensaje | Qué hacer |
|---|---|
| «Este equipo no tiene una autorización de uso guardada; registra el equipo en stereosat.xyz.» | Registra el equipo |
| «El equipo tiene que conectarse con stereosat.xyz para renovar su autorización de uso.» | Conecta el equipo a Internet y pulsa «Renovar la autorización de uso» |
| «El registro se denegó en stereosat.xyz.» o «El código caducó antes de que se aprobara el registro.» | Vuelve a registrar el equipo |
| «No se ha podido renovar la autorización de uso con stereosat.xyz. …» | StereoSat reintenta automáticamente la renovación de la autorización de uso; pulsa «Renovar la autorización de uso» para reintentar ahora |
| «Windows no ha podido crear ni abrir la clave de este equipo; el equipo no puede usar licencias.» | Escribe a soporte@digi21.net |

La autorización se guarda en `%LOCALAPPDATA%\StereoSat\argos`.
