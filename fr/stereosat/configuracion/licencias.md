# Licences
<!-- id: stereosat.config.licencias -->
<!-- origen: 95cebaae8dd59b156606f3d17aec65c6724bef8e -->

La section « Licences » enregistre cet ordinateur dans votre compte stereosat.xyz et affiche les modules sous licence
dont il dispose. Les [extensions](../extensiones/README.md) payantes nécessitent une licence sur l'ordinateur.
StereoSat sans extensions payantes n'en nécessite aucune.

## Enregistrer l'ordinateur

1. Cliquez sur « Activer cet ordinateur » (ou « Activer des licences sur cet ordinateur » si une autorisation est déjà enregistrée).
2. Sur la page du navigateur, saisissez le code affiché dans la section et approuvez l'enregistrement. Si la page ne
   s'ouvre pas, cliquez sur « Ouvrir la page d'enregistrement ».

Le bouton « Annuler l'enregistrement » annule l'attente de l'approbation de l'enregistrement sur stereosat.xyz. L'autorisation est liée à une clé de cet ordinateur,
protégée par le module de plateforme sécurisée (TPM, une puce de sécurité) ou, à défaut, par Windows.

## Utiliser les licences

StereoSat renouvelle automatiquement l'autorisation lorsqu'il reste moins d'un tiers de sa durée de validité, et
l'ordinateur doit se connecter à stereosat.xyz avant la date affichée dans la section.

| Bouton | Action |
|---|---|
| « Renouveler l'autorisation d'utilisation » | Renouvelle l'autorisation immédiatement, par exemple après l'achat d'une licence |
| « Mes licences sur stereosat.xyz » | Ouvre vos licences dans le navigateur |

La liste « Modules sous licence sur cet ordinateur » indique pour chaque module le type de licence (achat, location ou
démonstration), jusqu'à quand il peut être utilisé (« utilisation autorisée avant le … ») et jusqu'à quelle date de publication
les nouvelles versions sont couvertes (« versions publiées jusqu'au … inclus »). Après avoir activé une licence,
redémarrez StereoSat pour charger l'extension.

## Messages

| Message | Que faire |
|---|---|
| « Aucune autorisation d'utilisation n'est enregistrée sur cet ordinateur ; enregistrez l'ordinateur sur stereosat.xyz. » | Enregistrez l'ordinateur |
| « L'ordinateur doit se connecter à stereosat.xyz pour renouveler son autorisation d'utilisation. » | Connectez l'ordinateur à Internet et cliquez sur « Renouveler l'autorisation d'utilisation » |
| « L'enregistrement a été refusé sur stereosat.xyz. » ou « Le code a expiré avant l'approbation de l'enregistrement. » | Enregistrez à nouveau l'ordinateur |
| « Impossible de renouveler l'autorisation d'utilisation auprès de stereosat.xyz. … » | StereoSat réessaie automatiquement de renouveler l'autorisation d'utilisation ; cliquez sur « Renouveler l'autorisation d'utilisation » pour réessayer maintenant |
| « Windows n'a pu ni créer ni ouvrir la clé de cet ordinateur ; l'ordinateur ne peut donc pas utiliser de licences. » | Écrivez à soporte@digi21.net |

L'autorisation est enregistrée dans `%LOCALAPPDATA%\StereoSat\argos`.
